# Исследование: триаж упоминаний в Slack и утренний дайджест

Дата: 2026-12-01. Цель — правила для скилла Claude Code, который через Slack MCP (поиск с модификаторами, чтение треда, канала, профиля) собирает дайджест «что от меня ждут за последние N дней».

Пометки источников: **[P]** — первичный (документация/help Slack, GitHub, Linear, Google eng-practices); **[S]** — вторичный, мнение практика. **[?]** — не подтверждено документацией, проверить эмпирически.

## Кратко: рекомендации

1. Сбор — несколькими узкими поисковыми запросами, а не одним: личные упоминания (`<@MY_ID>`), упоминания моих групп (`<!subteam^ID>` / `@handle`), DM (`to:me`), треды, где я участвовал (`with:` / `is:thread`), реакции-«маркеры» (`has::eyes:`). Все — с `after:` и сортировкой по времени.
2. Единица дайджеста — **тред**, а не сообщение: дедуп по `(channel, thread_ts)`, затем `read_thread` для статуса.
3. Категории по образцу GitHub `reason`: review request, прямой вопрос/просьба, инцидент, упоминание группы, FYI, social.
4. Порядок: «кого я блокирую» первым — ревью, прямые вопросы, затем групповые упоминания (GitHub ставит `team_mention` после `mention`) [P].
5. Тред «закрыт», если последнее слово за мной, есть ✅ на запросе, автор поблагодарил, или ответил другой член группы. Иначе — открыт. Сомнительное — в отдельный блок «проверь», не скрывать.
6. Формат: сначала действия, у каждого пункта permalink, одна строка «что хотят», возраст. FYI — свёрнуто в конец. Ссылки на источник обязательны (принцип Slack AI «дать возможность проверить») [P].
7. Помнить ограничения поиска: 20 результатов на страницу по умолчанию (max 100), max 100 страниц, Tier 2 rate limit, «схлопывание» близких совпадений, границы дат не документированы, видимость групповых упоминаний в поиске не документирована.

---

## 1. Возможности Slack: поиск, кодирование упоминаний, API

### Модификаторы поиска [P]
Help-статья «Search in Slack» — https://slack.com/help/articles/202528808-Search-in-Slack :
- `in:#channel` / `in:@person` (DM) / раздел сайдбара; `-in:`, `-from:` — исключение.
- `from:@name` — от человека (по display name).
- `has::emoji:` — сообщения с конкретной реакцией; `has:pin`.
- `is:thread` — только треды; `is:saved` — сохранённые.
- `with:@name` — треды и DM с этим человеком.
- `before:`, `after:`, `on:` — дата; `during:` — месяц/год.
- `"фраза"`, `-слово`, `rep*` (≥3 символов). Модификаторы комбинируются.

Блог Slack «Shrinking the haystack» — https://slack.com/blog/productivity/shrinking-the-haystack-how-to-narrow-search-results-in-slack :
- `to:me` — только DM, отправленные мне; `has:reaction` — с любой реакцией; `has:star` (легаси `is:saved`).

[S] Slite — https://slite.com/learn/how-to-search-in-slack : `from:me`; дефис «работает с любым модификатором»; советует «тестировать граничные даты», т.е. включительность `after:`/`before:` нигде не задокументирована.

Модификатора «упоминает меня» (`has:mention` и т.п.) в официальных источниках **нет**. [?]

### Как кодируются упоминания [P]
https://docs.slack.dev/messaging/formatting-message-text :
- пользователь: `<@U012AB3CD>`;
- группа пользователей: `<!subteam^SAZ94GDB8>` (`!subteam^` — литерал, дальше ID группы);
- спец-упоминания: `<!here>` (аналогично `<!channel>`, `<!everyone>`).

Значит, в сыром `text` из `search.messages` / `conversations.replies` личное и групповое упоминание различимы по шаблону — это главный сигнал классификации «direct vs group».

Упоминание хэндла группы уведомляет всех её участников — https://slack.com/help/articles/212906697-Create-a-user-group . Гости и Slack Connect не могут упоминать группы (там же).

