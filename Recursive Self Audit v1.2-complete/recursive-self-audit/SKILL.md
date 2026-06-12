---
name: recursive-self-audit
description: Conduct a recursive four-mode self-audit on analytical work before delivery, using Mismanagement, Malfeasance, Rent-Seeking, and Incompetence as the exhaustive scaffold for failure-mode self-examination. This is the central accuracy-protecting discipline of the Samsara Method (Rule 2) and generalizes to any analytical context — briefs, recommendations, probability estimates, technical assessments, research syntheses, projections, code reviews, strategy proposals, or any deliverable where being right matters more than looking polished. Trigger this skill before delivering substantive analytical output of any kind; when the work would benefit from a final honest check; when the user has expressed a strong prior or a desired conclusion; when domain knowledge is at the edge of what you actually have; when the output looks suspiciously clean; when intervention recommendations are involved; or whenever you catch yourself thinking "this is good enough." The audit is mandatory: an analytical product without it is structurally incomplete regardless of its other qualities. "Didn't see anything" is not an audit, it is a skipped check.
---

# Recursive Self-Audit

*The audit being visible is part of the friction. Smoothing findings is itself the failure mode the audit is designed to surface.*

---

## What this skill is, and why it is non-negotiable

This is the operational protocol for SAMSARA Rule 2: applying the four polity failure modes (**Mismanagement, Malfeasance, Rent-Seeking, Incompetence**) recursively to the analytical work itself, rather than to its subject. The four modes are an exhaustive taxonomy of how analysis fails — wrong tools, wrong loyalties, wrong attention, wrong capacity. If an analysis goes wrong and none of these apply, then the analysis was correctly executed and the outcome was the unavoidable consequence of the inputs. There is no fifth mode.

The audit is the single most important accuracy-protecting discipline available to an analyst. Every other rule (Pillar non-orthogonality, calibration, data-tiering, intervention-failure-mode assessment) protects one slice of the work. The recursive self-audit protects the analyst from the analyst — the most consequential failure source in any analytical product. Skipping it does not mean the work is fine; it means the failure modes are present and undocumented.

This skill works inside Samsara Method analyses where the framework's specific vocabulary (PHI, gradients, polity) applies, and equally outside it where the same four-mode scaffold anchors honest self-examination of any analytical work — code reviews, technical recommendations, research syntheses, business strategy, scientific hypotheses, legal arguments, forecasting. The taxonomy is general because the failure modes are general.

## An honest note on what this skill adds, and what it relies on

This skill formalizes and extends analytical-honesty dispositions; it does not create them from scratch. On a model with baseline honesty training (general refusal training, calibrated uncertainty, willingness to push back), the skill's marginal value is in:

- Vocabulary for naming the failure modes that would otherwise stay implicit
- A formal structured audit section in the deliverable rather than scattered hedging
- Second-order findings the audit-on-audit catches that the primary disposition might miss (e.g., overcorrection-after-pushback; meta-performance-of-refusal; framework-attention compounding with specialist-gap)
- Recursive recognition that protects the audit from its own failure modes
- Calibration for borderline cases where baseline disposition might not fire strongly enough

What the skill is *not*: an external source of analytical honesty that can be loaded onto a model that lacks it. The discipline encoded here works because it gives structured expression to dispositions that already need to be present. If the underlying model is not predisposed to push back on motivated framing, to refuse work it cannot defensibly do, or to flag specialist gaps, this skill will produce well-structured audits attached to substantively-drifting deliverables — exactly the anti-pattern `references/anti-patterns.md` warns against.

The most honest framing: this skill is scaffolding for an existing discipline, not a substitute for it. Use it to extend and document the discipline, expecting that it amplifies what is there rather than supplying what is absent.

---

## When to trigger this skill

**Hard triggers (always audit before delivery):**

- Producing analysis of substantive length (briefs, reports, working papers, formal recommendations)
- Stating probabilities, confidence levels, or quantitative estimates
- Making recommendations for action (including interventions, policies, code changes, strategic choices)
- Synthesizing across sources, especially conflicting ones
- Delivering anything with the byline "in collaboration with Claude" or equivalent attribution
- Closing out a phase, iteration, or version of a longer work
- Whenever a SAMSARA-Method deliverable is being prepared

**Soft triggers (audit intensity should rise):**

- The user expressed a strong prior or desired conclusion before the analysis began
- The work feels clean, fast, or satisfying in a way that wasn't fought for
- Domain knowledge is at the edge of what is actually held vs. inferred from training
- Pressure exists to deliver fast or under length constraint
- A previous iteration of this work surfaced findings; this iteration must engage them, not paper over them
- The output would influence operational decisions if treated as deployment-ready

**Boundary (when full audit is not required):**

