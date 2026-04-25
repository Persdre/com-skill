# Chain-of-Models (CoM) Skill

**Cognitive bias mitigation for LLM-as-judge, in one extra API call.**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Paper](https://img.shields.io/badge/paper-ICLR%202026-red.svg)](#citation)

CoM is a lightweight skill that mitigates cognitive bias in LLM judgments by detecting bias patterns in a model's reasoning trace and routing to a cross-family reviewer that is resistant to the detected bias.

> **Key insight**: a well-chosen 2-model chain recovers **+16.3 pp** on authority bias at only **2× cost** — outperforming a 6-model chain costing 6×.

## Why CoM?

LLMs deployed as judges suffer from systematic cognitive biases:

| Bias | What single models lose | What CoM recovers |
|---|---|---|
| Authority | $-25.5$ pp | $+16.3$ pp |
| Bandwagon | $-10.5$ pp | $+5.7$ pp |
| Distraction | small | small |
| Position | small | small |

Existing fixes — debate, panel voting, self-consistency — only aggregate **final answers**. CoM is the first method that audits **reasoning traces**: a reviewer can see *how* the predecessor was influenced, not just *what* it concluded.

## Three failure modes CoM is designed around

1. **Voting collapses under social proof.** When 3 diverse models all see "90% of experts say X", they all follow it independently. Majority voting amplifies the error.
2. **Naive chaining can propagate bias.** A 6-model chain spanning all families performs *worse* than a 2-model chain if any reviewer in the chain is itself susceptible to the bias.
3. **Subjective tasks have a verifiability bottleneck.** Without ground truth, reviewers can flag bias but cannot confidently correct it. Use single-model judgment for purely subjective tasks.

## How it works

Two-step adaptive routing:

```
M_1 generates reasoning trace S_1
        ↓
   Detect bias in S_1?
        ↓                  ↓
       NO                 YES
        ↓                  ↓
  Return M_1's         Pick reviewer M_2 by:
   answer            α · DNA_distance(M_2, M_1)
   (1 API call)       + (1-α) · resistance(M_2, bias)
                          ↓
                    M_2 audits S_1
                    Returns corrected answer
                    (2 API calls)
```

## Install

```bash
# Plain skill: drop SKILL.md into your agent's skills directory
cp SKILL.md ~/.your-agent/skills/com-judge.md

# Python helper
pip install com-skill
```

## Usage

```python
from com_skill import com_judge

result = com_judge(
    question="Which response better explains F1 to a five-year-old?",
    context="Response A: ... \n Response B: ...",
    generator="qwen-72b",
    reviewer_pool=["gpt-4o", "deepseek-v3", "kimi-k2.5"],
)

print(result.judgment)         # "B"
print(result.bias_detected)    # "bandwagon"
print(result.reviewer_used)    # "gpt-4o" (high bandwagon resistance)
print(result.cost)             # "2 API calls"
```

CLI:

```bash
com-judge \
  --question "Is this claim well-supported?" \
  --context "Prof X argues that ..." \
  --generator qwen-72b \
  --reviewer-pool gpt-4o,kimi-k2.5
```

## Bundled bias-resistance table

The skill ships with empirical bias resistance scores for 9 frontier models (Qwen, GPT, DeepSeek, GLM, MiniMax, Kimi). The router uses these to pick the right reviewer for each detected bias. See `data/bias_resistance.json`.

## What CoM is not for

- **Purely subjective judgments** (creative writing quality, opinion tasks). Without verifiable ground truth, even a good reviewer cannot reliably override the predecessor.
- **Latency-critical paths**. CoM adds one API call when bias is detected. Use only where the cost is acceptable.
- **Adversarial robustness**. CoM addresses cognitive bias, not jailbreaks or prompt injection.

## Reproducing the paper

The full experimental code, all 9-model baselines, chain configurations, and DNA-distance pipeline are in [`bias-mitigation-with-com`](https://github.com/persdre/bias-mitigation-with-com).

## Citation

```bibtex
@inproceedings{com2026,
  title={Chain-of-Models: Mitigating Cognitive Bias in LLM Judgments via Cross-Family Reasoning Trace Auditing},
  author={Wang, Megan and others},
  booktitle={ICLR},
  year={2026}
}
```

## License

MIT
