# Heavy engineering prompting lab
Goal: owner learns to direct, challenge and independently verify engineering decisions, rather than memorize a master prompt. One lesson at a time; use an isolated hypothetical/sandbox project, never edit a real repo during drills without explicit approval. Assess actual answers; no solutions before attempt unless teaching requested. Explain WHAT/WHY/WHEN; after each attempt give one targeted correction and a changed scenario.
| Lesson | Prompt skill | Observable outcome |
|---|---|---|
| 1 | Exploration -> discovery | Distinguish question, proposal and approval; capture constraints and non-goals |
| 2 | Requirements and examples | Write testable requirement and negative example; identify unknowns |
| 3 | Engineering decision | Compare simple option, trade-offs, evidence and falsification |
| 4 | Test-first / implementation | Authorize bounded work, tests and protected scope |
| 5 | Verification | Read actual evidence, reject unsupported PASS, identify missing test |
| 6 | Change control | Classify missed vs new requirement and impact |
| 7 | RCA | Identify first divergence, distinguish hypothesis from proof, recover/validate |
| 8 | Context recovery and release | Reconstruct state from checkpoint, reject stale approval, define stopping gate |
Suggested scenario: daily transaction ingestion with duplicate deliveries, late records, retry after partial failure and a bounded budget. Start with an exploratory prompt, then escalate. Lesson 1 task: ask AI for discovery without choosing stack or approving implementation. Include what you know, ask it to identify consequential unknowns and establish scope. Learner writes prompt first. Rubric: objective clear; assumptions distinguished; relevant constraints; no premature implementation; next decision explicit. Score each as observed/not observed; do not equate fluency with technical mastery.
Later drills use materially different scenarios. Keep coaching evidence private and separate from DE Learning Hub assessments.
