# The five checks

Each folder holds one `CHECK.md`: a short instruction sheet for a job that
comes up often, and the things that must not be got wrong in it.

| Check | Fires when | What it protects |
| --- | --- | --- |
| content-draft | Writing anything customer-facing | Voice, no invented facts, no unsupportable claims |
| customer-reply | Answering a customer | Correct routing, and escalation of the hard ones |
| decision-log | A conversation settles something | The entry actually gets written |
| offer-check | Any proposed discount or price change | Your own rules, and the measurement |
| monthly-review | Once a month | Gaps, staleness, contradictions, drift |

## Using them

How much of this is automatic depends on your tool, not on the checks.

**If your assistant supports loadable skills or tools that fire on their own**
- convert each `CHECK.md` into that format, using the "Use this when" line as
the trigger description. `../03-load-the-brain/tools/claude.md` shows the
exact shape for one such system.

**If it has standing instructions but no automatic loading** - fold the two
or three checks that matter most into those instructions, and keep the rest
to hand.

**If it has neither** - keep this folder open and paste the relevant check
above your question. Takes ten seconds and works everywhere.

The checks are plain prose on purpose. Nothing in them depends on a
particular product, and they will outlive whichever one you are using.

## Make them yours

These are written for a small business in general. Once your files are filled
in, it is worth rewriting a check to match how you actually work. They are
yours to edit.
