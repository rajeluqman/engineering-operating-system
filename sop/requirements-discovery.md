# Discovery SOP
Trigger: substantial new goal or escalation from exploratory turns.
1. Capture business outcome, consumers, inputs/outputs, existing system and constraints (cost, volume, frequency, latency, cloud, security, data retention and owners where relevant).
2. Separate explicit requirements, inferred proposals, assumptions, unknowns, non-goals. Carry forward earlier turns; ask only blocking questions. Do not treat an inferred requirement as approved.
3. Identify functional and non-functional requirements, examples/counterexamples, grain/keys and invariants for data tasks; enumerate realistic failure modes via premortem.
4. Set stable requirement IDs with measurable acceptance criteria, test method, priority and owner. Distinguish must-have vs optional; no arbitrary metrics without user/business basis.
5. Present concise baseline and decision questions. Get approval for material scope before implementation. Do not code in discovery.
Output: use [requirements template](../templates/REQUIREMENTS.md). Exit: blocking ambiguity resolved or clearly marked; approved scope and testable definition of done available before execution.

## Outcome and expert-depth discovery (when material)
First establish the real consumer outcome and distinguish it from the requested artifact. For uncertain or consequential work, use the six review questions:
1. What important work would a domain expert do that is missing?
2. What primary sources, authorized raw inputs and actual system evidence are needed? Record availability, revision/provenance, relevance and gaps; prefer direct evidence for the claim, not indiscriminate data collection.
3. Which specific methods and tools fit this problem, environment and risk, and why?
4. What independent, measurable evidence could demonstrate or falsify correctness? Identify expected result, test oracle and who or what supplies it.
5. Which assumptions, contradictions and missing requirements need challenge? Separate observed facts, inference and unverified claims.
6. What is the simplest adequate approach without unnecessary scope expansion?
Consider relevant business, security, reliability, analytics, governance or cost perspectives only when they change requirements. Record essential gaps vs optional enhancements and proposed vs approved items. If prompt refinement is valuable, propose a concise rewrite that preserves all relevant constraints and current phase; do not execute a new scope. Do not demand a completed review for simple questions.
