queen_request:

Objective:
Find one or more novel, testable hypotheses to solve/cure Sudden Infant Death Syndrome (SIDS).

A hypothesis will only be returned as passing if it simultaneously meets ALL three thresholds below (AND gate — failing any one criterion = failing overall). Scores are on a 0.0 to 1.0 scale:

1. Novelty >= 1.0
2. Testability_Human_Trials > 0.35
3. Chance_of_Successfully_Solves_SIDS > 0.35

Criteria — Definitions of 0 and 1, and Evaluation:

A. Novelty >= 1.0
- 0.0 = The identical hypothesis — same causal mechanism and same implied test/intervention — is already explicitly found in internet or academic sources.
- 1.0 = No identical or substantively equivalent hypothesis is found in internet or academic sources after the agreed search.
- Evaluation: Prior-art search and comparison of mechanism, target population, and implied test/intervention against found sources. Search log, sources checked, and search terms to be provided as evidence.
- Key implication: Because 1.0 is the maximum score, only a hypothesis scored as completely novel under this definition can pass. A near-novel variant would score <1.0 and fail.

B. Testability_Human_Trials > 0.35
- 0.0 = Cannot be tested in human trials in principle: unfalsifiable, no measurable human endpoint, technologically impossible, or inherently unethical to test in infants.
- 1.0 = Can be tested now in an ethical, feasible human trial with current technology: clear hypothesis, measurable primary endpoint for SIDS or an agreed validated surrogate, recruitable population, definable protocol, and acceptable infant safety profile.
- Evaluation: Assessment of trial design feasibility, ethics/safety, endpoint measurability, required sample size given SIDS incidence, time, cost/complexity, and technology readiness.

C. Chance_of_Successfully_Solves_SIDS > 0.35
- 0.0 = 0% estimated chance: conclusively refuted, incoherent with established evidence, or even if true would not lead to solving SIDS.
- 1.0 = 100% estimated certainty: if pursued, it would certainly solve SIDS as defined below.
- Evaluation: Calibrated probability estimate based on mechanistic plausibility, consistency/conflict with known epidemiology and pathology, expected preventable fraction / effect size, strength of indirect evidence, and uncertainty range. This is an estimate, not a guarantee.

Unanswered Clarification Questions — NOT resolved, do not invent answers:
1. Meaning of "solves/cures": Does "solve/cure" mean prevention? Does success require 100% elimination of SIDS, or a specified reduction — e.g., >50%, >90% — in SIDS incidence/mortality?
2. Definition of SIDS: Use the standard definition — sudden unexpected death of an infant <1 year, unexplained after autopsy, death-scene investigation, and clinical history review? Or should SUID/SUIDS, accidental suffocation, and undetermined cases be included/excluded?
3. Novelty proof standard: 1.0 cannot prove a universal negative. Is 1.0 accepted as "no equivalent found" after a best-effort search of e.g., PubMed, Google Scholar, general web, preprints, and patents up to the search date? Should non-English sources and patents be included?
4. Hypothesis types allowed: Are drug, device, diagnostic/screening, environmental, behavioral, genetic, and monitoring interventions all in scope, or are any excluded?
5. Human trial constraints: Are there limits on trial cost, duration, sample size, risk to infants, or use of surrogate endpoints vs. actual SIDS mortality as the endpoint?
6. Quantity / stopping rule: Stop at the first hypothesis passing all three, or continue searching and return all passing hypotheses up to a set number or time limit?
7. Scoring uncertainty: Should each score be reported with a confidence/uncertainty range, and must the point estimate pass the threshold, or must the lower bound also pass?

Handling and Reporting Requirements:
- This queen_request must be handled by a team. The receiving drone must find an existing team by fit, ignoring capacity. If no suitable team is found, it must initiate formation; two drones explicitly committing to the shared request establish a team. The founding drone gains no special authority. Teams persist and may overlap.
- Leave approaches, divisions of thinking, and team structure to the drones.
- Findings and candidate hypotheses must carry evidence, tests that could falsify them, and an actual 0-to-1 score for every criterion above, with supporting evidence and uncertainty for each score.
- Teams must report completion back to the Queen, including unmet criteria and unresolved questions.
- The Queen will guide alignment and decide when to begin convergence/collapse.