### search.messages [P]
https://docs.slack.dev/reference/methods/search.messages :
- только user token, scope `search:read`;
- `count` по умолчанию 20, максимум 100; `page` максимум 100; есть `cursor` (`*` на первом вызове);
- `sort=score|timestamp`, `sort_dir`; `highlight=true` помечает реальные совпадения;
- Tier 2 (20+/мин); помечен как legacy, рекомендован `assistant.search.context`;
- «close matches may collapse» — близкие совпадения схлопываются в одно;
- с user token результаты учитывают фильтры поиска из UI пользователя;
- IM-результат: `type: "im"`, `channel.name` = ID собеседника.

### assistant.search.context [P]
https://docs.slack.dev/reference/methods/assistant.search.context :
- до 20 результатов на страницу; `before`/`after` — Unix timestamp; `channel_types` по умолчанию только `public_channel`;
- поддерживает модификаторы (`has:`, `is:`, `with:`, даты `YYYY-MM-DD`);
- `include_bots` (по умолчанию бот-сообщения исключены), поле `is_author_bot`;
- семантический поиск (можно выключить `disable_semantic_search`);
- лимит ~10 запросов/мин на пользователя, совет — до 10 вызовов на один запрос пользователя.

Если MCP-сервер построен на нём, важно: по умолчанию нет приватных каналов и ботов, а семантика может подмешивать нерелевантное.

### conversations.replies [P]
https://docs.slack.dev/reference/methods/conversations.replies :
- `channel` + `ts` (родителя или любого сообщения треда), `oldest`/`latest`, курсор;
- Tier 3; `reply_users` иногда содержит ID ботов.

Лимиты 2025 для коммерчески распространяемых приложений вне Marketplace: 1 запрос/мин и `limit` ≤ 15 для `conversations.history`/`conversations.replies`; внутренние приложения не затронуты — https://docs.slack.dev/changelog/2025/05/29/rate-limit-changes-for-non-marketplace-apps , https://api.slack.com/changelog/2025-05-terms-rate-limit-update-and-faq . Вывод: чтение тредов — дорогой шаг, читать только кандидатов после дедупа.