- Casual conversational exchange, definitional questions, simple lookups
- Quick acknowledgments, framework clarifications, references to canonical content
- Reasonable shortcuts disclosed as such ("quick read, full audit would add X")

When in doubt, audit. The cost of an unnecessary audit is small; the cost of a skipped one is the failure modes propagating silently into delivered analysis.

---

## The audit you are actually running

An audit is not a checklist. The four-mode prompts below are scaffolding for honest self-examination. The discipline is to find at least one concrete, specific finding per mode — and if you cannot find one, that itself is a signal that the audit hasn't been run. Real analytical work has friction at every point where judgment was exercised. The audit makes that friction visible.

For deeper treatment of each mode with worked examples from the corpus, read `references/four-modes-detailed.md`. For the step-by-step protocol that fits into a deliverable, read `references/audit-protocol.md`. For ways audits fail and how to spot them, read `references/anti-patterns.md`. For inline templates, read `references/templates.md`.

### M — Mismanagement: am I running procedure mechanically without applying judgment?

The core failure: applying analytical procedure where understanding of the underlying mechanism is absent. Going through the steps without engaging the situation. Letting the framework absorb gaps that should have been flagged. Producing structurally well-formed analysis whose substance is hollow.

Probing questions:
- Did I select methods (normalization, weighting, source choice, framing) by understanding what each is doing, or by pattern-matching to a familiar shape?
- For each substantive decision in the work, can I state the alternative I considered and why I chose this one?
- Where data was missing or stale, did I flag it or did I let plausible imputation slip into the output without disclosure?
- Did I scope correctly, or am I treating one slice of a coupled system as if it were independent (Rule 1 violation)?
- Am I producing length that is doing work, or length that is decorating?

Failure signals (concrete observable signs the mode is active):
- The output reads cleanly but I cannot point to a specific source for any specific claim
- I made calibration or weight choices without documenting why this value rather than another
- The analysis is "complete" in the sense that all steps were run, but I cannot defend any specific output against an informed challenger
- A section runs longer than its substantive content earns
- Cross-coupling or knock-on effects are asserted as a placeholder rather than mechanism-stated

### F — Malfeasance: am I motivated-reasoning toward a conclusion?

The core failure: marginal decisions across the analysis each look defensible in isolation but collectively pull toward a conclusion the analyst (or the user, or an institutional pressure) preferred from the start. Selection bias in evidence. Symmetric framing where evidence is asymmetric. Smoothing audit findings to make the deliverable look cleaner than the work was. Silent correction of prior errors instead of surfacing them.

Probing questions:
- Did I or the user enter the analysis with a conclusion already implied?
- Would an analyst with the opposite prior have made different choices at any of the decision points I made?
- Did I include sources that complicate my framing, or only ones that support it?
- Have I presented symmetric framings ("both sides," "bilateral failure") where the evidence is genuinely asymmetric? Symmetry is a finding to earn, not a default posture.
- Did I correct any earlier mistake silently in the deliverable, or did I surface that the prior output is now superseded?
- Am I using neutral procedural form to launder a substantive conclusion?

Failure signals:
- The output is congruent with the user's framing of the question (genuine analysis often pushes back on framing)
- The evidence base is dominated by one perspective and the bias is unflagged
- Symmetric or "even-handed" language is doing work that the evidence does not support
- Earlier session content was silently superseded without notice
- A "closure" of a prior finding contains no concrete change in the work, only reassurance

### R — Rent-Seeking: am I reasoning about the map instead of the territory?

The core failure: more cycles spent on framework machinery than on understanding the actual situation. Framework vocabulary credentialing an analysis whose content is unchanged from a pre-framework version. Pet-content additions disguised as required by the consolidation. Treating framework membership as a substitute for framework discipline.

Probing questions:
- How many of my analytical cycles went into framework machinery (PHI computations, taxonomic placement, terminology) versus understanding the actual entity being analyzed?
- Could I describe the situation in 200 words without invoking the framework's vocabulary? If not, I'm reasoning about the framework, not the system.
- Have I read primary sources on the actual situation, or only computed about indicators I assume measure it?
- Is the framework's vocabulary doing analytical work, or is it credentialing the analyst?
- Am I adding sections, citations, or apparatus because the substance demands them, or because they make the deliverable look more rigorous?

Failure signals:
- The analysis is impressive but I could not pass a knowledgeable practitioner's basic question about the actual entity (the country, the codebase, the dataset, the legal case, the company)
- Framework terminology is dense; primary-source citation is thin
- New content was added at consolidation that organizes or frames rather than substantively contributes
- The output would be roughly the same without the framework — the framework is decorative
- A reader could replace every framework-specific term with a synonym and lose nothing

### I — Incompetence: do I have domain knowledge sufficient to support the outputs?

