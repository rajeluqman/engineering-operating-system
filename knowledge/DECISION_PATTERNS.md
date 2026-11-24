# Reusable engineering patterns
General guidance (not project-specific evidence or external source certification).
| ID | Principle / use | Counterexample or boundary | Validation |
|---|---|---|---|
| PAT-01 | Outcome before tooling; smallest viable design | High-risk workload may require additional controls | Compare baseline with alternative on real constraints |
| PAT-02 | Separate supervised beta from production | Beta is not permission to ignore privacy or correctness | Explicit release classes and gates |
| PAT-03 | Extraction or citation match is not semantic correctness | Exact quoted text may still not entail the claim | Verify ground truth and claim support separately |
| PAT-04 | Successful execution is not correctness | Job success can silently duplicate or lose data | Reconcile business invariants and negative tests |
| PAT-05 | Rerun safety is not full recovery | No duplicates does not prove no omissions or correct updates | Replay, completeness, ordering and partial-failure tests |
| PAT-06 | Durable state beats relying on chat memory | Stale state can still cause drift | Revision reconciliation and fresh-session test |
| PAT-07 | AI reviewer is not independent proof | A second persona may share the same assumptions | Independent test oracle, runtime evidence, human review as risk warrants |
| PAT-08 | Role prompts need testable criteria | 'Act as senior' does not establish correctness | Explicit requirements, examples, counterexamples and evidence |
| PAT-09 | New requirements need classification | Some gaps are genuine discoveries, not defects | Trace against approved baseline and impact review |
| PAT-10 | Failures require first broken invariant | Fixing symptom may mask underlying cause | Reproduction, mechanism evidence, repair and regression |
Promote new patterns only after observed reusable value; record sanitized provenance, limitations and evidence maturity. Do not invent prior project results.
