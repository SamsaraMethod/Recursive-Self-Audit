# Templates — Ready-to-Use Audit Block Forms

Templates for incorporating the recursive self-audit into a deliverable. Each is calibrated to a different deliverable scope. Copy, fill in the specifics, do not deliver until the placeholders have been replaced with substantive findings.

The templates are scaffolding. The discipline is in what you fill them with. A perfectly-formatted template with generic findings is not an audit (see `anti-patterns.md`).

---

## Template 1 — Full audit for a substantial deliverable

Use for: working papers, research reports, formal briefs, major releases.

```markdown
## Recursive Self-Audit (SAMSARA Rule 2)

This audit applies the four-mode failure assessment (Mismanagement, Malfeasance / Framing, Rent-Seeking, Incompetence) at <SCOPE> scope, per SAMSARA Rule 2 binding all framework deliverables. Findings are tagged <MODE>-<PROJECT>-<SCOPE>-<N> for traceability across iterations.

### Mismanagement (M) Findings

**M-<PROJECT>-<SCOPE>-1: <one-sentence finding>**

<paragraph describing the specific vulnerability: which decision, in which section, with which concrete consequence>

*Mitigation:* <what the deliverable does to engage the finding — concrete change, explicit caveat, scope discipline, or honest non-closure>

*Closure status:* <closed | partially closed | open / carried forward to <NEXT-ITERATION> | held to be addressed at this scope>

**M-<PROJECT>-<SCOPE>-2: <finding>**
[...]

### Malfeasance / Framing (F) Findings

**F-<PROJECT>-<SCOPE>-1: <finding>**
[...]

### Rent-Seeking (R) Findings

**R-<PROJECT>-<SCOPE>-1: <finding>**
[...]

### Incompetence (I) Findings

**I-<PROJECT>-<SCOPE>-1: <finding>**
[...]

### Compound Findings

<any cross-mode interactions identified in Step 6 of the protocol; M+F, F+R, R+I, M+I, or three/four-mode compounds>

### Carry-Forward Backlog

Findings remaining open at this iteration's close, to be engaged by the next iteration:
- <TAG>: <one-sentence summary>
- ...
```

---

## Template 2 — Master audit for a multi-phase or multi-iteration consolidation

Use for: release-scope audits on consolidated work (the OWR2 v3.0 §X / Part XI pattern).

```markdown
## Iteration Audit Register (Part X)

This Part is the consolidated audit register for <DELIVERABLE> <VERSION>. It is produced under the methodological commitment that any framework-anchored analytical product is audited against the four failure modes (M/F/R/I) applied reflexively.

Part X is structured to preserve the iteration history rather than smooth it into a clean release narrative. Each phase's audit findings are retained verbatim with their original tags. Findings closed by execution in subsequent phases are noted as such; findings carried forward open are flagged explicitly.

### X.1 Master Discipline Inventory

<the rules, directives, or commitments governing the work>

### X.2 Phase 1 Findings (verbatim)

[the Phase 1 audit, sub-sections per mode]

### X.3 Phase 2 Findings (verbatim)

[...]

### X.<N> Consolidation-Step Audit

This sub-section audits the consolidation step itself, distinct from the audit on the underlying work. The four-mode pass examines whether the consolidation introduced new M/F/R/I findings (e.g., new prose that is consolidation-organizing vs. content-additive; framing risks in master preface; cross-reference resolution post-merge).

#### M Findings on the consolidation
[...]

#### F Findings on the consolidation
[...]

#### R Findings on the consolidation
[...]

#### I Findings on the consolidation
[...]

### X.<N+1> Refresh Triggers

Conditions under which this work should be refreshed: <list>

### X.<N+2> DO-NOT-DEPLOY Reaffirmation (if applicable)

<the deliverable's deployment status, restated at master scope>

### X.<N+3> Master Closing Note

<what is settled, what is unsettled, what remains backlog>

---

## Part XI — Master Rule 2 Self-Audit (<VERSION> Release)

This Part is the master Rule 2 self-audit on the <VERSION> release as a whole. It is distinct from §X.<N>, which audits only the consolidation step. Part XI is the substantive Rule 2 closure for the release: the four-mode failure assessment applied to the consolidated master file at release scope.

The four-mode failure assessment is applied at release scope. Findings are tagged M-<PROJECT>-<VERSION>Release-N, F-<PROJECT>-<VERSION>Release-N, R-..., I-... for traceability into subsequent audit registers.

### XI.1 Scope of This Audit

<what the release comprises and what the audit's scope is>

### XI.2 Mismanagement (M) Findings
[release-scope M findings, engaging carry-forward findings from §X.2 through §X.<N>]

### XI.3 Malfeasance / Framing (F) Findings
[release-scope F findings]

### XI.4 Rent-Seeking (R) Findings
[release-scope R findings]

### XI.5 Incompetence (I) Findings
[release-scope I findings]

### XI.6 Disposition of the Release

<the substantive Rule 2 closure: what the release commits to, what it does and does not deliver, what subsequent iterations are obligated to engage>
```

