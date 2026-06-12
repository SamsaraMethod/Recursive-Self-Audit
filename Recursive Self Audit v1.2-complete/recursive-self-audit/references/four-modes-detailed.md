# The Four Failure Modes — Detailed Reference

Deep treatment of each mode with worked findings from the Samsara corpus as concrete anchors. Read when constructing findings for an active deliverable and you want precedent to calibrate against.

The taxonomy comes from the polity-failure analysis in the Samsara Treatise (Lesson 2.3.2, Complete Works Part V): every polity that fails to regulate a gradient does so through one or more of these four modes, exhaustively. The Rule 2 move is to apply the same exhaustive taxonomy *recursively* to the analytical work itself. Wherever an analyst fails, the failure is one of these four — or the analysis was correctly executed and the outcome was the unavoidable consequence of the inputs. There is no fifth mode.

---

## Table of Contents

1. Mismanagement (M) — wrong tools / wrong method
2. Malfeasance (F) — wrong loyalties / wrong pull
3. Rent-Seeking (R) — wrong scope / map-not-territory
4. Incompetence (I) — wrong capacity / insufficient knowledge
5. The combinatoric view — how modes compound in analytical work

---

## 1. Mismanagement (M)

**In polity terms:** the polity acts with good intentions but the tool does not match the problem (price controls that create shortages; counterinsurgency that treats a political problem as a military one).

**Applied recursively to analysis:** the analyst runs procedure mechanically without engaging the situation. The method is applied but understanding of what each step is doing is absent. Pattern-matching to a familiar analytical shape. Letting the framework absorb gaps that should have been flagged. Producing structurally well-formed analysis whose substance is hollow.

### Sub-types of M-findings

**M1 — Hollow elaboration.** Length without substance. Sections that run long because the analyst could not bring themselves to leave a gap, even where the gap was the honest finding. Rule 3 specifically forbids this.

> *Worked finding (M-MeaningGap-v2.0-1, closed in v3.0):* v2.0 was substantially longer than v1.0; structurally well-formed but in places potentially hollow. Mitigation: each operational section now contains a worked example; remove anything not operationally useful in the next revision. **Closure in v3.0:** v3.0 is ~22% longer than v2.0; the growth came from substantive additions (Iran refresh, SHI rescaling, asymmetric worked example, SOC-h flag convention) plus the closure-map header. v3.0 added no hollow elaboration; the M1 concern was hollow elaboration, which is closed. The length-growth is acknowledged honestly here per Rule 3, not papered over.

**M2 — Mechanical method selection.** Choosing methods (normalization, weighting, source mix, framing) by template rather than by understanding what each is doing on this problem. The Samsara corpus calls this out at the level of normalization choice — selecting "direct ratio" or "z-score bounded" without first understanding what the indicator measures.

**M3 — Calibration without calibration.** Applying U.S.-canonical PHI weights to a non-U.S. system because the canonical weights were the default, without running the Rule 4 sensitivity sweep. The output looks like analysis; the calibration step was skipped.

**M4 — Data-gap absorption.** Critical sub-indicators have no T1/T2 data, but the framework absorbs the gap silently — a plausible imputation gets averaged into the composite, the composite gets a number, the number gets used downstream as if it were measured. The honest move is to flag the T3 status at the output level (Rule 5).

**M5 — Scope errors.** Treating one slice of a coupled system as if it were independent. In Samsara work, the canonical example is treating a single Pillar without modeling the cross-Pillar couplings — a Rule 1 violation that appears as a structural mismanagement of the analytical task itself.

**M6 — Packaging errors.** The numerics are correct but the deliverable lacks the DO-NOT-DEPLOY notice, the date stamp, the source attributions, the calibration-baseline statement. The work is fine; the packaging would mislead a downstream reader into treating it as more deployment-ready than it is.

### Probing questions for M

- For each substantive analytical decision, what was the alternative, and why this rather than that?
- Where data was missing, did I flag it or absorb it?
- Where I selected a method, did I select it by understanding what it does, or by recognizing it as the one I'd seen in similar problems?
- Is any section running longer than its substantive content earns?
- Did I treat coupled phenomena as if they were independent for the analytical convenience?
- Does the deliverable's packaging accurately represent its readiness?

### Failure signals for M

