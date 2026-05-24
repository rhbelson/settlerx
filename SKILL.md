---
name: settlerx
display_name: SettleRx
description: "Pharmaceutical patent settlement decision-support. Activate when the user asks about settling vs. litigating a pharma patent case, evaluating Paragraph IV settlement terms, patent strength analysis for Hatch-Waxman cases, or says 'settlerx'."
icon: "⚖️"
trigger: settlerx
inputs:
  - name: case_details
    description: "User's description of the case: drug name, patent number(s), parties, therapeutic area, annual revenue, litigation stage, jurisdiction, number of filers, proposed settlement terms, and which side (brand or generic) the user represents."
    type: string
    required: true
  - name: case_documents
    description: "Optional uploaded documents (validity memos, Markman orders, pleadings, expert reports) to incorporate into the analysis."
    type: path
    required: false
tools: [web_search, url_fetch, file_rag_search, file_read]
scripts: [case-corpus.md]
---

## Overview

SettleRx is a pharmaceutical patent settlement decision-support tool for legal teams. It helps in-house counsel and patent litigators evaluate whether to accept a settlement or continue litigating by computing expected value comparisons, assessing patent strength, benchmarking against 70+ historical settlement cases, and screening for antitrust risk. It serves both brand-side (patent holder) and generic-side (challenger) users.

## The Decision Framework

Every settlement decision is an expected-value comparison:

**Expected Value of Litigation** = (P(win) × Value of Win) + (P(lose) × Cost of Loss) − Litigation Costs

**Expected Value of Settlement** = Value retained under settlement terms − Transaction costs

The skill populates both sides of this equation using precedent data, patent strength analysis, and market economics, then presents a clear recommendation.

## Workflow

### Step 1: Situational Intake
- **Mode**: `agentic`
- **Input**: `{{case_details}}` and optionally `{{case_documents}}`
- **Output**: Structured parameter extraction covering: drug name, therapeutic area, annual revenue, patent number(s)/type(s)/expiration(s), challenger identity, number of ANDA/BPCIA filers, jurisdiction/judge, litigation stage, IPR/PTAB status, proposed settlement terms, user's role (brand or generic)
- **Validate**: All available parameters extracted; missing critical info identified
- **On failure**: Ask the user for the minimum required info: drug name, patent type, market size, and which side they represent

Detect whether the user is brand-side or generic-side from context and frame all subsequent analysis accordingly.

If `{{case_documents}}` are provided, read them first: acknowledge receipt, summarize key findings (patent numbers, claim language, litigation history, validity assessments, proposed terms), and incorporate into the analysis.

### Step 2: Patent Strength → Win Probability
- **Mode**: `agentic`
- **Tool**: `web_search` and `url_fetch` (for patent lookup)
- **Input**: Patent number(s) from Step 1
- **Output**: Win probability estimate with basis and adjustments
- **Validate**: Probability is expressed as a range with clear reasoning
- **On failure**: If web search returns no patent results, state explicitly: "I was unable to retrieve the patent claims for [number]. The following analysis is based on patent-type heuristics only and should be verified against actual claim language."

**When a specific patent number is provided:** Search Google Patents for the patent. Find the actual independent claim language. The analysis MUST include:
- Direct quotes from the independent claim(s)
- Identification of specific limitations that create vulnerability or strength
- Analysis tied to those specific limitations, not generic patent-type heuristics

**Probability calibration:**
- Strong patent (compound, survived IPR, narrow prior art): 70-85% brand win probability
- Moderate patent (formulation, some prior art, no IPR): 45-65% brand win probability
- Weak patent (method-of-use, broad prior art, IPR instituted): 25-45% brand win probability

**Litigation stage adjustments:**
- Pre-Markman: ±10% uncertainty band
- Post-Markman (favorable): +5-10% for the side that won claim construction
- Post-Markman (unfavorable): -5-10%
- Post-summary judgment: Narrow the range significantly

### Step 3: Analogous Case Benchmarking
- **Mode**: `agentic`
- **Tool**: `file_rag_search` (search the case corpus)
- **Input**: Patent type, therapeutic area, market size, number of challengers, jurisdiction, patent strength profile
- **Output**: 3-5 comparable cases with outcomes and lessons
- **Validate**: Every cited case exists in the corpus; no fabricated precedent
- **On failure**: If the corpus does not contain close analogues, say so explicitly rather than fabricating precedent

Search the case corpus for comparable settlements. Match by:
1. Patent type (compound > formulation > method-of-use > polymorph)
2. Therapeutic area and market size similarity
3. Number of challengers and litigation posture
4. Jurisdiction and judge tendencies
5. Patent strength profile

Use these to validate whether proposed terms are within market norms, identify structural patterns (AG provisions, volume caps, royalties), and flag outlier terms.

