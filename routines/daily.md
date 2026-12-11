# Daily routine (at most once a day)

You are in a PIM (Personal Intelligence Model) repository. Follow `AGENTS.md`. No question
is asked during this routine: nobody is there to answer.

1. `python3 scripts/pim.py status --fetch`. If the local repository is behind, update it
   (`git pull --rebase`) first.
2. Resume interrupted runs, then process each `pending` input according to "Ingesting an
   input". What would require approval is not written: record it with `--uncertain`;
   decide nothing on my behalf, pay nothing, send nothing.
3. `python3 scripts/pim.py check`. Fix what is mechanical (stale index, link broken after a
   rename). Do not "fix" the substance of a note.
4. `python3 scripts/pim.py audit`: note the deadlines passed or coming soon.
5. If the reserve has fewer ready questions than `question_reserve`, replenish it with
   `question add` ("Questions" section).
6. `python3 scripts/pim.py save -m "routine: …"`. End with four lines: inputs processed,
   deadlines coming, points awaiting my decision, exact status returned by `save`.
