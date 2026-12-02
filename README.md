# AI Gnostic, the Model-Agnostic Business Brain

**A guided interview that turns what's in your head, your website, your pitch deck, your brochure, your research, (etc) into files any AI assistant can actually commit to memory to use and reuse.**

Your AI assistants start every conversation knowing nothing about your business. They keep forgetting what you sell, how you sound, or what you decided a few weeks ago. Its not just hallucination, its dementia. So every chat begins with ten minutes of re-explaining.

This is a fix: eight short markdown files that get read before it answers, and a set of interview prompts that you walk through to get them written. No software, no dependencies, no vendor. Maybe an hour of your time, once, so *all* of the LLM models you use get and stay informed about you and your business. 

---

## Quick start

1. Download or clone this repo.
2. Read [`WHICH-VERSION.md`](WHICH-VERSION.md) — one person, or several?
3. Open that folder's `00-START-HERE.md`.
4. Start with sitting 00: attach nothing, paste the prompt, find out what your assistant already thinks it knows about you.
5. If you have a website, deck, or brochure, do sitting **00.5** next — the assistant drafts the eight files from what you already wrote, and you **correct** instead of composing from nothing. See [`examples/fictional-tea-company/`](examples/fictional-tea-company/README.md) for a fictional finished set.

There's nothing to install.

---

## Tool-agnostic by design

This works with any assistant, and it isn't built around any of them. The brain is eight markdown files in a folder you own.

Getting them in front of an assistant takes one of three shapes, and every tool offers at least the third:

| Shape | What it looks like | Effort |
| --- | --- | --- |
| A saved workspace | Files plus standing instructions that persist between chats | Set up once |
| Standing instructions only | A settings field applied to every conversation | Once, then attach files per task |
| Attach per chat | Two or three relevant files plus a pasted instruction block | 15 seconds, works everywhere |

`03-load-the-brain/tools/` has a page each for the common assistants, one for local and open models, and `any-assistant.md` for anything not listed — including tools that don't exist yet.

Two people in the same business can use different assistants and still give the same answers, because they're reading the same files. Where a tool offers a *shared* workspace, that's the best version: one copy, one update, everyone current.

**Nothing here depends on a vendor staying in business, holding a price, or keeping a feature.** The files are text. They open in any editor, sync in any folder, and run against a model on your own laptop if you want.

---

## Why this exists

Most "AI memory" projects solve the problem with infrastructure: a vector store, a knowledge graph, an ingestion pipeline, a nightly job. That works at scale and needs a technical owner to keep it alive.

A business with two or five people has neither the corpus to justify it nor the person to maintain it. What it has is a few hundred facts that matter, living in one or two heads, and an AI that asks for them again every morning.

Writing them down solves it. The hard part was never storage — it's extraction. Most of this repo is the extraction.

---

## What's in the box

Two versions. They differ by **how many people work in the business**, not by which tool anyone uses.

```
├── WHICH-VERSION.md            ← start here
├── examples/
│   └── fictional-tea-company/  ← fictional complete set (demo only)
├── solo-operator-brain/        ← you run it on your own
└── shared-business-brain/      ← two or more of you
    ├── 00-START-HERE.md
    ├── 01-interviews/          ← 11–12 prompts, one per sitting
    ├── 02-brain-files/         ← the 8 files, blank
    ├── 03-load-the-brain/      ← getting them in front of any assistant
    │   └── tools/              ← per-tool pages + a generic one
    └── 04-checks/              ← 5 checks for jobs that recur
```

### The eight files

| File | Holds |
| --- | --- |
| `business.md` | What you do, who buys, what constrains you |
| `offerings.md` | Products or services: prices, contents, timings, restrictions |
| `customer-faq.md` | The questions you answer over and over, plus what to escalate |
| `offer-rules.md` | What you discount, what you never discount, and why |
| `decisions.md` | The log. One line per decision, forever |
| `voice.md` | How you sound, built from real examples |
| `relationships.md` | Clients, partners, suppliers, concentration risk |
| `channels.md` *(shared)* / `how-i-work.md` *(solo)* | Tools and owners / how the week runs and what only you know |

---

## How it works

**Interviews → files → loaded into whatever you use.**

Each sitting is one file, one chat, about ten to twenty minutes (voice sittings
run a little longer). You attach the blank file — or a **prefilled** file after
sitting 00.5 — paste the prompt, answer questions. The assistant writes the
finished file at the end. You save it, do the two-minute **quality check** at
the bottom of the prompt, and close the chat.