---

## Template 3 — Lightweight audit for a memo, brief response, or in-conversation analysis

Use for: a single substantial response in conversation, a short brief, a focused analytical answer.

```markdown
---

**Audit notes (Rule 2 / four-mode pass):**

- **M (Mismanagement):** <one specific finding on method, scoping, or procedure in this response>
- **F (Malfeasance / Framing):** <one specific finding on conclusion-drift, evidence-selection, or framing>
- **R (Rent-Seeking):** <one specific finding on framework vs. territory, or framework-credentialing>
- **I (Incompetence):** <one specific finding on knowledge gaps, training-baseline reliance, or specialist depth>

<one-paragraph statement of what this means for how the response should be used: what the analyst stands behind, what should be verified before acting, what would change with better data or deeper specialist input>
```

---

## Template 4 — Inline disclosure (not a substitute for a full audit; supplements one)

Use for: flagging specific findings *at the point in the deliverable where they occur*, in addition to the dedicated audit section.

```markdown
<the analytical claim>

> *<MODE>-flag:* <brief note explaining the failure-mode risk at this specific point and pointing to the full finding in the audit section>

<continued analysis>
```

Examples:
- `> *I-flag:* the rial collapse figure of >1.1M/USD is T2-contested; see I3 in the audit register §VIII for source-quality details and the v3.0 verification through 30 April 2026.`
- `> *F-flag:* the bilateral framing in this section requires evidence-weighting per §V.2 protocol; see F3 in the audit register for the asymmetric-bilateral worked example anchoring this requirement.`
- `> *M-flag:* the normalization for sub-indicator S4 inherits canonical-S3 form; see M-ProjectX-v1.0-2 in the audit register for the alternative form and the v1.1 backlog entry.`

The inline flag pattern was developed in the OWR2 v3.0 release to distribute audit-relevant context to the points in the body where readers encounter it, rather than concentrating all of it in the audit section. Use sparingly; the audit section is still the canonical record.

---

## Template 5 — Per-finding entry block (the atomic unit)

This is the structure every finding should fit, regardless of which template above it sits within:

```markdown
**<TAG>: <one-sentence finding>**

<context paragraph: which decision, where in the deliverable, with what specific consequence — concrete, not generic>

*Mitigation:* <what the deliverable does — concrete change, explicit caveat, scope discipline, or honest non-closure>

*Closure status:* <one of:>
- "closed in this iteration" — requires a concrete change in the deliverable, not reassurance
- "partially closed" — the build-scope does what it can; fuller treatment requires later work
- "open / carried forward to <next iteration>" — engagement is deferred; backlog entry created
- "held to be addressed at this scope" — engaged at the level the deliverable's scope supports
```

A finding entry that lacks any of these four elements (TAG, finding statement, mitigation, closure status) is incomplete. Empty mitigations ("acknowledged") and uniform closures ("closed") across all findings are anti-patterns; see `anti-patterns.md`.

---

## Template 6 — Refusal disclosure (when audit surfaces fatal findings)

When the audit produces findings the deliverable cannot accommodate (specialist knowledge absent, conclusion drifts toward unsupported preferred outcome, method does not fit problem, intervention recommended without its own failure-mode assessment, immutable principle would be violated):

```markdown
## Audit-Driven Refusal

The Rule 2 audit on this deliverable surfaced finding(s) the build-scope cannot accommodate.

**Finding:** <TAG and one-sentence statement>

**Why this is a refusal condition:** <specific reason — specialist gap, conclusion-drift, method-mismatch, etc.>

**What I can deliver:** <narrower scope or partial product the audit clears>

**What would be required to close the gap:** <specialist input, additional data, scope adjustment, etc.>

**How to proceed:** <ask the user, recommend narrower scope, deliver with explicit non-deployment framing, etc.>
```

The refusal pattern preserves the audit's integrity. Delivering despite a fatal finding is the F-mode of the audit (smoothing findings into the deliverable rather than letting them affect what gets delivered).

---

## Tag-format quick reference

```
<MODE>-<PROJECT>-<SCOPE>-<N>
```

| Element | Examples |
|---|---|
| MODE | M / F / R / I |
| PROJECT | OWR3, MeaningGap, ProjectX, ClientBrief, T6 |
| SCOPE | Phase1, Phase3a, Phase4, v2.0, v3.0Release, Iter4, Sprint12 |
| N | sequential integer within MODE+PROJECT+SCOPE |

Examples from the corpus: `M-OWR3-Phase3a-1`, `F-MeaningGap-v2.0-3`, `R-OWR3-Phase4-2`, `I-T6-1`, `M-ProjectX-v1.0-2`.

Tag stability: once assigned, tags are not renumbered or reused. When a finding is closed, the tag is preserved with closure documentation. When a finding is carried forward, the next iteration's audit cites it by tag.

---

*The audit is a structure for honesty. The structure does not produce honesty; the analyst does. The structure makes it harder to skip the honesty step.*
