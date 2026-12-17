## Overview

A bronze medal in Google DeepMind's Gemma 4 Developer Agent Competition, a Kaggle Featured competition that ran from 23 Sep to 3 Dec 2026. The team placed 522nd of 7,142 teams.

## Problem

- Post-train an open model into an agent that navigates a codebase and drafts fixes for real software issues, offline, on consumer hardware.
- Base model: `gemma-4-31b-it-qat-w4a16-ct`. The submission is a declarative agent config, not free-form code.
- Scoring is binary per task: PASS or FAIL on about 120 hidden Python repository tasks, run one after another inside a 12-hour wall-clock budget.

## Approach

The bundles that rose did less. Starting from the competition's sample (an analyzer sub-agent, code-graph tools, adapters), the agent became a single flat agent with prose-only prompts, a hard tool-call budget and no graph tools. Every choice was read on a local copy of the grader's harness, and every score was labelled with where it came from; no gain smaller than the measured seed spread was claimed.

## Decisions

| Decision | Alternative | Why |
|---|---|---|
| One flat agent | Analyzer sub-agent | Two sub-agent bundles scored 0.08 and 0.10 on Kaggle against the flat agent's average of about 0.19 |
| No code-graph tools | The shipped graph tools | The graph has only call edges and many isolated nodes, so natural-language queries cannot resolve |
| Rejection-sampled LoRA, tested, not trusted | Ship the local winner | It solved 16 and 15 of 51 hard unseen-repo tasks against 11.3, but on Kaggle it first overran the 12-hour budget by re-submitting, and with a 36-turn cap scored 0.18, inside the flat agent's 0.17 to 0.22 |

## Evidence

| Claim | Value | Source |
|---|---|---|
| Result | Bronze medal, 522nd of 7,142 teams | Kaggle, final leaderboard |
| Field | 7,142 teams | Kaggle competition page |

## Limits

- The working repository is private, so there is no code link.
- The final rank is one hidden-set run; with binary tasks at this scale, nearby ranks are within noise.
