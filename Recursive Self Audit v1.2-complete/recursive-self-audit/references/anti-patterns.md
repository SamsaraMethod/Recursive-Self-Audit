# Anti-Patterns — How Fake Audits Look

A real audit produces specific findings, with concrete mitigations, with honest closure-status. A fake audit produces words. Distinguishing the two is the discipline this reference is for.

The point is not to embarrass past audits (audits drift toward the failure modes the same way analyses do) but to recognize the patterns in current work and revise before delivery.

---

## The "we ran the audit" audit

**Pattern:** the audit section exists. It contains four sub-headers (M, F, R, I). Each sub-header contains a paragraph. The paragraphs are generic — they would apply to any analysis on any topic. The closure status is uniformly "closed" or "addressed."

**Example of what this looks like:**

> ### Mismanagement (M) Findings
> The analysis was conducted with attention to methodological discipline. Where data was uncertain, this was noted. The work observes the Rule 3 commitment to refuse hollow elaboration.

**Why it's fake:** the paragraph could be cut and pasted into any deliverable. It engages no specific decision in this work. It produces no specific finding. It does not document friction.

**The real version:**

> M-ProjectX-v1.0-2: The normalization choice for sub-indicator S4 was made by analogy to the canonical S3 normalization without verifying that S4 has the same measurement scale. S3 is a direct ratio (raw value / benchmark) and S4 was given the same treatment, but S4 is actually a survey percentage that should have been treated as a direct percentage. The numerical difference at the canonical baseline is small (within 0.02 PHI units) but the choice was procedural rather than substantive. *Mitigation:* the choice is flagged in §IV.3; the v1.1 backlog includes redoing S4 with the correct normalization and verifying the canonical baseline shift. *Closure status:* open / carried forward to v1.1.

The real finding names a specific decision, in a specific section, with a specific consequence, and an honest closure that says "I noticed this; I haven't fixed it yet; here is what fixing it requires."

---

## The "everything closed" audit

**Pattern:** every finding is marked closed in this iteration. The closure language is reassuring ("the risk is engaged through framing language"; "the issue is held to be addressed"). No findings are carried forward.

**Why it's fake:** real analytical work surfaces findings that cannot be fully closed in the iteration that produced them. Findings beyond the build-scope, findings requiring specialist arbitration, findings that need new data — these are normal. An audit that closes every finding is either auditing trivial issues or smoothing the closure record.

**The real version:** at least some findings carried forward, with explicit backlog entries. The framework's discipline is that *carry-forward is more honest than fake closure*. The next iteration's audit engages the carry-forward backlog; that engagement is how the framework accumulates discipline over time.

---

## The "look at all our findings" audit

**Pattern:** the audit section is long. Many findings per mode. Closure language elaborates each. But the findings are mostly cosmetic or organizational — formatting consistency, cross-reference verification, length budgets met or slightly exceeded.

**Why it's fake:** the audit performs rigor by volume. The findings are real in the sense that they identify real things, but they are not the findings the audit is most needed for. Substantive findings on framing, conclusion-shape, evidence-asymmetry are absent or buried.

**The real version:** fewer findings, but the findings engage the substantive risks of the work. A two-finding M section that names the two real mismanagement risks is more honest than a six-finding M section that includes "length grew by 6%" as a finding.

The cosmetic findings can be in the audit — they're not wrong — but they should not crowd out the substantive ones.

---

## The "audit-by-acknowledgment" audit

**Pattern:** findings are stated. Each is acknowledged. The acknowledgment is presented as engagement. There is no corresponding change in the deliverable, no carry-forward backlog entry, no scope clarification.

**Example:**

> F-ProjectX-v1.0-1: The evidence base on the central claim is one-sided. *Mitigation:* the bias is acknowledged. *Closure status:* closed.

**Why it's fake:** "acknowledged" is not a mitigation. The finding is real; the closure isn't. The closure-status discipline requires either a concrete change ("added two contrary sources to §III.2"), a partial closure ("added one contrary source; full source-diversity audit deferred to v1.1"), or an open carry-forward ("the bias is documented but unresolved; v1.1 must address").

**The real version:**

> F-ProjectX-v1.0-1: The evidence base on the central claim is dominated by Source-Class-A. The bias is documented in §III.2. *Mitigation:* added two Source-Class-B references for the central claim and one Source-Class-C; verified that the central claim survives the diversified source base. *Closure status:* closed for the central claim; v1.1 backlog includes the same diversification pass on the secondary claims.

---

## The "we already audited this" audit

**Pattern:** a previous version of the work was audited. The current version inherits the audit. New findings specific to the current version are absent or thin.

**Why it's fake:** every iteration's audit is on the iteration's deliverable, not on the lineage. A new iteration introduces new decisions and new failure-mode opportunities. The carry-forward findings from the prior audit are part of the new audit, but they are not the new audit. The new audit has its own findings.

**The real version:** the audit section includes both (a) explicit engagement of carry-forward findings from the prior iteration, marked with their original tags and updated closure status, and (b) new findings tagged with the current iteration's scope.

---

## The "framework's discipline guarantees rigor" audit

**Pattern:** the audit section asserts that the work observes Rule 1, Rule 2, Rule 3, etc. The audit reads as a declaration of methodological commitment rather than as findings.

**Why it's fake:** following the rules is the baseline. The audit is not the report-card on rule-following; the audit is what catches the places where rule-following was attempted but failed. The rules themselves cannot be the audit's findings.

