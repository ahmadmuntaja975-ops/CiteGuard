# CiteGuard

**Claim-level citation grounding & hallucination auditor for RAG answers.**

CiteGuard builds directly on [DocuMind-Ai](https://github.com/ahmadmuntaja975-ops/DocuMind-Ai) and [RAG-Insight](https://github.com/ahmadmuntaja975-ops/RAG-Insight) by auditing *every individual claim* in an AI-generated answer against its cited source passages—zero external dependencies, pure Python 3.9+ stdlib, plus an offline interactive HTML dashboard.

## What It Checks

- **Claim splitting:** Breaks multi-sentence answers into atomic claims while preserving inline citation tags like `[P1]`, `[P2]`.
- **Citation validity:** Flags unknown or missing citation IDs.
- **Support scoring:** Computes content-token overlap against cited (or closest available) passages.
- **Ungrounded numbers:** Detects fabricated or mismatched numeric figures (`75` vs `50`, `0.45` vs `0.20`).
- **Verbatim quotes:** Flags quoted spans that do not appear verbatim in the cited passage.
- **Negation / contradiction checks:** Catches polarity flips between claim and passage (`does require` vs `does not require`).
- **Abstention handling:** Scores expected abstentions separately from unsupported answers.

## Quick Start

```bash
python3 citeguard.py --input sample_cases.json --json-out audit_report.json --html-out index.html
```

Run the test suite:

```bash
python3 -m unittest test_citeguard.py
```

Open `index.html` directly in any browser (works offline with no server required) to filter cases by `PASS`, `REVIEW`, and `FAIL`.

## Files

| File | Purpose |
|---|---|
| `citeguard.py` | Core auditor, CLI runner, JSON + HTML report generator |
| `sample_cases.json` | 6 curated RAG test cases covering supported claims, numeric hallucinations, contradictions, unverified quotes, and abstention |
| `test_citeguard.py` | Unit tests covering claim splitting, grounding, contradiction, numeric accuracy, and abstention |
| `audit_report.json` | Generated audit output from running `citeguard.py` |
| `index.html` | Self-contained offline interactive audit dashboard |
