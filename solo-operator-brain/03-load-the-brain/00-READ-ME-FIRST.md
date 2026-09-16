# Loading the brain into your AI

The brain is eight markdown files in a folder. That folder is the real thing.
Everything below is just a way of putting those files in front of an
assistant, and none of it is specific to one company's product.

## The three shapes

Almost every AI tool offers one of these. Find yours in `tools/`, or use the
third, which works everywhere.

**1. A persistent workspace.** A container that holds files and standing
instructions, so every new chat starts with the brain already loaded. Best
option where it exists. Some are shareable across a team, some are not.

**2. Standing instructions only.** No file storage, but a settings field that
applies to every conversation. Put a condensed brain there and attach the
detail when you need it.

**3. Attach per chat.** No storage, no settings. Attach the two or three
relevant files at the start of a conversation and paste the instruction
block. Works in literally everything, including tools that launch next year.

## Set-up, whichever shape you have

1. Put the eight finished files in a folder you control.
2. Open `tools/` and follow the page for your assistant. If it is not listed,
   use `tools/any-assistant.md` - it covers all three shapes generically.
3. Use `01-standing-instructions.md` wherever your tool keeps persistent
   instructions, or `01b-instructions-for-a-single-chat.md` if it has none.
4. Set up the five checks in `04-checks` the way your tool supports.

## One combined file, if you work on a phone

Ask your assistant, with all eight attached: *"Join these into one file called
`whole-brain.md`, keeping every heading and changing no wording. Put a
contents list at the top."* Regenerate it when the files change. It is a
copy, never the master.

## Sharing

Send these files to anyone useful - a freelancer, a VA, whoever covers for
you, your accountant. See `03-sharing-the-brain.md`.

## The habit that makes it work

After any conversation that settles something, ask your assistant to write the
line for `decisions.md`. Paste it in. Two minutes.

Without the habit this becomes a folder of ageing documents and your AI keeps
forgetting exactly as it does today.
