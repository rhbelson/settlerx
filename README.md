# ⚖️ SettleRx

Pharmaceutical patent settlement decision-support for legal teams. SettleRx helps in-house counsel and patent litigators evaluate whether to accept a settlement or continue litigating Paragraph IV / Hatch-Waxman cases.

## What It Does

SettleRx computes an expected-value comparison between litigation and settlement paths, drawing on patent strength analysis, 70+ historical settlement cases, market economics, and antitrust risk screening. It serves both brand-side (patent holder) and generic-side (challenger) users.

## How to Use

Activate by saying `settlerx` or by asking about settling vs. litigating a pharma patent case. Provide:

- **Required**: Drug name, patent number(s), parties, therapeutic area, annual revenue, litigation stage, jurisdiction, number of filers, proposed settlement terms, and which side you represent (brand or generic)
- **Optional**: Uploaded documents (validity memos, Markman orders, pleadings, expert reports)

## Workflow

| Step | What Happens |
|------|-------------|
| 1. Intake | Extracts and validates case parameters from your description and documents |
| 2. Patent Strength | Looks up actual patent claims, estimates win probability calibrated by patent type and litigation stage |
| 3. Case Benchmarking | Searches the corpus for 3–5 analogous historical settlements |
| 4. Economic Modeling | Side-by-side expected value comparison of litigation vs. settlement |
| 5. Antitrust Risk | Post-Actavis (2013) pay-for-delay screening (LOW / MODERATE / HIGH / CRITICAL) |
| 6. Recommendation | SETTLE / LITIGATE / SETTLE WITH CONDITIONS with full supporting analysis |

## Output

The final deliverable includes:

1. Recommendation with one-line rationale
2. Win probability estimate with basis
3. Expected value comparison (litigation vs. settlement)
4. Patent strength profile with claim language analysis
5. Analogous cases (3–5) with outcomes and lessons
6. Settlement terms assessment
7. Antitrust risk tier and concerns
8. Swing factors that could flip the recommendation
9. Action plan for the recommended path
10. Confidence level and caveats

## Key Principles

- Always produces a clear recommendation — no "it depends" without resolution
- Cites only verified cases from the built-in corpus (70+ settlements)
- Frames economics in structural terms (entry dates, % of patent life) — never specific dollar amounts
- Screens every settlement for antitrust risk under the post-Actavis framework
- Distinguishes brand-side vs. generic-side framing automatically

## Reference Data

The skill includes a curated corpus of 70+ historical pharmaceutical patent settlements covering compound, formulation, method-of-use, and polymorph patents across major therapeutic areas.

## Disclaimer

SettleRx provides analytical assessments based on historical precedent. It does not constitute legal advice.
