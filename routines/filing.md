# Feeding the memory without scattering it

Filing guide for every agent, for every input (note, message, document, bill, answer).
The structure of each note is set in `schema/notes.json`; `python3 scripts/pim.py guide <type>`
prints it. `save` puts every note back into shape and refuses what it cannot fix.

## The principle: one fact, one place

Every piece of information has **one** place, the one where it will be looked for first.
Other notes link to it. Write to be found and read fast: one sentence per fact, subject
first, the full date.

## What goes where

| I receive… | It goes in… | Section |
|---|---|---|
| Who I am, my background, my values | `profile` | In short, Background |
| Someone in my life, how we met, their birthday | their `person` note | Our story, Good to know |
| What I do with my bank, insurer, school, shop | its `organization` note | What I do with them |
| A city or home where I lived, a good address | a `place` note | My life here, Good addresses |
| A trip, an event, a period of life | an `experience` note | Steps, Story |
| My job, my tasks, my colleagues | the `job` note | What I do, People |
| A goal and what to do next | a `project` note | Goal, Next steps |
| A diagnosis, a prescription, a test result | a `health` note (+ `source` for the report) | What to know, Treatment, Results |
| A contract, a subscription, an insurance, a loan | a `finance` note | Key facts, What it covers |
| An invoice, a receipt, a warranty, an official letter | a `document` note, linked to its organization | Key facts, To do |
| A routine, a recurring chore | a `habit` note | How, Why |
| Something I learned, a how-to, a note | `knowledge` | free sections |
| What I think about something | `opinion` | free sections |
| What I like or dislike | `preference` | free sections |
| A reference document | a `source` note, and the facts in the notes they concern | links to the source |

For a given text, `python3 scripts/pim.py where "<text>"` lists the notes it names.

## Money and papers

- A bill to pay or a renewal sets `due` (YYYY-MM-DD) on its `document` or `finance` note;
  `audit` then lists it when it comes close. Once paid: status "paid" in Key facts, `due`
  cleared.
- Amounts are written as on the paper, with their currency. Never an account, card,
  policy or ID number: at most the last four characters, if I ask for it.
- Prefer filter mode for statements, payslips and tax returns.

## Health

- Write what a professional said or what a report shows, dated, with a link to the
  `source` note. My own observations are written as mine ("I notice that…").
- A treatment that stops stays visible: `- Before (March 2026): …`.

## Creating a note, or not

- A person, organization or place **named in two notes** gets its own note. A name cited
  once stays plain text.
- Before creating: `find` on the name and its variants (nickname, maiden name, former
  name), to avoid duplicates. Variants go into `aliases`.
- `new` picks the confidentiality of the type (`sensitive` for `health` and `finance`,
  `private` otherwise); change it with `--confidentiality`.

## Shape of every note

1. `# Title` (identical to the `title` field).
2. **One opening sentence** that says the essential (not a bullet).
3. The sections of the type, **in schema order**, and only those.

A timeline fits in **a single table** Date | What, in order.

## At the end of every run

1. `finish` reformats the notes touched.
2. `save` regenerates, checks, updates `index/gaps.md` and saves.
3. Look at the gaps **related to this input** and fix them right away.