### Activity, Later, VIP, Recap — как это решает сам Slack [P]
- Activity: фильтры Unreads, DMs, Mentions («Messages where you've been mentioned»), Threads (треды, за которыми слежу или где упомянут), Reactions, Apps, Reminders, VIP; кастомные вкладки; Clear ≈ «Done» с архивом Cleared — https://slack.com/help/articles/19693583638803-Get-your-work-done-from-the-Activity-view . Как показываются групповые упоминания — не описано.
- Обновлённый Activity (2026): единая лента, bulk-clear, напоминания; AI-приоритизация заявлена как **будущее**, сигналы не раскрыты — https://slack.com/intl/en-gb/blog/news/slack-activity-triage-for-notifications .
- VIP-список до 300 контактов, отдельная вкладка в Activity, на мобильном VIP наверху — https://slack.com/help/articles/34963579361683 . Это официальный аналог сигнала «кто спрашивает».
- Keywords уведомляют только при точном совпадении (регистр не важен) — https://slack.com/help/articles/201355156-Configure-your-Slack-notifications .
- Recap: каждое утро — что пропущено за прошлый день (или за несколько дней отсутствия); каналы выбирает пользователь; пункты с цитатами-ссылками на исходники; summaries — «непрочитанное / 7 дней / свой период» — https://slack.com/help/articles/25076892548883 , https://slack.com/help/articles/27918234552979-Tips-for-working-with-AI-in-Slack .
- Recaps считаются батчем ночью — https://engineering.salesforce.com/how-slack-ai-processes-billions-of-messages/ .
- Принципы дизайна Slack AI: «give you the means to verify the results», recap — «cut straight to what's most important», краткость — https://slack.com/blog/transformation/how-we-designed-slack-ai .
- Исследование slack.design: четыре стиля триажа (держать на виду до решения; переносить в таск-трекер; по счётчику непрочитанного; скимминг важного); жалоба «I can't tell what's urgent» — https://slack.design/articles/no-small-task-evolving-the-way-millions-catch-up-in-slack/ .

Публичных деталей о том, **как** Slack ранжирует важность в Recap/Activity, нет (проверено по блогу и help) — правила придётся задать самим.

---

## 2. Категории и сигналы

Модель — причины уведомлений GitHub [P] https://docs.github.com/en/rest/activity/notifications : `review_requested` («You, or a team you're a member of, were requested to review»), `mention` («specifically @mentioned»), `team_mention` («belong to a team that is mentioned»), `assign`, `author`, `comment`, `ci_activity`, `state_change`. При нескольких причинах GitHub показывает одну по фиксированному приоритету — https://docs.github.com/en/subscriptions-and-notifications/get-started/configuring-notifications .

Предлагаемые категории (выведены, не из одного источника):

| Категория | Сигналы |
|---|---|
| **review** | ссылка на MR/PR (`/merge_requests/`, `/pull/`), слова «ревью», «глянь», «посмотри MR», «review», `:eyes:` от автора |
| **question / ask** | моё `<@ID>` + `?` или повелительное («можешь», «нужно», «подскажи», «please»), DM ко мне |
| **incident** | «прод», «упал», «500», «инцидент», «срочно», «alert», 🔴 / `:red_circle:` (соглашение triage-каналов Slack [P] https://slack.com/intl/en-tw/blog/productivity/assign-and-complete-how-to-run-a-triage-channel ), бот алертинга + упоминание |
| **group** | `<!subteam^ID>` моей группы без моего `<@ID>` |
| **broadcast** | `<!here>`, `<!channel>`, `<!everyone>` |
| **fyi** | упоминание без вопроса/просьбы: «к сведению», «fyi», «cc», ссылка без вопроса |
| **social** | поздравления, эмодзи-только, `#random`/офтоп-каналы |

Классификация ручная по тексту + реакциям — у Slack нет поля «тип запроса».

---

## 3. Приоритизация

Первичные опоры:
- GitHub: утром спрашивать «Who am I blocking?» и смотреть по порядку `review-requested` → `mention` → `team-mention` → CI-падения — https://docs.github.com/en/subscriptions-and-notifications/tutorials/customizing-a-workflow-for-triaging-your-notifications .
- Google eng-practices: «One business day is the maximum time it should take to respond to a code review request»; не прерывать фокус ради ревью, отвечать в естественной паузе — https://google.github.io/eng-practices/review/reviewer/speed.html .
- Slack triage-каналы: 🔴 «needs an immediate response», 🔵 — в течение дня, ⚪ — вопрос — https://slack.com/intl/en-tw/blog/productivity/assign-and-complete-how-to-run-a-triage-channel .
- VIP как сигнал важного отправителя — https://slack.com/help/articles/34963579361683 .

Вторичные [S]:
- `@here`/`@channel` — шум, банить кроме срочного; mute вместо выхода — https://rushabh.substack.com/p/taming-slack .
- «Inbox zero» как метрика сомнителен — https://slack.com/blog/inbox-zero-and-other-productivity-myths .

Предлагаемый порядок (P0 выше):
- **P0** — incident с моим упоминанием или в моих каналах; DM/прямой вопрос, где ждут > 1 рабочего дня.
- **P1** — review request ко мне; прямой вопрос `<@me>`.
- **P2** — групповое упоминание моей группы, на которое никто из группы не ответил.
- **P3** — broadcast, FYI.
- **P4** — social (в дайджест не выводить, только счётчик).

Модификаторы: +1 уровень, если отправитель — VIP/лид/внешний партнёр; +1, если возраст > 1 рабочего дня (порог Google для ревью); +1, если в тексте «блокирует», «жду», «не могу продолжить», «срочно».

---

## 4. Когда тред считать закрытым

Первичных правил у Slack нет; есть соглашение 👀 = взял, ✅ = готово, и внутренний бот Slack считает незакрытыми запросы «без реакций» или «с 👀 без ✅» — https://slack.com/intl/en-tw/blog/productivity/assign-and-complete-how-to-run-a-triage-channel . Активити: ответ помечает прочитанным, но не «сделанным» — https://slack.com/help/articles/19693583638803-Get-your-work-done-from-the-Activity-view .

Эвристики (выведенные):
- **закрыт**: моё сообщение последнее в треде после упоминания; на исходном запросе стоит ✅ / `:white_check_mark:` / `:heavy_check_mark:`; автор написал «спасибо», «ок», «помогло», «понял», «решено», «thanks», «done» после моего ответа; MR из треда смёрджен (проверить в GitLab, если есть доступ); при групповом упоминании — ответил другой участник группы и автор подтвердил.
- **в работе**: на запросе моя 👀 без ✅ — это обещание, выводить как «обещал».
- **открыт**: после упоминания я ничего не писал; или после моего ответа автор задал новый вопрос / снова упомянул.

Ловушки:
- «ок» и «спасибо» бывают промежуточными («ок, а ещё…») — смотреть, нет ли после них `?` или нового упоминания.
- ✅ может стоять не на запросе, а на чужом сообщении в треде; учитывать только реакцию на исходное или от автора.
- 👀 от **другого** человека на групповом упоминании = кто-то взял; от меня = мой долг.
- Мой ответ «посмотрю завтра» — не закрытие.
- Ответ в канале вне треда или в DM не виден в `read_thread` — проверять `to:me`/DM автора.
- Бот-сообщения в треде (CI, деплой) не считаются «последним словом» человека.
- Отредактированное сообщение могло добавить упоминание позже — ориентироваться на `ts` треда, а не только на время первого сообщения.

---

## 5. Дедуп и агрегация

- Ключ — `(channel_id, thread_ts || ts)`. Несколько совпадений поиска в одном треде (личное + групповое + повтор) → одна запись с максимальной категорией/приоритетом (так же GitHub сводит несколько reasons в один) [P] https://docs.github.com/en/subscriptions-and-notifications/get-started/configuring-notifications .
- `search.messages` сам может «схлопнуть» близкие совпадения — не полагаться на него как на полный список [P] https://docs.slack.dev/reference/methods/search.messages .
- Группировать вывод по категории, внутри — по приоритету и возрасту; внутри треда показывать только последний запрос ко мне + число непрочитанных реплик.
- Одинаковые бот-алерты (повторы одного алерта) сворачивать в одну строку со счётчиком.

---

## 6. Формат дайджеста

Опоры: recap Slack — утро, «что пропустил», цитаты на исходники [P] https://slack.com/help/articles/25076892548883 ; «means to verify», «cut straight to what's most important», краткость [P] https://slack.com/blog/transformation/how-we-designed-slack-ai ; утренний порядок «кого я блокирую» [P] GitHub tutorial выше. Пользователи жалуются, что не видно срочного [P] slack.design выше.

Правила:
- Сначала «Нужно действие» (P0–P2), затем «Обещал» (мои 👀), затем «Проверь» (неуверенный статус), в конце свёрнуто FYI/broadcast со счётчиком.
- Строка: `[приоритет] #канал · автор · возраст — что хотят (одна фраза) — permalink`.
- Без пересказа треда; цитата — максимум короткий фрагмент.
- В шапке: период, сколько найдено / сколько открыто / сколько отброшено как закрытые (прозрачность фильтрации).
- Закрытые не показывать списком, только число (по желанию — раскрыть).

---

## 7. Ограничения и ловушки поиска

- 20 результатов по умолчанию, max 100 на страницу и 100 страниц; Tier 2 — https://docs.slack.dev/reference/methods/search.messages . Если MCP на `assistant.search.context` — 20/стр. и ~10 запросов/мин/пользователь — https://docs.slack.dev/reference/methods/assistant.search.context . Пагинировать до конца, пока `next_cursor` не пуст, но в пределах бюджета.
- Сортировка по умолчанию — по релевантности (`score`); для дайджеста нужна `timestamp`.
- Даты: `after:`/`before:` принимают день; включительность и часовой пояс не задокументированы (Slite прямо советует тестировать границы) — https://slite.com/learn/how-to-search-in-slack . Брать `after:` на день раньше и дофильтровывать по `ts`.
- Бот-сообщения: в `assistant.search.context` исключены по умолчанию (`include_bots`) — алерты могут пропасть.
- `search.messages` с user token учитывает фильтры поиска из UI пользователя (исключённые каналы) — https://docs.slack.dev/reference/methods/search.messages .
- Групповые упоминания: официально не описано, ищутся ли они по `<!subteam^ID>` или `@handle` [?]. Нужна эмпирическая проверка; фолбэк — `read_channel` по каналам, где группа обычно упоминается.
- Поиск по своему упоминанию — тоже не задокументирован модификатором [?]: проверить, работает ли запрос с `<@MY_ID>` или `@display_name`; упоминания по display name ломаются при переименовании.
- Поиск видит только каналы, где я участник/доступные мне; Slack Connect и гостевые ограничения для групп — https://slack.com/help/articles/212906697-Create-a-user-group .
- `reply_users` может содержать ID ботов — https://docs.slack.dev/reference/methods/conversations.replies .
- Чтение тредов дорого по rate limit для неmarketplace-приложений (1/мин, 15 сообщений) — https://docs.slack.dev/changelog/2025/05/29/rate-limit-changes-for-non-marketplace-apps .

---

## Применение к скиллу

Входные параметры: `N` дней (по умолчанию 3; в понедельник — с пятницы), мой user ID, список ID и хэндлов моих групп, список VIP/лидов, «шумные» каналы для исключения. Хранить в конфиге скилла, профиль брать `read_user_profile` один раз.

Шаги:
1. **Сбор (поиск, `sort=timestamp`, `after:` = сегодня − N − 1 день):**
   - `<@MY_ID>` (и вариант `@display_name`, если первый пуст) — личные;
   - для каждой группы `<!subteam^GID>` / `@handle` — групповые;
   - `to:me` — DM;
   - `is:thread with:@me` — треды, где я участвовал (ловит продолжение без упоминания);
   - мои 👀 поиском не найти: `has::eyes:` не фильтрует по тому, кто поставил реакцию; 👀 проверять при чтении треда;
   - `-in:` шумные каналы.
   Пагинировать до исчерпания, но не более ~10 вызовов поиска на прогон.
2. **Дедуп** по `(channel, thread_ts||ts)`; отбросить сообщения от меня и от ботов без упоминания.
3. **Предклассификация по тексту** (без чтения тредов): direct / group / broadcast по шаблону упоминания; review — по ссылке MR/PR; incident — по ключевым словам; social — по каналу/эмодзи.
4. **Чтение тредов** только для кандидатов P0–P2 (`read_thread`), в порядке приоритета; лимит ~20 тредов, остальное — «не проверено».
5. **Статус** по правилам раздела 4: закрыт / обещал (моя 👀) / открыт / проверь. Групповое упоминание закрыто, если ответил другой участник группы.
6. **Приоритет** по разделу 3 + модификаторы (VIP, возраст > 1 рабочего дня, слова блокировки).
7. **Вывод** по разделу 6, по-русски, коротко, каждый пункт с permalink. Только чтение: ничего не отправлять, реакции не ставить.

Обязательные проверки при первом запуске (эмпирика, т.к. не задокументировано): ищется ли `<@ID>` и `<!subteam^ID>` поиском MCP; включительность `after:`; попадают ли бот-сообщения; какой метод под капотом MCP (`search.messages` или `assistant.search.context`) — от этого зависят page size и приватные каналы.

Не делать: считать тред закрытым только потому, что я его прочитал; скрывать неуверенные статусы; выводить полный пересказ треда; полагаться на один поисковый запрос.
