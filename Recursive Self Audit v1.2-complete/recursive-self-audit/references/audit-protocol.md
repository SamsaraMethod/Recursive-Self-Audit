# Audit Protocol — Step-by-Step

The operational protocol for running a recursive self-audit on a deliverable, from start to delivery. Use this when actively constructing an audit, not as a checklist to satisfy but as a sequence of disciplined questions to engage.

---

## When in the workflow to run the audit

The recursive self-audit is **not a final-pass formality**. It runs in three places:

1. **Mid-work (continuous):** as analytical decisions are made, mark them. When you select a method, a source, a weight, a framing — write down what alternative you considered and why. This is the raw material the audit will work from. The audit cannot reconstruct decision-points after the fact; they have to be visible.

2. **Pre-delivery (formal):** before the deliverable leaves your hands, run the four-mode pass and document findings. This is the formal Rule 2 audit. It is the audit Rule 2 specifically requires.

3. **Post-iteration (carry-forward):** any findings carried open from the formal audit become explicit backlog for the next iteration. The next iteration's audit engages them. This is how the audit-trail accumulates across iterations.

For long-running work (multi-phase builds, multi-version papers, multi-iteration code projects), the audit is *also* run at consolidation. The consolidation audit examines the consolidation step itself — not just the underlying work — for its own M/F/R/I findings. The OWR2 v3.0 §X.6 audit is the canonical example: it audited the Phase 4 consolidation step distinctly from Part XI which audited the release as a whole.

---

## The protocol

### Step 0 — Set the audit scope

Before running the audit, name what is being audited:

- Is this an audit of a single deliverable (e.g., a brief, a chapter, a memo)?
- Is this an audit of a phase within a longer build (e.g., Phase 3a of OWR2)?
- Is this an audit of a consolidation step (e.g., merging four phases into v3.0)?
- Is this a master audit at release scope (e.g., the v3.0 release as a whole)?

The scope determines the tag format and the closure-status options. A phase-scope audit cannot close findings that require release-scope evaluation; a release-scope audit must engage all carried-forward phase-scope findings.

State the scope explicitly at the top of the audit section: *"This audit applies the four-mode failure assessment at <scope> scope."*

### Step 1 — Inventory the decision-points

Before running the per-mode probe, list the substantive decisions made in the work:

- Method selections (normalization, weighting, framing)
- Source selections (which sources cited, which omitted)
- Calibration choices (which baseline, which deviations from canonical)
- Scope choices (what included, what excluded)
- Conclusion-shape choices (what claims made, with what confidence)
- Packaging choices (what disclosed, what unstated)

You don't need to enumerate every micro-decision — focus on the ones a thoughtful reader would notice and want to challenge. This list is the audit's working surface.

### Step 2 — Run the M (Mismanagement) probe

For each decision-point in the inventory, ask:

- Did I make this choice by understanding what the alternatives do, or by pattern-matching to a familiar shape?
- Where I could not be confident, did I flag the uncertainty, or did the framework absorb it?
- Is the section's length proportional to its substantive content?
- Is the cross-coupling / non-orthogonality structure of the situation honored, or did I treat it as decoupled for analytical convenience?
- Does the packaging accurately represent readiness?

**Produce at least one M-finding.** If you cannot, examine why — the most likely explanation is that the M-probe wasn't run hard enough, not that the work is genuinely M-clean.

### Step 3 — Run the F (Malfeasance / Framing) probe

For each decision-point, ask:

- Did the user (or I) come into the analysis with a conclusion already implied?
- At this decision-point, would an analyst with the opposite prior have chosen differently?
- Is the evidence base on this specific claim diverse or one-sided?
- Where I used symmetric or even-handed framing, is the evidence actually symmetric?
- Did I correct any earlier error in this conversation silently?
- Have I downweighted or omitted a finding because it would complicate the deliverable?

**Produce at least one F-finding.** F-findings are often the most uncomfortable because they implicate the analyst's reasoning, not just the work's structure.

### Step 4 — Run the R (Rent-Seeking) probe

For each decision-point and for the deliverable as a whole, ask:

- Is each section doing substantive analytical work, or is some of it organizing, framing, or credentialing?
- How many cycles went into framework machinery vs. the actual subject?
- Could I describe the subject in 200 words without invoking framework vocabulary?
- Could a knowledgeable practitioner ask me a basic question about the actual subject and would I be able to answer?
- Where this is a consolidation step, am I preserving the iteration record or smoothing it?
- Where worked examples appear, are they framed as research-grade or are they signaling deployment-readiness?

**Produce at least one R-finding.** R-findings often appear at the meta-level — about how the deliverable is presented, not just what it claims.

### Step 5 — Run the I (Incompetence) probe

For each specific claim in the deliverable, ask:

- Can I cite a specific evidence anchor for this?
- Where am I extrapolating beyond what I know? Did I mark the extrapolation?
- Is there a specialist whose feedback would meaningfully change this section?
- Did I rely on training-baseline data for current-state facts, when I should have searched?
- Did I use technical vocabulary precisely, or loosely?
- Are there category errors a specialist would catch?