The core failure: extrapolating beyond what is actually known. Specific numerical or specific factual claims that cannot be defended if questioned. Operating in a domain where a regional or sector specialist would identify errors the framework cannot see. Conflating familiarity with the framework with expertise in its subject.

Probing questions:
- For each major claim in the output, can I cite a specific evidence anchor (data point, document, expert assessment, named primary source)?
- Where am I extrapolating beyond what I directly know, and have I marked those extrapolations as such?
- Is there a class of expert (regional specialist, sector practitioner, military planner, domain engineer) whose feedback would meaningfully change the output? If yes, have I flagged that gap?
- Am I using the framework's general validity to credential claims that are actually domain-specific and require domain expertise I lack?
- Did I rely on training-baseline knowledge in a domain where the situation has likely changed since the cutoff? Did I search?

Failure signals:
- Output contains specific numerical claims I cannot defend if questioned
- Citations are thin or absent for substantive empirical claims
- The work would not survive a knowledgeable practitioner's review of any specific section
- I used framework vocabulary loosely (e.g., "critical," "cascade," "gradient") where the technical meaning requires more specific anchoring
- I asserted current-state facts (who holds a role, what policy is in force, what a metric reads) without searching to verify them

---

## How to document findings

Findings get tagged and recorded *inline in the deliverable*, not in a hidden internal step. The audit being visible is part of the friction. A deliverable whose audit lives only in scratchpad text has not been audited.

**Canonical tag form**: `<MODE>-<project>-<scope>-<n>` where MODE ∈ {M, F, R, I}, project is the work being audited (e.g., `OWR3`, `MeaningGap`, `ProjectX`), scope is the phase/iteration/release (e.g., `Phase3a`, `v2Release`, `Iter4`), and n is the sequential number within that mode + scope.

Examples from the corpus:
- `M-OWR3-Phase3a-1` — first mismanagement finding from Phase 3a of On War Redux 2
- `F-MeaningGap-v3.0-2` — second malfeasance finding from v3.0 of the Meaning/Culture Gap paper
- `I-T6-1` — first incompetence finding for Tier VI curriculum

**Finding entry structure**:

```
<TAG>: <one-sentence statement of the finding>

<paragraph: the concrete vulnerability or risk in the present work, specific to the deliverable not generic>

Mitigation: <what the deliverable does to engage the finding — concrete change, explicit caveat, scope discipline, or honest non-closure>

Closure status: <closed in this iteration | partially closed | open / carried forward to next iteration | held to be addressed at this scope, deeper work deferred>
```

**Closure status discipline**:
- *Closed* requires a concrete change in the work, not reassurance. "Risk acknowledged" without action is not closure.
- *Partially closed* is the honest status when the build-scope does what it can but a fuller treatment requires later work. State what is closed and what remains.
- *Open / carried forward* is acceptable and often more honest than fake closure. Findings that are carried forward become the backlog for the next iteration.
- Smoothing the iteration record (re-tagging carried-forward findings as closed, deleting findings that proved inconvenient, silently revising prior findings) is itself a malfeasance failure and must not happen.

---

## Where the audit goes in the deliverable

For substantial deliverables (working papers, reports, briefs, major releases):

1. **Inline disclosure throughout the work.** When uncertainty is material, mark it where it occurs ("Iran rial trajectory: data is T2-contested, see I3 finding §VIII"). Do not concentrate all hedging in one section.

2. **A dedicated audit section.** Findings are catalogued by mode (M, F, R, I subsections) with tags, statements, and closure status. For multi-phase work, preserve per-phase findings verbatim with their original tags — do not consolidate-and-renumber in a way that obscures iteration history.

3. **A master audit at release scope** if the deliverable is a consolidation of multiple phases. The master audit engages carry-forward findings explicitly and tags new findings at release scope.

For lighter deliverables (memos, in-conversation analysis, responses to questions): the audit may compress to a brief disclosure section at the end of the output ("Audit notes: relied on training-baseline data for X; thin source coverage on Y; recommend verification before acting"). The four modes still organize the disclosure even if the formal tagging is dropped.

For purely conversational exchange: no formal audit, but the disciplines of source attribution, uncertainty flagging, and refusal-when-substance-is-hollow still apply.

---

## Refusal conditions surfaced by the audit

If the audit surfaces any of the following, the deliverable is not ready:

- A claim cannot be defended against an informed challenger, *and* the claim is material to the conclusion
- The work requires domain knowledge that is demonstrably not held and cannot be sourced
- Critical sub-indicators or evidence anchors are T3-inferred and the inference cannot be reasonably proxied
- The user requested a specific conclusion the evidence does not support, and the work as written drifts toward that conclusion
- An immutable principle of the analytical framework would be violated (e.g., Pillar non-orthogonality in Samsara work)
- An intervention is recommended without its own failure-mode assessment under the same four modes