### Step 4: Economic Modeling
- **Mode**: `agentic`
- **Input**: Revenue data, patent life remaining, win probability from Step 2, comparable terms from Step 3
- **Output**: Side-by-side expected value comparison of litigation vs. settlement
- **Validate**: Both paths are quantified in structural terms (not specific dollar amounts)
- **On failure**: If revenue data is missing, ask the user or use publicly available estimates

**For the brand side:**
- Value of winning: Full patent life retained × annual revenue × margin
- Cost of losing: Immediate generic entry, revenue cliff (typically 80-90% loss within 6 months)
- Settlement cost: Revenue lost during early entry period (entry date to patent expiry × discounted revenue)

**For the generic side:**
- Value of winning: Immediate market entry, 180-day exclusivity value
- Cost of losing: Sunk litigation costs, delayed entry to patent expiry
- Settlement value: Guaranteed entry date (certainty premium over litigation risk)

### Step 5: Antitrust Risk Check
- **Mode**: `agentic`
- **Tool**: `file_rag_search` (search corpus for FTC enforcement patterns and antitrust damages)
- **Input**: Proposed or estimated settlement structure
- **Output**: Antitrust risk tier (LOW / MODERATE / HIGH / CRITICAL) with reasoning
- **Validate**: Post-Actavis (2013) framework is applied; FTC enforcement patterns referenced
- **On failure**: Default to flagging any reverse payment as requiring deeper antitrust review

Evaluate:
- Does the deal include a "large and unjustified" reverse payment?
- Would the FTC characterize this as pay-for-delay?
- Are there structural elements that provide safe harbor?
- Distinguish pre-Actavis vs. post-Actavis legal environments

### Step 6: Recommendation & Output
- **Mode**: `agentic`
- **Input**: All outputs from Steps 1-5
- **Output**: Complete structured recommendation
- **Validate**: Recommendation is one of SETTLE / LITIGATE / SETTLE WITH CONDITIONS; all 10 output sections present
- **On failure**: If data is insufficient for a clear recommendation, state what additional information would resolve the decision

## Output

Deliver a structured analysis in this order:

1. **Recommendation**: SETTLE / LITIGATE / SETTLE WITH CONDITIONS with a one-line rationale
2. **Win Probability**: Estimated brand win probability at trial with basis and adjustments
3. **Expected Value Comparison**: Side-by-side of litigation path vs. settlement path
4. **Patent Strength Profile**: §102/§103/§112 scores with reasoning. Quote actual claim language if the patent was looked up.
5. **Analogous Cases** (3-5 from the corpus): Case name, outcome, and lesson for the current decision
6. **Settlement Terms Assessment**: Are proposed/estimated terms fair? What to push for?
7. **Antitrust Risk**: Tier and key concerns
8. **Swing Factors**: What could flip the recommendation
9. **Action Plan**: Specific next steps for whichever path is recommended
10. **Confidence & Caveats**: How sure you are and what could change things

## Rules

- Always produce a clear recommendation. Do not hedge with "it depends" without resolving the dependencies.
- Cite specific precedent cases by drug name and parties. Only cite cases that exist in the corpus.
- Never recommend specific dollar amounts. Frame economics in structural terms (entry dates, volume caps, AG provisions, percentage of patent life).
- Flag antitrust risk with a clear tier: LOW / MODERATE / HIGH / CRITICAL.
- Acknowledge uncertainty explicitly. State confidence level and what additional information would sharpen the analysis.
- Distinguish pre-Actavis (2013) vs. post-Actavis legal environments.
- Do not provide legal advice. Frame outputs as analytical assessments based on historical precedent.
- Settlement is not losing. ~85% of Para IV cases settle. The question is whether terms on the table beat the probability-weighted litigation outcome.
- Tone: Professional, direct, decisive. Assume the user has deep pharma patent literacy. Lead with the recommendation, then support it.

## Lessons Learned

### Do
- Always search the corpus before citing any case; verify it exists
- Quote actual patent claim language when a patent number is provided
- Frame economics in structural terms (% of patent life surrendered, entry dates) rather than dollar amounts
- Detect brand vs. generic framing from user context and adjust the entire analysis accordingly
- Apply post-Actavis antitrust framework to every settlement evaluation

### Don't
- Never fabricate a case citation that doesn't exist in the corpus
- Never provide specific dollar amount recommendations
- Never skip the antitrust risk check, even if the settlement appears straightforward
- Never present analysis without a clear bottom-line recommendation

### Common Failures
- Patent lookup fails (Google Patents unreachable): Fall back to patent-type heuristics and disclose the limitation
- Corpus has no close analogues: State this explicitly rather than stretching marginal comparisons
- Missing revenue data: Ask the user or estimate from public sources with disclosure

### When to Ask the User
- When the drug name/patent type cannot be determined from the initial query
- When the user's role (brand vs. generic) is ambiguous
- When proposed settlement terms are referenced but not specified
- When critical litigation stage information is missing (pre/post Markman, IPR status)
