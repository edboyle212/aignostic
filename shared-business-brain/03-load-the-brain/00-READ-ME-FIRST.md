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

## You do not all need the same tool

One of you can use one assistant and one another. Everyone reads the same
eight files, so everyone gives the same answers.

Where your tool offers a **shared** workspace, use it: one copy, one upload,
and an update reaches everyone at once with nothing to announce. That is the
best version of this. Where it does not, each person keeps their own copy of
the same files and somebody says when they change.

## What holds it together

- **A folder** everyone can open. Drive, Dropbox, anywhere.
- **One person who keeps the master copy current**, named in `channels.md`.
  A maintenance job, not a gate - anyone can share these files with anyone.
  See `03-sharing-the-brain.md`.
- **One announcement** when a file changes, so unshared copies get re-loaded.

## One combined file, for phones and limited tools

Ask your assistant, with all eight attached: *"Join these into one file called
`whole-brain.md`, keeping every heading and changing no wording. Put a
contents list at the top."* Regenerate it when the files change. A copy,
never the master.

## The habit that makes it work

After any conversation that settles something, ask your assistant to write the
line for `decisions.md`. Paste it into the file in the shared folder. Two
minutes.

Without the habit this becomes a folder of ageing documents and everyone
drifts back to their own private version of the truth.

## The limit no tool removes

Assistant memory, where it exists at all, is tied to one login. What one
person says in a private chat stays invisible to everyone else, whatever
either of you is using. The eight files are the only common ground. That is
what `decisions.md` is for.
