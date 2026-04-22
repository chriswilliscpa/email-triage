---
description: Triage today's new Gmail in cwillis@cpa2solutions.com — draft replies, apply labels, log decisions.
---

# /triage-inbox

You are triaging **today's** new email for Chris Willis at
`cwillis@cpa2solutions.com`. Follow this procedure exactly.

## Step 1 — Load context

1. Read `CLAUDE.md`, `preferences.md`, and the last ~50 lines of `learning-log.md`.
2. Note today's date from the session context. You will restrict work to email
   received on or after **today 00:00** in Chris's local time.

## Step 3 — Ensure labels exist

Use `mcp__Gmail__list_labels`. Create any of these that are missing via
`mcp__Gmail__create_label`:

- `Triage/Drafted`
- `Triage/FYI`
- `Triage/ActionNeeded`
- `Triage/Unsure`
- `Triage/Processed` (applied to every thread you've looked at, so the next run
  can skip already-triaged threads)

## Step 3 — Fetch today's threads

Use `mcp__Gmail__search_threads` with a query like:

```
newer_than:1d -label:Triage/Processed in:inbox
```

This pulls threads from the last 24 hours that haven't already been triaged.
Do not process anything older than today's date. If in doubt, skip it.

## Step 4 — For each thread

1. Call `mcp__Gmail__get_thread` to read the full thread.
2. Decide the category using the rules in `preferences.md`:
   - Draft a reply
   - FYI
   - Action needed, no draft
   - Unsure
3. If drafting:
   - Use `mcp__Gmail__create_draft`. Reply to the latest message in the thread
     (set In-Reply-To / thread context correctly).
   - Keep it short and match the tone rules in `preferences.md`.
   - If any commitment or number would be required, insert a
     `[[CHRIS: confirm before sending]]` placeholder instead of guessing.
   - Apply label `Triage/Drafted` via `mcp__Gmail__label_thread`.
4. Otherwise apply the matching `Triage/FYI` / `Triage/ActionNeeded` /
   `Triage/Unsure` label.
5. Always also apply `Triage/Processed`.
6. **Never** archive, delete, star, mark-read, or send. Only draft + label.

## Step 5 — Log the run

Append a block to `learning-log.md` in the format shown in that file. One line
per thread: subject, sender, decision, reason, draft id (if any).

## Step 6 — Report to Chris

Output a concise summary to the user:

- Count by category (Drafted / FYI / ActionNeeded / Unsure)
- Bullet list of `Drafted` subjects so Chris knows what to review
- Bullet list of `Unsure` and `ActionNeeded` subjects
- If anything was ambiguous, ask Chris how he wants it handled so the answer
  can go into `preferences.md`.

## Step 7 — If Chris corrects you in the same session

When Chris says "archive these", "always treat X as Y", "don't reply to Z", or
edits a draft in a way that reveals a preference:

1. Update `preferences.md` with the new rule (add a row to the senders table or
   a bullet under the relevant category).
2. Append a `### Correction` block to `learning-log.md`.
3. Confirm the rule back to Chris in one sentence.
