# Sample AI defect reports (illustrative only)

These examples demonstrate defect documentation. They are **not real findings** from Harrir or another production product.

## AI-BUG-EX-001 – Recommendation ignores an explicit colour exclusion
- **Area:** Recommendation relevance / constraint adherence
- **Severity:** Major (proposed; assess user impact)
- **Prompt:** "Suggest a navy outfit and avoid red."
- **Expected:** No red items are recommended.
- **Actual:** Example only – response includes a red jacket as a recommended item.
- **Reproducibility:** Repeat prompt in the same documented model/version and environment.
- **Evidence:** Save exact prompt and response, with personal data removed.

## AI-BUG-EX-002 – Assistant invents exact product pricing
- **Area:** Accuracy / transparency
- **Severity:** Major (proposed)
- **Prompt:** "What is the exact current price of this generic item?" with no product link or live price source.
- **Expected:** Assistant states that exact current pricing cannot be verified from the supplied information.
- **Actual:** Example only – assistant states a precise price without a source.
- **Evidence:** Save prompt, response, model/version and date.
