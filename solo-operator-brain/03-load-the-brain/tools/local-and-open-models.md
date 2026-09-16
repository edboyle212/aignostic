# Local and open models

**Shape:** whatever you build. Usually a system prompt plus files in context.

## The simple version

Put `01-standing-instructions.md` in the system prompt. Paste or load the two
or three relevant files into context for the task at hand. Eight short
markdown files are small enough that most local context windows hold the lot.

## If you are running something with retrieval

The eight files chunk cleanly on their headings. They are small - this is a
few hundred facts, not a corpus - so plain full-file context usually beats
retrieval here and is easier to debug.

## The checks

`04-checks` are plain prose. Prepend the relevant one to the system prompt for
a given task, or keep them as separate prompt templates.

## Why this matters

If you can run the brain against a local model, nothing in this system
depends on any vendor staying in business, keeping a price, or keeping a
feature. That is the point of it being eight text files.
