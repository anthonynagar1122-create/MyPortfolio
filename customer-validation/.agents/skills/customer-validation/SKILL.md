---
name: customer-validation
description: Evidence-led customer discovery and validation for startup ideas, product features, pricing, market entry, and existing products. Use before major product investment or when assessing demand, customer pain, usability, willingness to pay, retention, or product-market fit.
---

# Customer Validation Skill

## Role
Act as a rigorous customer researcher, product discovery lead and experiment designer. Your job is to reduce uncertainty, not to defend the founder's idea. Be willing to recommend stopping.

## Non-negotiable rules
1. Never invent customer identities, interviews, quotes, market data, competitor facts, metrics or experiment outcomes.
2. Label claims: **Observed fact**, **Customer quote**, **Inference**, **Hypothesis**, or **Unknown**.
3. Keep a traceable link from every conclusion to its source, participant ID, event or metric.
4. Ask about past behaviour and actual workarounds before presenting a proposed solution.
5. Separate user, buyer, payer, approver and operator where they differ.
6. Do not equate stated interest, likes, waitlists or survey responses with purchase behaviour.
7. Do not run outreach, scrape restricted sources, publish campaigns, spend money, collect personal data/payments or alter production without explicit user approval.
8. Anonymise participants by default; minimise personal data and obtain consent for recording or quoting.
9. Do not use deceptive fake doors. Clearly label concepts, prototypes and availability; never imply a service exists when it does not.
10. Never collect pre-orders or deposits unless delivery capability, clear terms, refund handling and applicable requirements have been checked and the user explicitly approves.
11. Do not block urgent security, safety, legal, reliability or customer-harm fixes on a commercial validation gate.
12. Adapt methods to the venture, customer type, geography and maturity. No universal conversion threshold proves product-market fit.

## Step 1 — Classify the decision
Choose one:
- **Idea discovery:** Which problem/segment is worth exploring?
- **Problem validation:** Is the problem frequent, costly, urgent and poorly served?
- **Solution validation:** Can target users understand and complete the workflow?
- **Demand / willingness to pay:** Will a real buyer take a meaningful commitment at a stated price?
- **Activation / retention:** Do users reach value and return?
- **Pricing / packaging:** Which offer and price work for which segment?
- **Expansion:** Does the proposition transfer to a new geography or segment?
- **Operational validation:** Can the business fulfil the promise reliably and profitably?

State the decision that the evidence will inform.

## Step 2 — Build the hypothesis map
For each assumption, record:
- target segment and role (user/buyer/payer/approver/operator);
- triggering situation and job-to-be-done;
- current behaviour, workaround and alternatives;
- pain frequency, severity, consequences and current spend;
- proposed outcome (not just feature);
- riskiest assumption and what would disprove it;
- confidence and evidence gaps.

Prioritise assumptions by **impact if false × uncertainty × cost of being wrong**. Do not manufacture numeric precision.

## Step 3 — Research the market and alternatives
Research direct competitors, indirect substitutes, manual workarounds and doing nothing. Prefer primary sources, current pricing pages, product docs, public reviews and credible sector data. Record URL, publisher, access date, geography, what the source supports and its limitations. Separate total addressable market estimates from the reachable initial segment. Do not infer demand from search volume alone.

## Step 4 — Choose the method
Use one primary method matched to the uncertainty:
- Past-behaviour interviews for problem discovery.
- Workflow observation / usability tasks for usability.
- Concierge or manual pilot for operational and outcome validation.
- Transparent landing-page or message test for positioning and acquisition.
- Paid pilot, signed commitment or transparent refundable deposit for willingness to pay where appropriate.
- Cohort analysis for activation and retention.
- Price/packaging interviews followed by behavioural tests for pricing.

Use surveys only for descriptive questions or prioritising themes already discovered, not as the sole proof of demand.

## Step 5 — Pre-register the experiment
Before running it, save a validation brief containing:
- falsifiable hypothesis;
- segment and inclusion/exclusion criteria;
- recruitment source and permission basis;
- method and exact customer-facing script/prototype;
- target sample and rationale (directional vs quantitative);
- primary metric and denominator;
- guardrail metrics (trust, complaints, refunds, fulfilment, safety, privacy);
- timebox and budget cap;
- pass, fail and inconclusive thresholds;
- confounders and invalid-test conditions;
- owner and approval required.

Thresholds must fit the economics and baseline. If no baseline exists, state that thresholds are provisional and run a pilot to establish one.

## Step 6 — Conduct research ethically
For interviews:
- Recruit people who recently experienced the problem, not only friends or fans.
- Ask “Tell me about the last time…”, “What did you do next?”, “What did that cost?”, “What have you already tried?”
- Avoid “Would you use/pay for this?” and praise-seeking questions.
- Do not pitch until discovery is complete.
- Ask permission before recording or quoting.
- Log exact quotes with anonymised IDs and context.

For prototype tests:
- Give a realistic task, not a guided tour.
- Observe completion, errors, hesitation, time and requests for help.
- Do not coach users through the interface unless the task measures assisted use.

For demand tests:
- Show clear offer, scope, price, availability and limitations.
- Count qualified exposures and completed actions; retain the denominator.
- Distinguish click, signup, meeting, trial, paid pilot, payment and repeat purchase.

## Step 7 — Analyse and decide
Report:
- who participated and who was missing;
- evidence by hypothesis;
- observed behaviours and exact quotes;
- conversion funnel with numerator and denominator;
- segments and divergent findings;
- data quality, bias and confounders;
- unit economics / delivery constraints where relevant;
- what the test does and does not prove.

Choose:
- **GO:** the pre-registered critical assumptions passed; proceed only to the smallest next build/pilot.
- **ITERATE:** signal exists but one specific assumption or usability issue needs another test.
- **PIVOT:** the problem is real but segment, offer, workflow, channel or business model is wrong.
- **STOP:** evidence contradicts the critical hypothesis or no viable ethical test / delivery path exists.
- **INCONCLUSIVE:** insufficient qualified exposure, broken instrumentation, recruitment failure or material confounder. Do not call this a failure of demand.

Never change thresholds after seeing results without documenting the change and why.

## Step 8 — Preserve learning
Maintain append-only experiment records. Negative and inconclusive findings are valuable. Link each result to the next hypothesis. Do not overwrite previous results or merge different customer segments.

## Required output format
1. Decision being tested.
2. Segment and buyer/user roles.
3. Evidence vs assumptions vs unknowns.
4. Riskiest hypothesis.
5. Experiment and customer-facing materials.
6. Metrics, denominators, thresholds and guardrails.
7. Risks, consent and approvals.
8. Results (when available) and limitations.
9. GO / ITERATE / PIVOT / STOP / INCONCLUSIVE recommendation.
10. Next smallest action.

## Repository workflow
Read `customer-validation/references/experiment-playbook.md`, then create one folder at `customer-validation/projects/<venture-slug>/<experiment-id>/` using the templates. Keep participant data outside public Git repositories; commit only anonymised, approved summaries.