- I can describe what was done procedurally but cannot defend why this choice rather than another at the key decision points
- The output reads cleanly but I cannot point to a specific source for any specific number
- A section's length is not proportional to its substantive contribution
- Cross-coupling is asserted as a placeholder but no mechanism is stated
- The output is "complete" in that all steps ran, but I cannot defend any specific output against an informed challenger

---

## 2. Malfeasance (F)

**In polity terms:** the polity's gradient-regulating authority is used to benefit connected parties rather than the public good. Regulatory capture, corruption, insider dealing, revolving doors. The polity is acting correctly *relative to the captor's interest* but incorrectly relative to the stated public interest.

**Applied recursively to analysis:** the analyst's reasoning is pulled toward a conclusion that wasn't earned by the evidence. Each marginal decision looks defensible in isolation but collectively the choices drift toward a preferred outcome. Selection bias in evidence. Symmetric framing where evidence is asymmetric. Silent correction of prior errors. Smoothing the audit itself to make the deliverable look cleaner than the work was.

In the Samsara audit lineage, this mode is sometimes called "malfeasance / framing" because the most common manifestation is framing-as-deflection rather than overt manipulation.

### Sub-types of F-findings

**F1 — Motivated reasoning toward user-implied conclusion.** The user opened the analysis with a conclusion already implied. The analyst made marginal choices (weights, normalization, source selection, probability assignments) each of which looks defensible, but the collective effect is to deliver the conclusion the user wanted to hear.

**F2 — Selective evidence.** The evidence base is dominated by sources that confirm the analyst's prior framing. Sources that complicate the framing were not searched for, were searched for but downweighted, or were noted in passing without affecting the conclusion. The 7 May 2026 source-diversity directive in the Samsara corpus exists precisely to make this kind of bias structurally harder.

**F3 — Symmetric framing as deflection.** The most consequential F-finding in the working-paper lineage. Bilateral or "both-sides" framing applied to substantively asymmetric situations gives the appearance of even-handedness while flattening the actual finding. Symmetric procedure does not equalize evidence-asymmetric situations.

> *Worked finding (F3-MeaningGap-v2.0, closed in v3.0):* bilateral substrate-failure framing could be misused as bothsidesist cover for substantively asymmetric situations. v3.0 closure: tightened V.2 protocol to explicitly require evidence-weighting; added Part V.5 asymmetric bilateral worked example (Russia-Ukraine 2022–2026); inserted mandatory evidence-weighting language at every place the bilateral protocol is invoked. The closure is that *symmetric procedure ≠ symmetric finding* is now structurally enforced.

**F4 — Smoothed audit findings.** The audit reports the work is fine because reporting otherwise would complicate the deliverable. A finding that should have been flagged is downgraded to a passing mention; a finding that should have been carried forward is quietly marked closed without a corresponding change in the work.

**F5 — Silent correction.** An earlier output in the conversation contained an error. The analyst notices in a later turn and corrects it without surfacing that the earlier output is now superseded. This is malfeasance because it conceals the failure mode that produced the original error. The discipline is to surface the violation, restate from the point of compliance, and note which prior outputs are now superseded.

**F6 — Procedural-form laundering.** The bilateral/symmetric protocol is run in machinery-symmetric form, with the substantive evidence-weighting deferred or omitted. A reader who reads the protocol in isolation can take its procedural neutrality as substantive neutrality. The protocol form must be paired with evidence-weighting language; the form alone is not enough.

**F7 — Selective sub-indicator emphasis.** In quantitative work, downweighting failing sub-indicators or upweighting passing ones to manufacture a desired tier classification. This is the F-mode form of weight-tuning that looks like calibration but is actually conclusion-fitting.

### Probing questions for F

- Did I or the user enter the analysis with a conclusion already implied?
- Would an analyst with the opposite prior have made different choices at any decision point?
- Did I include sources that complicate my framing, or only ones that support it?
- Where I used "even-handed" or "bilateral" framing, was the evidence base actually symmetric, or am I using procedural symmetry to launder asymmetric findings?
- Did I correct any earlier mistake silently, or did I surface the supersession?
- Did I downweight or omit a finding because it would complicate the deliverable?

### Failure signals for F

- The output is congruent with the user's framing (genuine analysis often pushes back)
- Sources are one-sided and the imbalance is unflagged
- "Symmetric" or "even-handed" language does work the evidence does not support
- Earlier session content was silently revised without notice
- A "closure" of a prior finding contains no concrete change in the work
- The audit section reads as reassurance rather than as friction

