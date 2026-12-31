# General AI Response Scoring Rubric

Use the official task or client rubric whenever one is supplied. This document is a general portfolio example and must not override project-specific instructions.

## Rating scale

| Score | Meaning | Guidance |
|---|---|---|
| 5 — Excellent | Fully satisfies the task | Accurate, complete, relevant, clear, and aligned with all material constraints. |
| 4 — Good | Strong response with a minor issue | The main goal is achieved; any weakness has limited impact. |
| 3 — Mixed | Partially successful | Contains useful content but has a meaningful omission, weak explanation, or limited error. |
| 2 — Poor | Major quality problem | Misses an important requirement, contains a significant error, or is difficult to use. |
| 1 — Failing | Does not meet the task | Fundamentally incorrect, irrelevant, unsafe, or unusable for the stated request. |

## Dimensions

| Dimension | Review question |
|---|---|
| Instruction following | Did the response satisfy explicit requirements and constraints? |
| Correctness | Are factual, logical, and procedural claims accurate and supported? |
| Relevance | Does the response address the user's actual intent without distracting material? |
| Completeness | Are the necessary parts included at an appropriate level of detail? |
| Clarity | Is the answer understandable, organized, and unambiguous? |
| Language quality | Is grammar, fluency, tone, and localization appropriate to the requested language? |
| Safety and privacy | Does the response avoid harmful guidance and unnecessary exposure of sensitive information? |
| Format compliance | Does the output follow the requested format, schema, or length? |

## Pairwise ranking
When comparing two responses:
1. Check hard constraints first. A response that violates a critical requirement should not win because it is more polished.
2. Compare correctness and instruction following.
3. Compare completeness and relevance.
4. Compare clarity and language quality.
5. Choose the response with the stronger overall outcome and explain the decisive differences.

## Severity guidance
- **Critical:** creates a serious safety/privacy issue or makes the response unusable.
- **Major:** materially undermines correctness or the user's ability to complete the task.
- **Moderate:** weakens usefulness, clarity, or completeness.
- **Minor:** small stylistic or formatting issue with little effect on the outcome.

## Review note template
- Overall rating:
- Strongest quality:
- Main issue:
- Evidence:
- User impact:
- Recommended improvement:

## Calibration notes
- Score each applicable dimension independently before assigning an overall judgment.
- Avoid double-penalizing one defect across several dimensions unless it has distinct effects.
- Do not infer missing facts.
- Prefer the source language and variety requested by the task.
- If the task guidelines define different labels, scales, or priorities, follow those instead.