**Prefill before cold compose.** Correcting a draft is easier than inventing
facts in chat. Sitting 00.5 ingests material you already have and tags each
line with a source; later sittings verify rather than start blank.

Five checks then cover the jobs that recur — voice and fact-checking on customer-facing copy, escalation routing on customer replies, rule-checking on any proposed discount, and a monthly review that catches staleness and contradictions. How automatic they are depends on your tool; they're written as plain prose so they work either way.

---

## Design decisions worth knowing

These are the choices that make it work, and the ones to preserve if you fork it.

**One chat per file, never one long chat.** Over a 70-minute conversation these tools drift in a predictable direction: they start batching questions, accept vague answers, and eventually draft answers for you to nod at. Short chats keep it sharp.

**The assistant is forbidden from offering answers you can agree to.** The single most important rule in every prompt. A fluent, agreeable model interviewing a tired founder about a hard topic will happily suggest "would you describe your voice as knowledgeable but unpretentious?" — and a sentence nobody wrote becomes policy. Every prompt makes you say it in your own words first.

**Skipping is a first-class action.** Every question can be skipped, which writes `[UNKNOWN — still to decide]` into the file. A marked hole is honest and gets filled later; an invented answer becomes a fact the whole business works from.

**Examples beat adjectives.** The voice file is built from quoted real writing,
not from a description of tone. Voice sittings **harvest** 10–15 pieces first,
use **contrast pairs** and a **blind draft** test, and optionally a second
person who reacts to specific lines — not adjectives.

**Correcting beats composing.** Sitting 00.5 drafts brain files from existing
material with per-line source tags. Gaps stay `[UNKNOWN]`. The rest of the
kit is verification.

**Sitting 00 harvests, but doesn't trust.** Your assistant may hold months of accumulated context about you — some told, some inferred, some stale, and in some tools none at all. The first sitting asks it what it can actually see, then dumps what it has and marks each line by source. In the shared version, everyone runs it separately and then compares lists, which is usually the most surprising ten minutes in the kit: two people's assistants have been learning divergent versions of the same business, privately, for months.

**The folder is the brain, not the workspace.** Eight text files you own. A project, a Gem, an agent — each is one convenient container. This is what makes the whole thing portable.

---

## What this does *not* do

It doesn't read your email overnight, enrich contacts while you sleep, or learn on its own. Those systems exist and they need a full-time technical owner. At this size the upkeep costs more than the insight.

And it only works if someone writes to it. After any conversation that settles something, ask the assistant to write the line for `decisions.md` and paste it in. Two minutes. **That habit is the entire learning loop — everything else here is scaffolding around it.** A brain nobody writes to is a folder of ageing documents within a quarter.

---

## Adapting it

The kit is written for small businesses in general, which means it fits none of them perfectly. Two intended escape hatches:

- **Sitting 01 (or 02) reshapes the rest.** It ends by telling you which later sittings need adapting for your kind of work — a service business reframes the offerings sitting around rates and availability rather than stock.
- **The prompts are yours.** Every file here is plain markdown with no magic in it. Edit the questions, drop the sittings that don't apply, add ones that do.

If you adapt it for a specific trade — a salon, a studio, a contractor, a clinic — that's a useful fork, and a good PR.

---

## Contributing

Issues and PRs welcome. Particularly useful:

- **Trade-specific variants.** The generic version is necessarily thinner than a tailored one.
- **New tool pages.** `03-load-the-brain/tools/` should cover whatever people actually use. If your assistant isn't there and you've worked out the best setup, that's a short, high-value PR.
- **Prompt fixes.** If a sitting reliably drifts, produces vague files, or asks something meaningless in your line of work, that's a bug — report it with what happened.
- **Translations.** The files are prose; nothing blocks this.

See [CONTRIBUTING.md](CONTRIBUTING.md). Please keep the design decisions above intact, especially the "never offer an answer to agree to" rule. It's the one that quietly protects the quality of everything downstream.

---

## Provenance

Built for a real client — a small Brooklyn tea company — and generalised
afterwards. The original was pre-filled from months of consulting context,
which made it stronger than a cold start. Sitting **00.5** and the redesigned
voice path close that gap for new users.

See [`examples/fictional-tea-company/`](examples/fictional-tea-company/README.md)
for a clearly labeled **fictional** complete set (not real customer data).

---

## Licence

[MIT](LICENSE). Use it, fork it, adapt it for your trade, sell services around it — just keep the notice.

## A note on names

This is an independent project with no affiliation to, and no endorsement from, any AI company. Product names in `03-load-the-brain/tools/` are trademarks of their respective owners, and appear only to describe how to set the brain up in each one.