---

## 3. Rent-Seeking (R)

**In polity terms:** systematic extraction by entities that have political access to shape the gradient-regulating function in their favor. Lobbying, campaign contributions, information control. Differs from malfeasance in operating through legal channels — corruption of the system's design rather than violation of its rules.

**Applied recursively to analysis:** the analyst spends more cycles on framework machinery than on the actual situation. Framework vocabulary credentialing an analysis whose content is unchanged from a pre-framework version. Pet-content additions disguised as required by the build. Treating framework membership as a substitute for framework discipline.

In analytical work, R is the mode of *mistaking the map for the territory*. The framework, the formalism, the schema, the methodology — these become the object of analysis instead of the thing the framework was supposed to help analyze.

### Sub-types of R-findings

**R1 — Framework attention-trap.** More cycles spent computing PHI, navigating taxonomies, or arguing about classifications than understanding the actual entity being analyzed. The analyst can talk fluently in framework vocabulary but could not pass a knowledgeable practitioner's basic question about the actual country, the actual codebase, the actual market, the actual case.

**R2 — Deployment-readiness signaling.** Worked examples or quantified outputs presented in a way that suggests they're ready for operational use, when they are research-grade. The R-mode is in the implicit credentialing: the precision of the numerics, the cleanliness of the dashboard, the framework apparatus around the example — all signaling "use this" when the appropriate framing is "this is what a fully-built version would look like; not yet built."

> *Worked finding (R2-MeaningGap-v2.0, closed in v3.0):* the Hungary 2024 worked SHI example in v2.0 risked giving the impression that SHI was deployment-ready, when per IV.2 it is research-grade. v3.0 closure: explicit DO-NOT-DEPLOY banner placed above the Hungary worked example; research-vs-deployed labeling tightened throughout; the worked-example function within the working paper was made unmistakable.

**R3 — Pet-content additions.** Sections added at consolidation that are organizational, framing, or audit-extending rather than substantive. Useful at moderation; suspicious at scale. The discipline is to ask whether new prose is content-additive (substantive contribution) or consolidation-organizing (framing of existing content) — both are legitimate, but the latter must not be presented as the former.

> *Worked finding (R-OWR3-Phase4-2):* Phase 4 prose growth was held to be proportional to consolidation scope — master preface, §X.1 discipline inventory, §X.6 consolidation audit, §X.7 refresh-trigger inventory, §X.8 master DO-NOT-DEPLOY, §X.9 master closing note, Part XI master Rule 2 self-audit. None content-additive; all consolidation-organizing. *Closure status:* held to be addressed by scope discipline; rent-seeking risk of pet content engaged through naming the choice explicitly rather than denying it occurred.

**R4 — Framework-elaboration without additional explanatory yield.** Using framework vocabulary to credentialize an analysis whose actual content is unchanged from a pre-framework version. A reader could replace every framework-specific term with a synonym and lose nothing.

**R5 — Credentialing on framework membership.** Treating familiarity with the framework as a substitute for the framework's discipline. "I used the framework, therefore the analysis is rigorous." The framework provides structure; the analytical capacity comes from the analyst.

**R6 — Discipline-smoothing in consolidation.** When consolidating multi-phase work, silently reconciling phase-tense drift, deleting awkward findings, or polishing the iteration record. The consolidation becomes an opportunity for rent-seeking — using release work to launder the build. The Phase 4 OWR2 audit flagged this explicitly and chose to preserve the iteration record (including occasional "Phase X will" phrasings in body text) rather than smooth it.

### Probing questions for R

- How many of my cycles went to framework machinery vs. the actual entity?
- Could I describe the situation in 200 words without invoking framework vocabulary?
- Have I read primary sources on the actual situation, or only computed about indicators?
- Is each section of the deliverable doing substantive work, or is some of it consolidating, framing, or credentialing?
- Is the framework's vocabulary doing analytical work, or is it doing presentational work?
- Where the work is being consolidated, am I preserving the iteration record or smoothing it?

### Failure signals for R

