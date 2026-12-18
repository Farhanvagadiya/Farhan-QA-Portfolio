# AI Stylist – Independent QA Sample Project

## Objective
Show how to test an AI-powered fashion styling assistant without automation. This is an independent sample concept inspired by common AI stylist capabilities; it is not Harrir's product documentation or internal test material.

## Key quality dimensions
1. Functional correctness – input submission, loading, errors, and response display.
2. Relevance – recommendations align with the user's stated occasion, style, and constraints.
3. Consistency – similar inputs produce reasonably consistent outputs where expected; variation is documented where generative behavior is intentional.
4. Constraint adherence – budget, weather, dress code, size, and excluded items are respected.
5. Robustness – incomplete, ambiguous, unsupported, or unusually long prompts are handled gracefully.
6. Safety and privacy – the assistant avoids inappropriate inferences and does not expose another user's data.
7. Transparency – limitations and uncertainty are communicated clearly.

## Artifacts
- `ai-test-cases.csv`
- `ai-validation-checklist.md`
- `sample-bug-reports.md`

## Manual execution method
Use a permitted AI demo or your own test application. Keep the model/version, prompt, date, environment, and full response with each test record. Avoid uploading personal or sensitive information.

## Evaluation note
AI outputs can vary. Define acceptance criteria before execution and assess relevance, constraint compliance, and harmful or misleading content rather than requiring identical wording.