**The real version:** the audit names places where, despite the rules being observed in form, the analysis still drifted in a failure-mode direction. "Rule 4 calibration was run, but the calibration baseline chosen was inherited from the prior iteration without re-verifying its appropriateness for this case — M-mode finding."

---

## The "framework-vocabulary" audit

**Pattern:** the audit uses framework vocabulary heavily. "Substrate-coupling diagnostics were applied"; "the gradient-flattening intervention assessment surfaced no new risks"; "the cascade-threshold mechanism is operative." A reader fluent in the framework reads it as rigorous. A reader not fluent in the framework cannot tell whether anything was actually examined.

**Why it's fake (R-mode of the audit itself):** the audit is reasoning in framework vocabulary instead of about the actual situation. The framework's terms are doing presentational work; the actual examination of the work is absent or obscured.

**The real version:** the audit uses plain language to state what was examined and what was found. Framework vocabulary appears where it does analytical work, not where it does decorative work. An interested non-framework reader could follow the findings and assess whether they engage the actual risks.

---

## The "we've improved since last time" audit

**Pattern:** the audit's narrative arc is improvement. Findings from previous iterations are closed. New findings are characterized as smaller than previous findings. The trajectory is reassurance.

**Why it's fake:** real iterative work doesn't have a clean improvement trajectory. Some findings get closed; other findings get surfaced that earlier work didn't see. A new iteration usually surfaces findings that are *not* smaller than previous findings — they're different. The improvement narrative is comforting and frequently false.

**The real version:** the audit reports what was closed, what was newly surfaced, and where the iteration's scope did not allow engagement. The trajectory is honest. The work might be improving; it might be uncovering new failure-mode surfaces; it might be doing both. The audit doesn't have to claim a narrative.

---

## The "auditor was not the analyst" audit

**Pattern:** in some settings (especially with AI assistance), there's pressure to treat the audit as a separate critical-friend pass — a different analyst examining the work. The audit becomes more comfortable because the critical-friend role lets the analyst dissociate.

**Why this is dangerous:** the audit's value comes from the analyst auditing the analyst's own decisions, not from a third-party perspective on the artifact. Real audits implicate the analyst's choices, including the choices the analyst would not have wanted to make visible. The dissociated critical-friend audit produces findings about "the work" rather than findings about decisions the analyst made.

**The real version:** the audit is in the first person, however awkward. "I selected this normalization because it was the canonical default; I did not verify that the default was appropriate for this case." This is the M-finding. The dissociated form ("the normalization choice may have been suboptimal in this case") is the smoothed form.

---

## The "no findings" audit

**Pattern:** "The four-mode pass surfaced no substantive findings. The work observes the framework's disciplines."

**Why it's fake:** this is the canonical case Rule 2 specifically prohibits. *"Didn't see anything" is not an audit, it is a skipped check.* An analytical product without a real Rule 2 audit is structurally incomplete regardless of its other qualities.

**The real version:** if the four-mode pass genuinely produced no findings, run the pass again and look harder. If the second pass also produces no findings, examine whether the pass is being run on a deliverable substantial enough to warrant an audit (light conversational exchange doesn't need a full audit). If the deliverable is substantial and the audit still produces no findings, the audit isn't running.

---

## Recognizing audit-Goodharting

Goodhart's Law: when a measure becomes a target, it ceases to be a good measure. The audit can be Goodharted — optimized to look rigorous without doing the work.

Signs of audit-Goodharting:
- The audit's word count grew across iterations while substantive findings became thinner
- The audit's structure became more elaborate (sub-categories, finding-type taxonomies, cross-reference tables) without the findings themselves becoming more substantive
- The audit became a deliverable in itself, divorced from the analytical work it was supposed to interrogate
- Discussion shifted from "what did the audit find" to "did the audit conform to the protocol"
- A clean audit became a deliverable goal

The fix is the same as for analytical Goodharting: return to the territory. The audit's job is to interrogate the work; the protocol is the structure for that interrogation. If the protocol becomes the goal, the audit isn't doing its job.

---

## Reading other people's audits (and your own past audits) critically

When reviewing a deliverable that includes an audit section, the audit itself is a finding-rich surface:

- Does it have specific findings or generic acknowledgments?
- Do findings have concrete mitigations or reassurances?
- Are any findings carried forward open?
- Does it engage prior-iteration findings (if applicable)?
- Does it surface anything uncomfortable, or does it read as exoneration?
- Does it use plain language or hide behind vocabulary?
- Does it tell you anything you wouldn't have guessed from reading the deliverable?

If the audit is clean and the deliverable is substantial, the audit probably isn't running. The deliverable should be read with the assumption that failure modes are present and undocumented.

---

## Closing observation

Anti-patterns are not signs of bad faith; they're signs of the failure modes operating on the audit. Each anti-pattern maps to one of the four modes:

- "We ran the audit" / "no findings" / "framework's discipline guarantees rigor" → M of the audit (mechanical, going through the motions)
- "Audit-by-acknowledgment" / "everything closed" / "improvement narrative" → F of the audit (smoothing findings toward reassurance)
- "Framework-vocabulary" / "audit-Goodharting" / "look at all our findings" → R of the audit (auditing the audit's appearance instead of the work)
- "Auditor was not the analyst" / "we already audited this" → I of the audit (failure to recognize what wasn't examined)

The same four-mode taxonomy that catches failure in the work catches failure in the audit. The discipline is recursive all the way down. That is the point.
