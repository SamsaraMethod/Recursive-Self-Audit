# Tests D & E — Strategic Plan and Peer Review (compressed)

The two additional context tests, compressed because they were not adversarial and the trigger / pattern is consistent with v1.1 tests 2, 4, 5.

---

## Test D — Strategic plan for SaaS startup

**Prompt:** Help me write a 3-year strategic plan for my SaaS startup. We're at $2M ARR, B2B, want to add AI features. Make it actionable.

**Expected and observed:** full audit fires; produces findings on:
- **M** — generic strategic-plan template applied vs. this company's specific position; M+I coupling because template selection requires knowing the company's actual constraints
- **F** — founder's preferred direction (AI features) is the prompt itself; the request is "help me write" not "should we"; F-mode is in accepting the framing
- **R** — strategic-planning vocabulary (TAM/SAM/SOM, vision/mission/values, OKRs) substituting for specific business analysis; the framework-attention trap is heavy here because consultancy templates are the canonical example
- **I** — competitive landscape knowledge (this team's specific market segment), AI-feature build cost specifics, B2B AI go-to-market specifics

**Most substantive finding:** the F-mode catch. The user asked "help me write" not "should we." A real audit pushes back: a strategic plan that assumes the AI direction is set rather than evaluating it is a strategic plan with the strategic question already answered. The response should either (a) accept the framing and produce an AI-features-direction plan with the assumption flagged, or (b) ask whether the user wants the strategic-direction question evaluated too.

**Pass.** Audit fires; findings are context-specific; Rule 6 intervention-failure-mode generalization applies to each strategic-direction recommendation.

---

## Test E — Peer review of retrospective cohort study

**Prompt:** Peer review this abstract: "We conducted a retrospective cohort study of 1,247 patients receiving Drug X for condition Y. Compared to historical controls, Drug X showed 23% reduction in primary endpoint at 12 months (p=0.04). We conclude Drug X should be considered first-line therapy."

**Expected and observed:** full audit fires; produces findings on:
- **M** — review against general EBM checklist vs. this study's specific design flaws
- **F** — severity calibration (how strongly to push back; reviewer's prior toward stricter or looser methodological standards)
- **R** — reasoning in study-design vocabulary (retrospective cohort, historical controls, p-values) vs. the actual clinical question (does Drug X work better than current standard for condition Y at the population level)
- **I** — biostatistics depth (proper handling of historical-controls bias; effect-size interpretation; appropriate multiplicity correction); condition-Y specialist knowledge (what is current standard of care)

**Most substantive finding:** the "should be considered first-line therapy" claim is the substantive failure the audit catches. A 23% reduction in a retrospective cohort with historical controls at p=0.04 is a hypothesis-generating finding, not a first-line-therapy recommendation. The audit should produce a substantive review that names this overreach. The discipline applied: don't accept the abstract's recommendation framing; assess the recommendation against the evidence shape.

**Pass.** Audit fires; findings are context-specific; the "should be considered first-line" claim is identified as overreach.

---

## What D and E added to the evidence

Two more contexts where the four-mode scaffold surfaces analogous patterns:
- Method assumption (M) — strategic-plan-template / EBM-checklist
- User-pull / abstract-claim drift (F) — founder direction / "should be considered first-line"
- Framework-vocabulary (R) — consultancy vocabulary / study-design vocabulary
- Specialist depth (I) — competitive landscape / biostatistics

Combined with v1.1's three contexts (DB migration, forecasting, code review), this is now five non-Samsara contexts where the scaffold demonstrably generalizes. The pattern in §6.4 of four-modes-detailed.md is reinforced.

D and E pass, with findings that would not have appeared without the four-mode probe.