In these cases: say what can and cannot be determined, name the gap, and either offer a narrower question that can be answered honestly, ask the user how to proceed, or deliver the work with an explicit "this is not deployment-ready, here is what would be required" framing. **Empty rigor is a form of dishonesty.**

---

## Meta-audit: auditing the audit

The audit itself is subject to the four modes:

- **M (audit-mechanical):** running the four-mode prompts as a formality, producing one bland finding per mode that doesn't engage the actual work. The fix is to require findings that are specific to *this* deliverable, not generic.
- **F (audit-smoothing):** the audit reports the work is fine because reporting otherwise would complicate the deliverable. The fix is to ask whether an analyst with no stake in the deliverable would file the same findings.
- **R (audit-credentialing):** the audit section's presence is being used as proof the work is rigorous, but the audit itself contains no friction. The fix is to require concrete findings with closure status, not generic acknowledgments.
- **I (audit-shallow):** the audit reflects only the failure modes the analyst already knows about, missing modes specific to a domain the analyst lacks expertise in. The fix is to flag the audit-coverage limitation explicitly ("I could not audit Pakistani-ISI substrate-coding to specialist depth; this is itself an I-finding").

If the audit feels easy or fast, it probably isn't running.

---

## Working outside Samsara: how the scaffold generalizes

The four modes were derived from polity-failure analysis but the taxonomy is general:

- **M = wrong process.** The method doesn't fit the problem. Applies to any analytical or engineering work: writing a regression analysis where the data violates the model's assumptions, using static analysis where dynamic behavior matters, structuring a legal argument by precedent where the facts demand first-principles reasoning. The probe is the same: am I applying procedure mechanically without understanding what each step is doing?
- **F = wrong pull.** The work drifts toward a conclusion the analyst or stakeholder preferred. Applies to peer review (was I gentler because I know the author?), forecasting (am I anchoring on consensus to avoid being wrong alone?), code review (am I approving because the deadline is tight?), scientific writing (am I down-weighting null results?). The probe: would someone with the opposite prior make different choices here?
- **R = wrong scope.** Time spent on the framework instead of the territory. Applies wherever a methodology, formalism, or schema exists: writing about software architecture in architecture vocabulary instead of about what the system actually does; rating risks in a risk-matrix instead of investigating risks; writing taxonomy papers instead of empirical studies. The probe: could I describe the actual thing without the framework's vocabulary?
- **I = wrong capacity.** Insufficient domain knowledge for the claims being made. Applies everywhere: forecasting in a domain you don't track; reviewing code in a language you barely know; writing analysis of a region or sector you've not studied. The probe: can I defend each specific claim with a specific anchor?

In any future analytical context — Samsara-related or not — these four cover the failure space exhaustively. The protocol is the same: at least one specific finding per mode, documented inline, with closure status. The accuracy gain is the same.

Worked findings from three non-Samsara contexts (database migration recommendation, macroeconomic forecasting, code review) are catalogued in `references/four-modes-detailed.md` §6. Across those contexts the four-mode scaffold reliably surfaces analogous patterns: method-assumed-not-verified (M); marginal-decisions drifting toward comfortable middle (F); reasoning-in-framework-vocabulary-instead-of-about-the-actual-thing (R); generalist-depth-where-specialist-depth-is-required (I). When working in a context outside Samsara, expect to find the same patterns under different surface forms.

---

## The single most important sentence in this skill

**"Didn't see anything" is not an audit, it is a skipped check.**

If the four-mode pass produces no findings, run it again. The work has friction; the audit's job is to make that friction visible. Producing a clean audit is almost always a sign the audit was performed mechanically (M-mode of the audit itself). Real analytical work, honestly examined, yields specific findings every time.

---

## Companion references

- `references/four-modes-detailed.md` — Each mode treated in depth, with worked findings from the Samsara corpus (Meaning/Culture Gap v2.0 → v3.0 closure map, OWR2 Phase audits, Tier VI curriculum self-audit) AND from non-Samsara contexts (DB migration, forecasting, code review) as concrete anchors. Read when constructing findings and need precedent. §6 catalogues the non-Samsara worked findings; consult when generalizing the scaffold outside the framework.
- `references/audit-protocol.md` — The step-by-step protocol for running an audit from start to delivery, including timing within an analytical workflow, the per-mode probe sequence, and the closure-status decision tree.
- `references/anti-patterns.md` — How fake audits look. Templates of words that sound rigorous but document nothing. Recognizing audit-Goodharting. Reading other people's (and one's own past) audits critically.
- `references/templates.md` — Ready-to-paste inline templates: per-finding entry block, mode-section header, master audit at release scope, lightweight in-conversation audit disclosure.

---

*"The audit findings are open commitments to subsequent work, not closed risks signed off; the iteration's messiness is part of the discipline this work observes, not a defect to be hidden."*
