## Overview

ActionProof finished at Rank 18 in Track 3 (Agentic Fine-tuning) of the Lexsi AI Safety and Alignment Hackathon 2026, run with Cohere Labs and Hugging Face. It is a benchmark of ambiguous writes and a trained 3.35B Cohere agent that has to tell committed, missing, partial and ambiguous outcomes apart before it reports, plus a paper on why GRPO mislearns costly verification.

## Problem

- A payment tool can answer ok to a payment that never happened, or time out on one that did.
- An agent that trusts the reply reports success the state does not support.
- Everything runs in a procurement simulator; nothing touches a real payment system. A deterministic verifier scores the simulator's final state and checks the agent's report against it.

## Approach

Recovery demonstrations first, then GRPO. The agent learns to read a write back, then complete, repair, retry or hand off. The paper asks why GRPO alone fails here: when every rollout in a group shares one hidden world, group-local reward standardisation removes the stakes of that world, so a costly check follows a vote of signs, not the value of checking.

## Evidence

| Claim | Value | Source |
|---|---|---|
| Result | Rank 18, Track 3 Agentic Fine-tuning | Lexsi certificate, 1 Dec 2026 |
| Training | verified completion 0.513 → 0.819 (recovery SFT, then GRPO) | Registered P1, README |
| Trusting the reply | false completion 0.864; trained agent 0.121 | Locked TXN test, 440 tasks |
| Theory | predicts GRPO's decision in 721 of 721 cells, 731 held-out problems | Registered testbed |

## Limits

- A hand-written reconciliation script still beats every learned agent, with or without the gate.
- The benchmark is weaker than designed: a read-free same-key double send reaches 308 of 440 verified completions.
- Generalisation to renamed tools was poor, and blind retries could exploit the task design.
- This is recovery in a simulator, not a new RL optimiser and not a claim of safety.

## Thanks

Lexsi Labs, for organising the hackathon and the $200 in Hugging Face credits.

## Links

- Repository: https://github.com/atharvgaur1845/actionproof-v2
- Demo: https://huggingface.co/spaces/atharvgaur18/actionproof
- Interactive explainer: https://huggingface.co/spaces/atharvgaur18/actionproof-hidden-world
