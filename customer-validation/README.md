# Customer Validation System

A portfolio-wide, evidence-led operating system for testing startup ideas and improving existing products.

**Applies to:** RouteMaster, SafarSaathi, Fufaji, AirDelivery, AirQR, Funds-for-Family, and future ventures.

## Start here
1. Open `WORKSPACE_PROMPT.md` in ChatGPT Work and use it as the project operating brief.
2. For a new idea or major feature, invoke `.agents/skills/customer-validation/SKILL.md`.
3. Create one validation workspace from `templates/validation-brief.md`.
4. Run the smallest ethical experiment capable of changing the decision.
5. Record evidence and the decision in an append-only validation log.

## Principles
- Customer behaviour outranks compliments and stated intent.
- Every finding is tagged as observed fact, customer quote, inference, hypothesis, or unknown.
- No invented interviews, customers, conversion metrics, competitor prices, or market sizes.
- Separate problem validation, solution usability, willingness-to-pay, and retention.
- Existing live products can be tested in parallel with safe product iteration; critical safety, reliability, legal, and security fixes are never blocked by a validation gate.
- No outreach, publication, scraping, payment collection, or production change without explicit authorization.
- India-first by default when geography is unspecified; verify current local payment, privacy, consumer, sector, and platform requirements for each test.

## Portfolio registry
See `portfolio-registry.md` for current venture hypotheses and customer segments. Treat these as starting context, not verified market facts.

## Files
- `../.agents/skills/customer-validation/SKILL.md` — core agent skill (root-level skill discovery path).
- `references/experiment-playbook.md` — experiment selection, metrics and decision rules.
- `templates/validation-brief.md` — one-page experiment brief.
- `templates/interview-guide.md` — non-leading discovery interview.
- `templates/validation-log.md` — evidence and decision record.
- `WORKSPACE_PROMPT.md` — instructions for ChatGPT Work.

## Versioning
This is a working methodology. Update it only when new evidence or a documented learning justifies a change. Do not silently rewrite previous experiment results.
