# Implementation SOP
1. Confirm owning repo, target branch/revision, environment, allowed paths, current dirty state and approved requirement IDs. Inspect relevant files; preserve unrelated edits. Use a checkpoint and staging when appropriate.
2. Plan small slices mapped to acceptance tests. Write or identify tests before implementation; if baseline fails record it. Avoid new dependencies/infra without justified approval.
3. Implement approved scope only. Stop and route material changes to change management. Never expose secrets or run destructive/production actions without explicit authorization.
4. Run scoped tests and affected regressions; report commands and actual output. Record NOT_RUN if runtime unavailable. Review diff for unauthorized edits, lost behavior and error handling.
5. Persist state/evidence and one next action. Verify commit or write by readback. Do not claim deployment or merge without observing it.
Exit: scope implemented and evidence recorded; verification/release remains separate unless its gates actually pass.
