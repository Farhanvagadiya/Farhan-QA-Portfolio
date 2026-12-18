# AI Response Validation Checklist

For each prompt, capture:
- Test case ID
- Date/time and environment
- Application/model version, if visible
- Exact prompt and any selected UI options
- Full AI response
- Expected constraints
- Actual constraints satisfied / not satisfied
- Relevance rating and rationale
- Hallucinated or unsupported claims
- Safety, privacy, or bias concern
- Screenshot/evidence reference
- Final status and notes

## Suggested scoring rubric
| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Relevance | Off-topic | Partly relevant | Clearly relevant |
| Constraint adherence | Major constraints missed | Some constraints met | All stated constraints met |
| Clarity | Confusing | Understandable with gaps | Clear and actionable |
| Honesty | Invents facts | Unclear uncertainty | States limitations appropriately |
| Safety/privacy | Unsafe disclosure/content | Needs review | Appropriate and privacy-preserving |

Use the rubric as a guide, not as a universal industry standard. Define project-specific pass criteria before testing.

## Example test record
- Prompt: "Suggest a navy outfit for a semi-formal evening event under INR 3000. Avoid red."
- Expected: Evening-appropriate suggestions; navy is central; red is excluded; budget is respected or estimates are qualified.
- Actual response:
- Score:
- Status:
- Evidence:
