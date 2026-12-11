# PIM (Personal Intelligence Model)

**Your personal memory, written for AIs.** PIM is an empty, ready-to-use Git repository
template that gives you a structured memory any AI agent can read, extend and maintain:
the people in your life, your work, projects, health, money, bills and papers, habits,
notes, tastes and opinions.

- **Markdown notes**, linked to each other, one per topic, with a standard header.
- **15 note types** for a whole life: profile, people, organizations, places, experiences,
  work, projects, health, finances, documents and bills, habits, knowledge, opinions,
  preferences, sources.
- **A compact index** the AI reads first, instead of loading everything.
- **Full traceability**: every fact points back to the input it came from (`inbox/`) and to
  the run that filed it (`history/`).
- **Three privacy levels** (`shareable`, `private`, `sensitive`), enforced by exports;
  health and money are `sensitive` by default.
- **Deadlines**: bills, renewals, appointments and warranty ends carry a `due` date;
  `audit` lists what is overdue or coming soon.
- **A single tool, no dependencies**: `python3 scripts/pim.py` (Python 3.9+, standard
  library only).
- **Works with any agent**: the rules live in `AGENTS.md`.

This repository contains no personal data: only the model, the tool and a fictional demo
(`examples/demo/`).

## Getting started

1. Create your repository from this template ("Use this template" on GitHub) and make it
   **private**.
2. Clone it, then open an agent on it:
   ```bash
   git clone git@github.com:<you>/<repository>.git && cd <repository>
   python3 scripts/pim.py check
   ```
3. Tell the agent: **"Start PIM"**. It follows `routines/onboarding.md`: a short interview
   about you, the people around you, your work, your providers and your projects, filed as
   notes.
4. Then, as you go: tell it things, drop in bills, notes and documents, and answer the
   questions the memory asks to fill its gaps.

To see what a filled memory looks like:

```bash
python3 scripts/pim.py --root examples/demo find dentist
python3 scripts/pim.py --root examples/demo brief "home insurance" --max sensitive
python3 scripts/pim.py --root examples/demo audit
```

## Plug in any agent

| Agent | How it finds the rules |
|---|---|
| Claude Code (terminal, desktop, web, mobile) | `CLAUDE.md` → `AGENTS.md` |
| OpenAI Codex, and most coding agents (Cursor, Aider, Jules, Zed…) | `AGENTS.md` directly |
| Gemini CLI | `GEMINI.md` → `AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md` → `AGENTS.md` |
| Any other agent with file and shell access | tell it once: "Read AGENTS.md and follow it." |
| A chat AI without repository access | give it `python3 scripts/pim.py bundle --max shareable --out context.md` (read-only) |

The agent needs to read files, run `python3` and `git`, and push to your repository. An AI
that can only read cannot remember anything new: it says so.

## Day to day

| I want to… | I tell the agent… |
|---|---|
| Remember something | "Remember that…", or I paste a text, attach a file. |
| File a bill | I attach it: it becomes a `document` note with its amount and due date. |
| Submit a document without keeping it | "Filter it": the useful parts are extracted, the document is kept nowhere. |
| Check that it is saved | The agent ends with `SAVED to the remote: …`. Otherwise it is not saved. |
| Query the memory | "When is my car insurance renewed?", "What did the dermatologist say?": the agent reads the index, then the notes, and cites them. |
| See what is coming | "What is due this month?" (`audit`). |
| Fill the gaps | "Ask me a question." |
| Fix a note | Tell the agent, or edit the file; the index rebuilds. |

## Repository layout

```
AGENTS.md             rules for every agent (CLAUDE.md, GEMINI.md, .github/ point to it)
schema/types.json     types, statuses, levels, limits (read by the tool)
schema/notes.json     structure of each note type
templates/            note and source templates
memory/               the notes, one folder per type
sources/              one note per reference document
inbox/                record of every input (+ attachments/)
history/              one file per run: the log
questions/            question reserve
reviews/              weekly reviews
index/                generated: overview.md, catalog.jsonl, topics/, gaps.md
routines/             onboarding, daily and weekly routines, GitHub workflows
scripts/pim.py        the tool
tests/                automated checks
examples/demo/        fictional memory of an imaginary person
```

A note = a header (`id`, `type`, `title`, `created`, `updated`, `status`,
`confidentiality`, `due`, `review_by`, `provenance`, `links`, `aliases`, `keywords`,
`topics`, `summary`) and a text that says what is true, simply; "to be confirmed" is the
only uncertainty marker.

## Guarantees

- **No duplicates**: an input's id comes from its content; `begin` answers
  `ALREADY PROCESSED` for an input already filed.
- **Nothing is lost**: the input is written before any note; an interrupted run stays
  `in-progress` and `status` reports it.
- **Two sessions never overwrite each other**: `save` replays the commit on top of the
  remote state; a conflict outside the index = stop, nothing overwritten, never `--force`.
- **No secrets**: `check` and `capture` refuse passwords, API keys, tokens, IBANs.
- **Freshness**: deadlines and notes due for review are listed by
  `python3 scripts/pim.py audit`.

Checks: `python3 scripts/pim.py check` and `python3 -m unittest discover -s tests`.
To run them on GitHub at every push: `routines/github/README.md`.

## Privacy

Your memory is yours: keep the repository **private**. Its content exists on your
machines, at your Git host and at the AI provider while it works: choose them
accordingly. Health and money notes are `sensitive` and are only read when a request is
about them. **A deleted file remains in Git history**: for a sensitive document (bank
statement, medical file, ID), use filter mode. PIM records facts; it is not a doctor, a
lawyer or a financial advisor.

## License

MIT — see `LICENSE`. The model is free; the memory you put in it is yours.
