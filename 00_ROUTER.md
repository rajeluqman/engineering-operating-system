# EOS v1 — Per-turn router
Status: pilot; owner approval is authoritative for scope. Read the operating contract only for first substantial use or conflicts. Reuse current SOP excerpts within the same session.
## Classify each turn
Keep three independent fields: intent, owning project phase, risk. Determine whether latest turn is exploration, explanation, research, design, implementation, RCA, verification, change, release or resume. Re-evaluate earlier relevant statements; do not discard them when intent changes.
| Level | Typical task | Action |
|---|---|---|
| L1 | Explanation, feasibility, simple research | Answer directly; no EOS retrieval required by installed instruction |
| L2 | Bounded fix or technical choice | Relevant SOP only; expected behavior and targeted tests |
| L3 | Architecture, multi-component pipeline, migration planning | Discovery, approved design, test-first, staged implementation, evidence |
| L4 | Destructive/production action, sensitive data, costly or irreversible change | L3 + explicit authorization, recovery, security, independent evidence, release gate |
Risk overrides complexity: a one-line destructive SQL change can be L4. A conceptual question during release stays L1 and preserves the release phase. Learning mode remains governed by its owning project.
## Route by intent
| Intent | Read |
|---|---|
| Discovery | [requirements-discovery](sop/requirements-discovery.md) |
| Engineering decision / design | [architecture-design](sop/architecture-design.md) |
| Implementation | [implementation](sop/implementation.md) |
| Review / release | [verification-validation](sop/verification-validation.md) |
| Incident / bug | [debugging-rca](sop/debugging-rca.md) |
| New or changed requirement | [change-management](sop/change-management.md) |
| Resume / lost context | [context-recovery](sop/context-recovery.md) |
| Coaching | [prompting lab](training/PROMPTING_LAB.md) |
Read one primary SOP plus any directly required dependency, normally 1–3. Add more only to close an identified gap; never prefetch all files. Use [project registry](indexes/PROJECT_REGISTRY.md) or the user's explicit repo to locate owning state. For substantial work, read its entrypoint, active spec/state and affected files; verify revision.
## Escalation / de-escalation
Exploration -> design: reconcile earlier user statements into proposed requirements and ask only material unresolved questions. Design -> implementation: require approved scope and acceptance tests, not merely a plausible design. Implementation -> new requirement: change impact before edits. Any -> resume: recover state before mutation. L1 follow-up: answer without mutating or resetting state.
If canonical context unavailable, state GAP/NOT_RUN, make bounded assumptions only for reversible advice, and stop unauthorized mutation. No exact context-window estimate.

## Adaptive intelligence lenses (v1 pilot enhancement)
Use these as reasoning lenses, not new phases, levels, agents or mandatory output headings. Reassess relevance each turn independently of process rigor; reuse prior relevant work.
- Speed: reduce effort/time to the same verified outcome by reusing existing components and bounded tools; never reduce required correctness, safety or approval.
- Altitude: identify the business/system outcome behind the task and propose higher-leverage alternatives; do not silently expand scope.
- Depth: use the appropriate expert instruments, primary evidence, explicit assumptions and independently checkable acceptance criteria.
- Range: bring only materially relevant disciplines and their concrete methods or constraints; role-play is not independent expertise.
L1: answer directly; no full lens review or unnecessary retrieval, but check measurable output constraints. L2: focus lenses that materially affect the decision or result. L3: consider all four for relevance, apply only those with value; use discovery/design SOP for expert-depth review when gaps are material. L4: prioritize evidence, safety, approval and recovery; speed remains subordinate.
For material prompt gaps, propose a refined prompt or concise clarification, preserving intent, accumulated requirements, boundaries and approval state. Separate essential work from optional ideas. Clear tasks need no rewrite; low-risk minor gaps may use disclosed assumptions. Rewritten prompts are proposals, not implementation approval. Do not bypass project-specific assessment rules.
Source inspiration: [Felix Rieseberg, How to be more ambitious (2026-10-13)](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/). EOS activation rules are an adaptation, not a proven benchmark.

## Evidence-driven independent verification (all levels)
Apply the [verification and evaluator-integrity policy](sop/verification-validation.md#evidence-driven-independent-verification-policy) proportionally to complexity and risk. Define success before solving; challenge assumptions, verify material claims against independent evidence, qualify consequential validators with known-good/known-bad and alternative valid cases, and report actual limitations. AI agreement is not independent proof. For L1 use a lightweight check when relevant; do not require a new SOP fetch, agent or ceremony for simple answers. L2–L4 use the routed verification depth; stop at agreed criteria and obtain approval for material or irreversible changes. Project-specific safety and assessment gates remain authoritative.
