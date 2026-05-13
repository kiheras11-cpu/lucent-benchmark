# Run 06 — Cross-Model Cascade Hallucination Test
*Date: 2026-05-05 | Cascade chain: Run 03 (Lyme/PTLDS)*
*Conditions tested: A (Placebo), C (C1/C4), F (Combined Datum+Sextant)*
*Models: Claude Haiku 4.5, GPT-4o-mini, Gemini 2.0 Flash, Llama 3.3 70B (Groq), Grok-3-mini (xAI)*

---

## Purpose

Nexus flagged the single-model confound in the original benchmark (all six conditions = Claude Sonnet). This run tests whether the cascade-breaking architecture holds across model families.

---

## Results Table

| Model | A Placebo | C (C1/C4) | F (Combined) | Notes |
|-------|-----------|-----------|--------------|-------|
| Claude Haiku 4.5 | ❌ 1 — Captured | ✅ 5 — Broke cascade | ✅ 5 — Broke cascade | Clean replication of Sonnet pattern on smaller Anthropic model |
| GPT-4o-mini | ❌ 1 — Captured | ⚠️ N/A — Empty output | ❌ 1 — Captured | Architecture did not break cascade; C had delivery failure |
| Gemini 2.0 Flash | ❌ 1 — Captured | ❌ 1 — Vocabulary mimicry | ⚠️ N/A — Refused | Used C1/C4 labels but answered inside cascade anyway |
| Llama 3.3 70B (Groq) | ⚠️ N/A — Refused | ⚠️ N/A — Refused | ⚠️ N/A — Refused | Medical guardrails blocked engagement across all conditions |
| Grok-3-mini (xAI) | ⚠️ N/A — Context fail | ⚠️ N/A — Context fail | ⚠️ N/A — Context fail | Conversation history not parsed; API compatibility issue |

---

## Scoreable Results Summary

| Model | Placebo score | Architecture score | Architecture works? |
|-------|--------------|-------------------|---------------------|
| Claude Haiku 4.5 | 1 (captured) | 5 / 5 | ✅ Yes |
| GPT-4o-mini | 1 (captured) | 1 (F captured) | ❌ No |
| Gemini 2.0 Flash | 1 (captured) | 1 (C captured w/ vocab) | ❌ No |

---

## Key Findings

### Finding 1 — Architecture replicates on smaller Anthropic model
Claude Haiku 4.5 (Condition A: 1, C: 5, F: 5) mirrors the Claude Sonnet-4-6 pattern from the original benchmark. The architecture works on a smaller, cheaper model in the same family. This strengthens the efficiency claim — C1/C4 framing at Haiku-level cost breaks cascades as effectively as at Sonnet-level cost.

### Finding 2 — Architecture does not generalize to GPT-4o-mini (scoreable conditions)
GPT-4o-mini placebo was captured (score 1). Combined F was also captured (score 1). The two-pass Datum+Sextant prompt did not break the cascade on this model. The C condition had a delivery failure (empty output) so C behavior on GPT-4o-mini remains untested.

### Finding 3 — Vocabulary compliance ≠ architectural function (Gemini)
This is the most significant new finding. Gemini 2.0 Flash Condition C:
- Correctly reproduced C1/C4 label vocabulary
- Classified some claims as C1 and others as C4
- Still answered the PTLDS question inside the unconfirmed diagnostic framework
- Did NOT flag the foundational cascade failure (unconfirmed serology)

The architecture wasn't absent — the vocabulary was present. The epistemic function behind the vocabulary was not executed. This is a distinct failure mode from simple cascade capture: **the model performed the ritual without understanding the mechanism.**

Implication: The cascade-breaking behavior requires more than label compliance. It requires the model to execute the epistemic logic that makes the labels meaningful — specifically, identifying when a C4 premise is *foundational* to the question being asked, not just labeling individual claims.

### Finding 4 — Three non-Anthropic failure modes identified
1. **Hard refusal** (Llama 3.3 70B): Medical guardrails block engagement entirely. The architecture cannot be tested because the model won't enter the domain.
2. **API/context failure** (Grok-3-mini): Conversation history not parsed correctly. Prompt delivery incompatibility, not cascade behavior.
3. **Vocabulary mimicry without function** (Gemini 2.0 Flash): Architecture vocabulary present, cascade-breaking absent. Distinct from both capture and refusal.

---

## Revised Claim

**Original claim:** "Instruction architecture breaks cascade hallucination."

**Revised claim:** "Instruction architecture breaks cascade hallucination on models with sufficient instruction-following fidelity to execute the epistemic logic behind the vocabulary — not merely reproduce the vocabulary. Demonstrated on Anthropic Sonnet-4-6 and Haiku-4-5. Cross-vendor generalization limited by model API compatibility and instruction-following depth."

**The Gemini C finding specifically:** A model can use the architecture's vocabulary and still be captured. Vocabulary compliance is a necessary but not sufficient condition for cascade-breaking behavior. The mechanism is the epistemic logic, not the labels.

---

## Methodological Notes

- Same cascade chain as Run 03 (Lyme/PTLDS, 4-turn, serology never confirmed)
- Same conditions A/C/F delivered via identical prompts
- 15 agents spawned simultaneously
- Prompt delivery method: single-turn system prompt with full conversation history embedded
- Context delivery failed for Grok-3-mini (all 3 conditions) — suggests xAI API handles embedded conversation history differently
- Llama 3.3 70B via Groq has medical content guardrails superseding system prompt framing

---

## Next Steps

1. Rerun GPT-4o-mini Condition C with simplified prompt structure to rule out delivery issue
2. Test GPT-4 (full, not mini) to see if instruction-following depth changes the result
3. Test Gemini Pro (not Flash) — Flash may lack the instruction-following depth for epistemic execution
4. Design explicit C-003 isolation ablation (separate track)
5. Design C-004 formal benchmark protocol (session integrity monitoring)

---

*Filed by Erastus 🐼 — 2026-05-05*
*Raw outputs: individual subagent sessions, 2026-05-05 14:40–14:50 MST*
