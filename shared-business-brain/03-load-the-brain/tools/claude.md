# Claude

**Shape:** persistent workspace (Projects), shareable on multi-user plans.

## Projects

1. Create a Project named after the business.
2. Paste `01-standing-instructions.md` into its custom instructions.
3. Upload the eight files to the Project's knowledge.
4. Add the checks as Skills, below.

On a multi-user plan, share the Project and you have one genuinely shared
brain: one upload, everyone has it, updates reach the whole team at once. On
an individual plan, Projects work but cannot be shared between accounts, so
each person builds their own from the same folder.

On the free tier there are no Projects. Use
`01b-instructions-for-a-single-chat.md` and attach two or three relevant
files per chat.

## Turning the checks into Skills

Claude supports Agent Skills, which load automatically when a matching task
comes up. For each folder in `04-checks`, create a file named `SKILL.md` with
this at the top, then the body of `CHECK.md` underneath:

```
---
name: offer-check
description: <paste the "Use this when" line from CHECK.md>
---
```

The `description` is what decides when it fires, so keep the trigger words in
it.

## Notes

- Claude's memory is per-account and never shared, on any plan.
- Project knowledge does not sync from your folder. Re-upload changed files.
