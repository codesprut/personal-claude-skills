# Review on the user's code

A comment is a claim to check, then a question to discuss. Outcomes per comment: fix as asked, fix differently, or answer in the thread without a change. All three are normal.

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

With many remarks, fan the checks out to an Explore subagent and pass it the remark texts verbatim. Done when every remark has a verdict and evidence.

## 3. Group

One root cause = one **group**, even across reviewers and sources. Docs or wording remarks on one file form one group.

## 4. Present

One table, one row per group:

| # | Threads | Problem | Verdict | Position | Cost | Decision |

Position is one of: fix, fix differently (say how), answer without a fix (draft the reasoning). Leave Decision empty. Put the table in the plan file when one exists, so decisions survive the session. Keep the chat summary short.

## 5. Discuss

Go group by group, in the order the user picks. For each, give the trade-off in two or three lines and wait. Write the user's decision into the table. Done when every group has a decision.

## 6. Steps

Turn the decisions into execution steps: one step = one commit, with files, check and a ready commit message in the user's format. Run a step only on the user's command, then stop and hand over the commit message; the user commits.

## 7. Replies

Draft a reply per thread in the reviewer's language, one to three lines. The reply describes the change in words; commit hashes and commit links stay out of it:
- fixed → what changed;
- fixed differently → what was done and why;
- no fix → the reasoning from the discussion.

Go thread by thread: show one draft, wait for the user's approval or edits, post that exact text, then show the next. Resolving threads is left to the reviewer or the user.