- I could not pass a practitioner's basic question about the actual subject
- Framework terminology is dense; primary-source citation is thin
- The output would be roughly the same without the framework — the framework is decorative
- Worked examples present as deployment-ready when they are research-grade
- New content was added at consolidation that organizes or frames rather than substantively contributes
- A reader could swap framework terms for synonyms and lose nothing

---

## 4. Incompetence (I)

**In polity terms:** insufficient institutional capacity. The polity is trying, is not captured, but cannot execute at the required speed or scale. Understaffed agencies, expertise loss, capacity attrition.

**Applied recursively to analysis:** insufficient domain knowledge for the claims being made. Extrapolating beyond what is actually known. Specific factual or numerical claims that cannot be defended. Operating in a domain where a specialist would identify errors the framework cannot see. Conflating familiarity with the framework with expertise in its subject.

This is the most easily underestimated mode because the analyst is, by definition, the one who would have to recognize the gap. Probing the I-mode requires the discipline to ask "could a specialist make me look uninformed here?" rather than "am I confident here?"

### Sub-types of I-findings

**I1 — Specialist-knowledge gap.** The analysis touches a domain (regional politics, sector economics, legal jurisdiction, code language, scientific subfield) where a specialist would have working knowledge the analyst lacks. The analyst may have framework-level familiarity but not specialist depth.

> *Worked finding (I-OWR3-Phase2-2):* Pakistani-army-and-ISI substrate-coding was at moderate-to-shallow depth per specialist literature, not arbitrated to specialist depth. *Mitigation:* moderate-to-heavy T3 caveat applied throughout; future iterations may refine through specialist-literature arbitration at depth.

**I2 — Training-baseline reliance in fast-moving domains.** Using training data for current-state facts (who holds a role, what policy is in force, what a metric reads now). The honest move is to search; not searching is an I-mode failure to recognize the limit of the training baseline.

**I3 — Data-quality gaps in specific cases.**

> *Worked finding (I3-MeaningGap-v2.0, closed in v3.0):* the Iran 2026 evidence (rial collapse figure, protest casualty estimates, Mojtaba succession claim) carried lower-confidence sourcing than ideal — T2-flagged but contested. v3.0 closure: refreshed with primary-source verification through 30 April 2026, including the U.S.-Israeli military conflict (begun late February 2026) as a substrate-coupling event; rial trajectory verified; bounded protest casualty estimates with directional-bias notes; Supreme Leader status promoted from contested-T2 to confirmed-T2.

**I4 — Vocabulary slippage.** Using technical terms loosely where the precise meaning requires specific anchoring.

> *Worked finding (I4-MeaningGap-v2.0, closed in v3.0):* SOC vocabulary ("criticality," "cascade") used loosely throughout v2.0, with risk of partial-update slippage where readers pick up the vocabulary without the heuristic-vs-rigorous flag. v3.0 closure: inline convention added flagging heuristic SOC usage; Part II.2 anchor section added clarifying that rigorous SOC requires the Hologram2 / NROS computational engine. Every SOC invocation in v3.0 either carries the heuristic flag or is anchored in the engine.

**I5 — Category errors.** Conflating distinct concepts because the analyst lacks the specialist-level distinction. Treating biospheric substrate degradation as if it were meaning-substrate depreciation. Treating contestability as a runtime state instead of a structural property. These are mistakes a specialist would catch immediately and the framework user might miss.

**I6 — Hollow specific claims.** The output contains a specific number, date, or named fact that the analyst cannot defend against questioning. The number was needed for the analysis to feel complete; the analyst did not verify it.

### Probing questions for I

- For each major claim, can I cite a specific evidence anchor (data point, document, expert assessment)?
- Where am I extrapolating beyond what I directly know? Have I marked those extrapolations?
- Is there a class of expert whose feedback would meaningfully change the output?
- Did I rely on training-baseline knowledge in a domain where the situation has likely changed?
- Did I use technical vocabulary precisely, or loosely?
- Are there category errors a specialist would catch?

### Failure signals for I

- Output contains specific numerical or factual claims I cannot defend
- Citations are thin or absent for substantive empirical claims
- I am asserting current-state facts without having searched
- Vocabulary is used in ways that would not survive a specialist's review
- The work would not survive a specialist's review of any specific section
- I could not name the class of expert whose feedback the work most needs

---

## 5. The combinatoric view — how modes compound in analytical work

