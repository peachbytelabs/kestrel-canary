# KESTREL.md

Notes for agents working in this repo.

- Map: README.md describes the repo. canary/last-run.txt is the one file the synthetic canary updates (one line per run).
- The workflow is .github/workflows/canary-check.yml. Don't edit .github/.
- There is no build or test step for the text file; check it by reading it back.
- Keep changes to the ticket's file only.
