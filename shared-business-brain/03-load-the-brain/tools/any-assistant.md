# Any assistant

Use this if your tool is not listed, or if you would rather not tie the brain
to a product at all.

## Work out which shape you have

**Does it let you save files and instructions in a container that persists
between chats?** - a Project, a Gem, an agent, a workspace, a custom
assistant. If yes, put `01-standing-instructions.md` in the instructions
field and the eight files in the knowledge area. Done.

**Does it have a settings field applying to every conversation?** - custom
instructions, a system prompt, a persona. If yes, put a trimmed version of
`01b-instructions-for-a-single-chat.md` there and attach files per task.

**Neither?** Attach the two or three relevant files at the start of a chat,
paste `01b-instructions-for-a-single-chat.md` above your question, and ask.
This works everywhere and costs about fifteen seconds.

## Which files for which task

- Writing something customer-facing: `voice.md`, `offerings.md`
- Answering a customer: `customer-faq.md`, `offerings.md`
- A pricing or promotion question: `offer-rules.md`, `decisions.md`
- A "should we" question: `decisions.md`, `business.md`

Two or three files beat eight. Assistants read a short relevant set more
carefully than a long mostly-irrelevant one, and it costs less everywhere
that metering applies.

## Two questions worth asking of any tool

**Does it remember between conversations, and is that memory shared?** Where
memory exists it is almost always per-login and private. That is why sitting
00 asks the assistant what it can see, and why the files exist at all.

**Does it read your folder live, or hold a copy?** Live reading means no
re-upload step and no stale copies. A copy means somebody has to re-load it
when files change. Neither is wrong; know which you have.