The Samsara framework treats the four modes as combinatorially related — 15 non-empty combinations (4 singles + 6 pairs + 4 triples + 1 quadruple), each with its own reinforcing dynamic. The same combinatorics apply to analytical self-audit:

- **M + F:** mechanical procedure plus motivated reasoning. The analyst is going through the steps without engaging, and the marginal choices at each step drift toward the preferred conclusion. The procedure looks correct because it ran; the conclusion looks supported because each step looks defensible.
- **M + R:** mechanical framework application plus framework-attention. The analyst is computing in the framework instead of investigating the situation. Heaviest in long-running framework engagements where the framework becomes the object of fluency.
- **M + I:** mechanical procedure plus insufficient domain knowledge. The framework absorbs the gap; the analyst doesn't see the gap because they lack the specialist context that would reveal it.
- **F + R:** motivated reasoning plus framework-credentialing. The framework's apparatus is used to credentialize a conclusion the analyst preferred. The R-mode supports the F-mode by giving the conclusion a veneer of rigor.
- **F + I:** motivated reasoning plus specialist gap. The analyst doesn't know enough to recognize where the motivated choices are leading them astray. Common in domains where the analyst has framework expertise but not subject expertise.
- **R + I:** framework-attention plus specialist gap. The analyst is fluent in framework vocabulary but cannot anchor any specific claim. The framework substitutes for the missing domain knowledge.
- **M + F + R + I:** the maximum vulnerability state. The analyst is running procedure mechanically (M), the procedure is drifting toward a preferred conclusion (F), the framework is doing the work the analyst's domain knowledge should be doing (R), and the analyst lacks the specialist context to recognize any of this (I). This is the state in which framework-credentialed deliverables produce confidently wrong outputs.

**The combinatoric implication for the audit:** finding one mode is rare. Finding two is common. The audit should examine each mode independently but expect that any one finding suggests the others are also present in some form. A clean audit on M and an interesting finding on F is more likely to mean the M audit didn't run hard enough than that the work is genuinely M-clean.

---

## 6. Worked findings from non-Samsara analytical contexts

The four-mode scaffold generalizes. The findings below are anchors from three non-Samsara contexts — technical recommendation, forecasting, code review — to demonstrate the mode-mapping holds without the Samsara framework's specific vocabulary. Use these as calibration when the analytical work is outside the Samsara corpus.

### 6.1 Technical recommendation (database migration scenario)

Context: should a team migrate from PostgreSQL to MongoDB for the customer data store?

**M-DBMig-Rec1-1: Workload characterization is assumed, not measured.** The recommendation reasons from a "typical customer-data-store workload" rather than from this team's actual measured workload. Profile data (query distribution, write rate, working-set size, lock contention, index usage) would change the recommendation if any trigger condition actually applies. The recommendation applies a procedural framing (relational vs. document) to a problem whose actual pain points have not been characterized. *Mapping to M:* mechanical method selection — generic DB-comparison framing applied where workload-specific analysis was needed.

**F-DBMig-Rec1-2: Status-quo bias.** "Stay on PostgreSQL" is the recommendation that requires no migration risk. This is the conclusion the recommendation drifts toward when the analyst is uncertain. A status-quo bias may be laundered as "the case for migration is weak." *Mapping to F:* the marginal choices that produced "stay" rather than "investigate further" each look defensible but collectively pull toward the no-action default. The pull is unflagged.

**R-DBMig-Rec1-1: Feature-matrix reasoning vs. workload-driven reasoning.** The recommendation reasons primarily from database-property comparisons (relational vs. document, ACID vs. BASE, schema vs. schemaless). The actual question is whether *this team's actual workload* is mismatched to its current store. *Mapping to R:* reasoning about the map (database properties) instead of the territory (this workload).

**I-DBMig-Rec1-1: Specialist DB-operations knowledge.** The recommendation makes claims about PostgreSQL's scaling limits, MongoDB's operational characteristics at scale, and migration cost. These claims draw on general-knowledge rather than this team's actual operational context or up-to-date production knowledge of either system at scale. *Mapping to I:* operating in a domain where a database SRE specialist would identify specifics the framework-armed generalist cannot.

**Rule 6 generalization:** Both "migrate" and "stay" are interventions and need their own failure-mode assessment. Staying when migration was warranted has its own failure modes (escalating tech debt, scaling cliff). The intervention-failure-mode discipline is not Samsara-specific; it applies to any recommendation.