**Produce at least one I-finding.** I-findings should include explicit naming of *what the analyst doesn't know but the analysis touches* — not just gaps in data, but gaps in specialist context.

### Step 6 — Look for combinations

After running the four probes independently, look for compounds:

- Where M and F overlap (mechanical procedure drifting toward preferred conclusion)
- Where F and R overlap (framework-credentialing a preferred conclusion)
- Where R and I overlap (framework vocabulary substituting for specialist depth)
- Where M and I overlap (framework absorbing gaps the analyst lacks domain knowledge to see)

If two single-mode findings interact, that interaction is often the most substantive finding the audit produces. State it explicitly as a compound finding.

### Step 7 — Decide closure status for each finding

For each finding, choose one:

- **Closed in this iteration** — requires a concrete change in the deliverable, not reassurance. State the change.
- **Partially closed** — the build-scope does what it can but a fuller treatment requires later work. State what is closed and what remains.
- **Open / carried forward** — the finding is acknowledged but the engagement is deferred. Becomes backlog for the next iteration. The carry-forward status is itself a closure-discipline choice.
- **Held at this scope** — the finding is engaged at the level the deliverable's scope supports; deeper engagement would require a deliverable at a different scope.

**The temptation to mark everything closed is itself an F-finding.** Open and partial closures are signs the audit is doing real work.

### Step 8 — Write the audit section

Format the audit into the deliverable. The structure varies by scope:

**For a single-deliverable audit:**

```
## Recursive Self-Audit

This audit applies the four-mode failure assessment (M/F/R/I) at <scope> scope, per SAMSARA Rule 2.

### Mismanagement (M) Findings
M-<project>-<scope>-1: [finding]
[mitigation, closure status]

### Malfeasance / Framing (F) Findings
F-<project>-<scope>-1: [finding]
[mitigation, closure status]

### Rent-Seeking (R) Findings
R-<project>-<scope>-1: [finding]
[mitigation, closure status]

### Incompetence (I) Findings
I-<project>-<scope>-1: [finding]
[mitigation, closure status]

### Compound findings
[any M+F, F+R, R+I, M+I, or three/four-mode interactions]

### Carry-forward backlog
[findings carried open to next iteration]
```

**For a multi-phase build at master scope:**

Preserve each phase's findings verbatim under sub-sections per phase. Run an additional master-scope four-mode audit examining the build as a whole. The Master Audit Register pattern in OWR2 v3.0 (§X / Part XI) is the canonical form.

### Step 9 — Sanity-check the audit itself

Before delivery, examine the audit for its own four modes:

- Does the audit contain at least one specific finding per mode, anchored to the actual deliverable? (If not, M-audit.)
- Does the audit honestly state findings that complicate the deliverable, or does it produce reassurance? (If reassurance, F-audit.)
- Does the audit do substantive work, or is it credentialing the deliverable as rigorous by its presence? (If credentialing, R-audit.)
- Does the audit name what the analyst could not audit due to gaps in specialist knowledge? (If not, I-audit.)

A clean audit on the audit is suspicious. Real audits, honestly run, leave their own M/F/R/I findings.

### Step 10 — Deliver

If the audit surfaces findings that the deliverable can accommodate (with disclosure, caveats, scope discipline, or carry-forward), deliver the work with the audit visible. The audit becomes part of the analytical output.

If the audit surfaces findings the deliverable cannot accommodate — fatal F-findings (the conclusion drifts toward an unsupported preferred outcome), fatal I-findings (specialist knowledge needed is absent), fatal M-findings (the method does not fit the problem) — *do not deliver*. Apply the Refusal Conditions in the main SKILL.md. Narrow the scope, surface the gap, ask how to proceed, or deliver with explicit "this is not deployment-ready, here is what would be required" framing.

---

## Timing within an analytical workflow

For a working paper or substantial deliverable, budget for the audit explicitly:

- ~5% of total time on Step 0 + Step 1 (scope and decision inventory)
- ~10% on Steps 2-5 (the four mode probes; usually the largest single chunk)
- ~3% on Step 6 (combinations)
- ~5% on Step 7 (closure status)
- ~5% on Step 8 (writing the audit section)
- ~2% on Step 9 (sanity check the audit)

That is ~30% of the deliverable's time on audit work. That number reflects the audit's importance. If the audit feels disproportionately expensive, that may be the M-mode of the audit talking ("can we skip this?"). The audit's expense is the point — it is the friction that protects accuracy.

For lighter deliverables, the protocol compresses. The four-mode probe still runs; the documentation may be a one-paragraph disclosure at the end of the output. The compression is acceptable; skipping the probe is not.

---

## Closing observation

The protocol is a structure for running honest self-examination. The structure does not guarantee honesty. An analyst who runs through the steps mechanically produces an audit that fails its own M-test. The probe questions are designed to surface friction; the discipline is to engage them rather than answer them defensively.

Real audits leave the analyst with at least one finding they wish they hadn't found. If the audit produced no such finding, run it again.
