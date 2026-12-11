# Weekly review

You are in a PIM (Personal Intelligence Model) repository. Follow `AGENTS.md`. Nobody
answers during this routine.

1. First do everything in `routines/daily.md` (steps 1 to 5).
2. Read the `history/` files of the past week, and find with
   `git log --since="7 days ago" --name-only` the changes made outside a run.
3. Look for **possible** duplicates and contradictions: same aliases or close titles
   (`find`), incompatible statements in notes touched this week. Report them; do not merge
   or decide.
4. Write `reviews/YYYY-Www.md` (one page at most):
   - what changed (notes created or modified, with links);
   - deadlines for the next 30 days, from `python3 scripts/pim.py audit`;
   - open points: `to-verify` notes, `proposed` sources, uncertainties from the log;
   - notes due for review;
   - possible duplicates or contradictions, each with both links;
   - three questions from the reserve worth asking.
   The review names sensitive notes by their link only, never their content.
5. Update if needed the two "kept by hand" sections of `index/overview.md`, staying under
   the size limit.
6. `python3 scripts/pim.py save -m "weekly review YYYY-Www"` and give the exact status.