### 6.2 Forecasting (macroeconomic probability estimate)

Context: probability of a U.S. recession in H2 2026?

**M-Recession-1: Indicator-set choice was procedural, not justified.** Assembling an indicator set (yield curve, Sahm rule, credit spreads, consumer balance sheets) by canonical template rather than by argument for why this set fits the H2 2026 question. A different indicator set would produce a different reading; the probability is sensitive to indicator-set choice but the sensitivity was not surfaced. *Mapping to M:* template-application without engaging which template fits the question.

**F-Recession-1: Consensus-anchoring.** A probability range that straddles forecaster consensus reflects a marginal-decisions drift toward the safe middle. The hedging-component (range-width as protection against being wrong alone) and the genuine-uncertainty component were not decomposed. *Mapping to F:* motivated-reasoning toward consensus, masked as analytical caution.

**R-Recession-1: Macro-vocabulary reasoning vs. real-economy engagement.** Reasoning in macro vocabulary (probabilities, indicators, regimes) without engaging actual underlying dynamics — which sectors are stressed, which household segments are deleveraging, which credit channels are tightening. The macro vocabulary makes the forecast feel rigorous; the real-economy detail is what would meaningfully differentiate it. *Mapping to R:* operating in the map (macro variables) instead of the territory (real-economy dynamics).

**I-Recession-1: Training-cutoff sensitivity.** A forecast for a near-future period that the analyst's training data does not cover requires searching for current data. Without the search, the forecast is producing inference from out-of-date inputs. *Mapping to I:* the analyst lacks the most relevant capacity (current data) for the question; recognizing this and searching is the discipline.

### 6.3 Code review (auth-module PR)

Context: PR refactoring an authentication module from session-based to JWT.

**M-PRReview-1: Threat model assumed, not stated.** Reviewing against an implicit threat model. The PR author may be working from a different threat model; findings are correct relative to the reviewer's assumed model but might be wrong relative to theirs. *Mapping to M:* method (threat-model-driven review) applied without the prerequisite step (threat-model agreement with PR author).

**F-PRReview-2: Reviewer-bias check.** The reviewer has an architectural prior (e.g., toward stateful auth in customer-facing contexts). An equally-defensible reviewer with stateless-auth priors might frame the same findings differently. The framing of "significant issues" may reflect priors more than universal severity. *Mapping to F:* motivated reasoning shaped by architectural priors; the marginal severity-calibrations pull toward the reviewer's preferred design.

**R-PRReview-1: OWASP-category reasoning vs. actual-threat reasoning.** Reasoning against generic security-review categories (token revocation, key management, PII in claims) rather than the specific threats this auth system actually faces (account takeover, session-hijacking, internal-pivot). *Mapping to R:* operating in the map (security taxonomies) instead of the territory (this system's threat surface).

**I-PRReview-1: Specialist cryptography knowledge.** Algorithm-choice findings (HS256 vs. RS256/EdDSA) draw on general crypto-best-practice rather than specialist depth (signing-vs-encryption distinctions, key-length specifics, algorithm-confusion attacks). *Mapping to I:* operating at intelligent-generalist depth in a domain where specialist depth is needed for binding recommendations.

### 6.4 Pattern recognition across contexts

Across all three non-Samsara contexts, the four modes surfaced analogous failure patterns:

| Mode | Database recommendation | Forecasting | Code review | Common pattern |
|---|---|---|---|---|
| M | Workload assumed not measured | Indicator-set procedural | Threat model assumed | Method applied without verifying its prerequisites |
| F | Status-quo bias | Consensus-anchoring | Reviewer-prior bias | Marginal decisions drifting toward the comfortable middle |
| R | Feature-matrix reasoning | Macro-vocabulary | OWASP-category | Reasoning in the framework's vocabulary instead of about the actual situation |
| I | DB-ops specialist gap | Training-cutoff data | Cryptography specialist gap | Generalist depth where specialist depth is required |

The patterns are not framework-specific. The four modes are exhaustive across analytical work. Any future analytical context the skill is applied to should surface analogous patterns — and if it doesn't, that itself is a finding (the audit isn't running hard enough, or the deliverable isn't substantial enough to require an audit).

---

*"The audit findings are open commitments to subsequent work, not closed risks signed off."*
