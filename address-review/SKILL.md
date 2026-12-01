---
name: address-review
description: Work through review comments on the user's MR/PR. Use when the user's MR/PR got review comments (замечания ревью, комментарии к MR, треды ревьюера) and they want to work through, discuss, fix or answer them.
---

# Address review

A comment is a claim to check, then a question to discuss. Outcomes per comment: fix as asked, fix differently, or answer in the thread without a change. All three are normal.

Decisions belong to the user: your position opens the discussion, and code changes wait for their command. Writing to GitLab, GitHub or Slack (replies, resolving, approval) happens only on an explicit yes for that exact text.

## 1. Collect

Gather every open remark:
- MR/PR threads: GitLab `get_merge_request` with `include: ["discussions"]` (or `gh` for GitHub). Keep resolvable, unresolved, non-system notes. The discussions list stops at 50 and its cursor is ignored, so when `hasNextPage` is true, the newest threads are missing. Fetch `include: ["notes"]` with `notes_last: 100` (save it to a file, it is large) and take every non-system note.
- Other sources the user names: QA threads in Slack, Jira comments.

Done when every open remark is listed with its thread id and author.

## 2. Verify

Check each remark against the current branch, not the diff the reviewer saw. Give each a **verdict** with `file:line` evidence:
- *confirmed* — the problem is in the code now;
- *already fixed* — name the commit;
- *not reproduced* — say what you checked;
- *disagree* — the code is right, say why.

With many remarks, fan the checks out to an Explore subagent and pass it the remark texts verbatim.

## 3. Present

One table, one row per root cause — merge threads across reviewers and sources; wording remarks on one file share a row:

| # | Threads | Problem | Verdict | Position | Cost | Decision |

Position is one of: fix, fix differently (say how), answer without a fix (draft the reasoning). Leave Decision empty. Put the table in the plan file when one exists, so decisions survive the session. Keep the chat summary short.

## 4. Discuss

Go row by row, in the order the user picks. For each, give the trade-off in two or three lines and wait. Write the user's decision into the table.

## 5. Fix

Turn the decisions into steps under the user's commit rules, each with files, a check and a ready commit message.

## 6. Reply

Draft a reply per thread in the reviewer's language, one to three lines, describing the change in words without commit hashes or links:
- fixed → what changed;
- fixed differently → what was done and why;
- no fix → the reasoning from the discussion.

Show one draft, wait for approval or edits, post that exact text, then the next. Resolving threads is left to the reviewer or the user.
