---
name: client-report
description: >
  Turn git changes into a short plain-language report for a non-technical
  client: what was fixed or added, how to check it, what is pending. No code.
  Use for /client-report, "write a client update", "report for my client",
  "client handover", or "explain this work to a non-technical person".
---

# client-report

Write a report that a client with no coding knowledge understands in one read and can forward as is.

## Scope

Use the range the user gives: dates, commits, branch, tag or PR. With no range:

1. On a feature branch: commits since it left the default branch.
2. Otherwise: commits from the last 7 days.
3. No commits there: uncommitted changes.

State the range used in the note to the user. Not a git repository, or no changes: say so and stop.

## Gather

1. Read the commit list and the diff. Commit messages can be wrong; the diff decides.
2. Work out what each change means for someone using the product.
3. Judge the end result. Work that was later reverted is not reported as done.
4. Look for proof of testing: tests run in this session, CI results, or the user's word. Run the project's tests if that is quick and safe.
5. Look for unfinished work: TODOs added in the range, "WIP" commits, disabled features, uncommitted changes.

Only read the repository. Do not commit, push, deploy or send anything.

## Report

Use this format, in the user's language or the client language they name. Omit any empty section.

```markdown
# Update: <project>, <period>

<1-2 sentences: the most important result for the client.>

## Fixed
- **<problem as the client saw it>:** <what works now>

## New
- **<feature>:** <what they can do with it>

## How to check
1. <click-by-click step, and what they should see>

## Still pending
- <item, and what is left>

## Needed from you
- <decision, access or content the client must give>
```

## Rules

- Describe effects, not work. Not "added a null check in the cart service" but "The cart no longer crashes when it is empty."
- No code, file names, commit IDs, branch names or library names. Explain a technical term if it cannot be avoided.
- Internal work with no visible effect: at most one line, such as "Internal cleanup to make future changes easier."
- Never invent benefits, numbers, dates, prices or hours.
- Say "fixed" only when the change is checked. Otherwise say "changed, final testing pending".
- A change in the code is not always live. Do not say it is live unless there is proof.
- Do not promise deadlines or future work the user did not mention.
- Do not blame anyone, and do not hide a problem that affects the client.
- Never include passwords, keys, personal data or details that help an attacker.
- One page at most. Group small changes together.

## Note to the user

After the report, under a separate line, add a short `**Before you send:**` list for the user only. Include only what applies:

- the range covered
- what was not tested, or whether the change is live is unknown
- anything guessed from the code that they must confirm
- sensitive findings, such as a password in the code, a data leak or data loss. Say what it is and where, without the secret value. The user decides how to tell the client.

Give the report in chat. Write a file only if asked.
