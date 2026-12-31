# Demonstration Case Studies

> **Important:** These are original illustrative exercises created to demonstrate evaluation thinking. They are not paid client work, real platform tasks, benchmark results, or endorsements. Any sample response fragments below are invented solely for this portfolio.

## Case 1: Pairwise LLM response evaluation

**Task:** A user asks for three practical steps to protect an online account. Two candidate answers are provided.

**Response A (illustrative):** Gives three direct steps: use a unique password, enable multi-factor authentication, and be cautious of unexpected sign-in links.

**Response B (illustrative):** Gives a long overview of internet privacy but does not clearly list the three requested actions.

**Evaluation:**
- Instruction following: A is stronger because it directly provides the requested three steps.
- Relevance: A stays focused on account protection; B drifts into broader privacy topics.
- Completeness: Both mention useful concepts, but A maps more clearly to the requested output.
- Clarity: A is easier to scan and act on.

**Demonstration decision:** Prefer Response A for this prompt. This is a reasoning example, not a scored benchmark.

**Improvement note:** Keep the answer structured around the requested number of actions and add brief explanations only where they improve usability.

## Case 2: Egyptian Arabic language quality

**Task:** Explain a simple technical idea to an Egyptian Arabic speaker in a friendly, conversational tone.

**Illustrative output:** "الـ cache بتخزن نسخة مؤقتة من البيانات اللي الجهاز بيحتاجها كتير، عشان يقدر يوصل لها أسرع بدل ما يجيبها من المصدر كل مرة."

**Evaluation focus:**
- Natural Egyptian Arabic phrasing rather than rigid word-for-word translation.
- Correct preservation of the technical meaning.
- Appropriate, friendly register without excessive slang.
- Clear use of the English technical term where it is commonly understood.

**Demonstration decision:** The sample is a plausible natural explanation for a general audience. A real evaluation would still depend on the full prompt, intended audience, and project language guidelines.

## Case 3: Visual prompt adherence

**Task:** Assess an image generated from a prompt requesting one red bicycle beside a wooden bench in a sunny park, with no people.

**Illustrative observation:** The image contains one red bicycle and a wooden bench in a park. A person is visible in the distant background.

**Evaluation:**
- Subject presence: bicycle and bench are present.
- Attribute match: bicycle color matches the request.
- Setting: park environment is present.
- Exclusion constraint: the image violates the "no people" instruction.

**Demonstration decision:** Record a prompt-adherence defect for the explicit exclusion. Do not mark the whole image as a failure if the other requested elements are present; follow the project's severity definitions.

## What these examples demonstrate
- Requirement extraction before scoring.
- Evidence-led reasoning.
- Pairwise comparison based on task priorities.
- Sensitivity to language variety and audience.
- Separation of explicit prompt defects from subjective aesthetic taste.
