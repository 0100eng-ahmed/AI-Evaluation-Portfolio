# AI Evaluation Methodology

This document explains a practical, evidence-based workflow for reviewing AI-generated outputs. It is a portfolio methodology, not a claim that every client or platform uses the same rubric.

## 1. Parse the task
Before reading the response, extract:
- User intent and requested outcome.
- Explicit constraints, exclusions, and safety requirements.
- Required language, dialect, tone, and audience.
- Required format, length, and structure.
- Any source material or reference that the response must follow.

Rewrite compound requests as a checklist of independently verifiable requirements.

## 2. Inspect the output
Read the response in context. Check:
- Whether it answers the actual request.
- Whether all required parts are present.
- Whether important details are accurate and internally consistent.
- Whether claims are supported by the supplied context or reliable evidence.
- Whether the tone, language, and format fit the audience.
- Whether safety boundaries and privacy requirements are respected.

Do not treat confidence, verbosity, or polished writing as proof of correctness.

## 3. Identify and classify issues
Use clear, evidence-based labels. Examples:
- Instruction-following failure.
- Factual error or unsupported claim.
- Omission or incomplete answer.
- Irrelevance or unnecessary content.
- Ambiguous or confusing explanation.
- Language, grammar, or localization issue.
- Formatting or schema violation.
- Safety or privacy concern.

For each issue, quote only the minimum evidence needed, describe the violated requirement, and explain its user impact.

## 4. Apply the rubric
Score each relevant dimension independently. Use the task's official rubric when one is provided; never replace platform instructions with a personal rubric. The companion rubric in this repository is a general demonstration framework.

If the task asks for pairwise ranking, compare responses on the same criteria and identify the decisive differences. Avoid preferring a longer answer simply because it contains more words.

## 5. Write a useful justification
A strong review note contains:
1. Decision or rating.
2. The requirement that matters.
3. Specific evidence from the response.
4. Why the evidence affects quality.
5. A concise improvement direction.

## 6. Calibrate and check consistency
- Re-read the task before finalizing.
- Check whether similar cases would receive the same judgment.
- Separate objective defects from subjective preferences.
- Flag uncertainty rather than inventing missing context.
- Follow escalation rules when the guidelines do not resolve an edge case.

## Arabic language evaluation
For Egyptian Arabic and Modern Standard Arabic, review:
- Meaning preservation and semantic accuracy.
- Naturalness for the requested dialect and audience.
- Grammar, spelling, morphology, and syntax.
- Register, politeness, tone, and cultural/contextual fit.
- Unnecessary code-switching or unnatural literal translation.

Egyptian Arabic and Modern Standard Arabic are different language varieties. A response should be judged against the variety requested by the prompt, not against an assumed universal preference.

## Visual and multimodal evaluation
Translate the prompt into observable criteria such as subject identity, object count, composition, setting, text, color, camera angle, and exclusions. Distinguish prompt adherence from aesthetic preference. Record only defects that are visible and relevant to the stated requirements.

## Reviewer checklist
- [ ] I identified the user's intent and hard constraints.
- [ ] I used the task's supplied guidelines where available.
- [ ] My judgment is supported by concrete evidence.
- [ ] I separated factual issues from style preferences.
- [ ] I considered language, context, and safety.
- [ ] My feedback explains what to improve.
- [ ] I did not add unsupported claims or assumptions.
