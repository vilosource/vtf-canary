# vtf-canary

Synthetic-monitoring target for the vtf agent loop. **Do not file real PRs here.**

This repo is the work target for canary tasks created in the `vtf-e2e`
project on vtf-dev. Each canary task asks an agent to update one of the
heartbeat files with today's UTC date; the judge approves if the date
matches.

The point is to validate the full agent loop end-to-end:

  vtf-api  -->  vafi-executor (claim, do work, submit)  -->  vafi-judge (review)  -->  vtf-api state=done

The harness only ever observes `task.status` — verification is the
judge's job.

## Files

- `HEARTBEAT-claude.md` — target for `executor`-tagged canary tasks
  (claude harness, runs on fuji)
- `HEARTBEAT-pi.md`     — target for `executor,pi`-tagged canary tasks
  (pi harness, runs on nuc1/nuc2)

Two separate files so the two canary tasks can run concurrently without
racing each other.
