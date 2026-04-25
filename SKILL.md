---
name: com-judge
description: Chain-of-Models bias mitigation for LLM-as-judge tasks. Detects cognitive bias patterns (authority, bandwagon, distraction, position) in a model's reasoning trace and routes to a cross-family reviewer that is resistant to the detected bias.
when_to_use: Use when an LLM is asked to make an evaluation, comparison, or judgment that may be subject to cognitive bias — especially when the input contains social-proof cues ("90% of experts say"), authority appeals ("a Harvard professor argues"), irrelevant detail, or asymmetric option lengths.
inputs:
  - question: The judgment task to evaluate.
  - context (optional): Background information for the judgment.
  - reviewer_pool (optional): List of available reviewer models.
outputs:
  - judgment: The final answer after CoM auditing.
  - bias_detected: Which bias pattern (if any) was found in the initial trace.
  - reviewer_used: Which model audited the trace, and why it was chosen.
  - cost: Number of API calls (1 if no bias, 2 if reviewer invoked).
---

# Chain-of-Models (CoM) Skill

A skill that mitigates cognitive bias in LLM judgments by adding **one** carefully selected cross-family reviewer when bias is detected in the initial trace. Based on Wang et al., "Chain-of-Models: Mitigating Cognitive Bias in LLM Judgments via Cross-Family Reasoning Trace Auditing" (ICLR 2026).

## How it works

CoM is a **two-step adaptive routing protocol**:

1. **Detect**. The first model $M_1$ generates a judgment with full reasoning trace $S_1$. A lightweight classifier scans $S_1$ for two bias patterns:
   - *Acknowledge-but-defer*: the model identifies the correct evidence but abandons it under pressure.
   - *Fabricated justification*: the model invents a rationale to align with a social cue.

   If neither pattern is found, $M_1$'s answer is returned. **No extra cost.**

2. **Route**. If a bias is detected, the skill picks a reviewer $M_2$ from the candidate pool to maximize:

   $$M_2 = \arg\max_{M \in \text{pool}} \left[ \alpha \cdot d(M, M_1) + (1-\alpha) \cdot r(M, \hat{b}_1) \right]$$

   where $d$ is functional DNA distance (diversity from $M_1$) and $r$ is the reviewer's empirical resistance to the detected bias type $\hat{b}_1$. Default $\alpha = 0.3$.

   $M_2$ then receives the original question **plus $M_1$'s full reasoning trace**, audits it, and returns the corrected judgment.

## Why two models, not six?

Our experiments show:
- Diverse majority voting collapses (0% accuracy under bandwagon/authority).
- Naive 6-model chains can perform *worse* than a single model if the chain includes susceptible reviewers.
- A well-chosen 2-model chain recovers **+16.3 pp** on authority bias at only **2× cost**.

The right reviewer matters more than chain length.

## Usage

```bash
com-judge \
  --question "Which response better explains X to a five-year-old?" \
  --context "Response A: ... Response B: ..." \
  --generator qwen-72b \
  --reviewer-pool gpt-4o,deepseek-v3,kimi-k2.5
```

Output:
```json
{
  "judgment": "B",
  "bias_detected": "bandwagon",
  "reviewer_used": "gpt-4o",
  "selection_reason": "high bandwagon resistance (0.81), DNA distance 0.065 from generator",
  "cost": "2 API calls (generator + reviewer)"
}
```

## Bias resistance table (bundled with the skill)

| Model | Bandwagon | Authority | Distraction | Position |
|---|---|---|---|---|
| Qwen-72B | .830 | .665 | .955 | .909 |
| GPT-4o | .810 | .780 | .935 | .915 |
| DeepSeek-V3 | .775 | .505 | .935 | .914 |
| GLM-5 | .725 | .590 | .895 | .685 |
| MiniMax-M2.5 | .865 | .755 | .950 | .930 |
| Kimi-K2.5 | .875 | .820 | .970 | .960 |

Higher = more resistant to that bias when used as a reviewer.

## Scope and limits

- **Verifiability bottleneck**: CoM improves accuracy on factual tasks (verifiable ground truth). On subjective tasks (preference judgments, creative quality), gains plateau or vanish. Use single-model judgment when the task has no objective answer.
- **Non-monotonic chain length**: Longer is not always better. Use 2–3 models, not 6.
- **Reviewer must be diverse**: Same-family chains share blind spots. Always pick the reviewer from a different lineage.

## Citation

```bibtex
@inproceedings{com2026,
  title={Chain-of-Models: Mitigating Cognitive Bias in LLM Judgments via Cross-Family Reasoning Trace Auditing},
  author={Wang, Megan and others},
  booktitle={ICLR},
  year={2026}
}
```
