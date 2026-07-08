# MeridianHealth Insurance — Policy RAG Assistant

UT Austin AI/ML program — Week 4 MLS Exercise (Retrieval-Augmented Generation). A RAG-based policy intelligence system that lets insurance sales reps get accurate, source-grounded answers to live-call policy questions instead of guessing or putting customers on hold.

Live page: [vjra.us/meridianhealth.html](https://vjra.us/meridianhealth.html)

## Business Problem

MeridianHealth Insurance is a mid-sized health insurance carrier headquartered in Hartford, CT, licensed across 22 states, serving ~2.4M covered lives and booking ~$4.1B in earned premiums. It sells through 4,800 direct sales reps, 28,000 independent agents/brokers, and 14 employer-group partnerships across 47 active plan designs.

On a live sales call, reps get sharp, specific questions — waiting periods, deductible/copay structure, pre-existing condition coverage, exclusion status — and the answers are scattered across thousands of pages of brochures, terms & conditions, exclusion lists, and claim guides. New reps (~35% of the field force, 28–30% attrition) often don't know where to look. The back-office helpdesk absorbs 11,000–13,000 queries/month at 6–14 min each, and an estimated 18–22% of sales conversations stall at the question-handling stage — with wrong answers carrying real misrepresentation and compliance risk.

## Solution

A RAG-based policy intelligence system built entirely in n8n:

1. **Ingestion** — 4 policy PDFs are chunked (500 tokens, 50 overlap) and embedded (OpenAI, 512-dim) into a Pinecone vector index.
2. **Retrieval** — every rep question triggers a top-K=10 semantic search against the same index.
3. **Grounded answer generation** — GPT-4.1-mini answers using only the retrieved, source-tagged context, under a strict "no guessing → escalate" system prompt that proactively checks exclusions and terms on every coverage query.
4. **LLM-as-a-Judge evaluation** — GPT-4.1 scores every answer against the original query and retrieved chunks across 4 dimensions (relevance, groundedness, context precision, context recall), with a hard groundedness floor: any hallucination-risk score automatically fails the verdict.
5. **Audit trail** — every query, answer, score, and verdict is written to an `evaluation_results` data table.

## Knowledge Sources

| Tag | Document | Contains |
|---|---|---|
| `[BROCHURE]` | `Policy_brochure.pdf` | Plain-language product overview, eligibility, buying steps, renewals |
| `[TERMS]` | `Health_Insurance_Policy_Terms_and_Conditions.pdf` | Formal policy wording, waiting periods, claim conditions |
| `[EXCLUSIONS]` | `List_of_Standard_Claim_Exclusions.pdf` | Non-payable items, conditional-payable items, room-charge rules |
| `[CLAIM_GUIDE]` | `Health_Insurance_Claim_Guide.pdf` | Reimbursement/cashless claim process, document requirements |

## Results

Ran 5 course-provided benchmark test queries through the live workflow (`data/evaluation_results.xlsx`):

| # | Query Topic | Relevance | Groundedness | Ctx Precision | Ctx Recall | Verdict |
|---|---|---|---|---|---|---|
| 1 | Cashless claim timing (pre-auth vs. final settlement) | 5 | 5 | 5 | 5 | **PASS** |
| 2 | Domiciliary hospitalisation, asthma, oxygen mask/nebuliser | 5 | 5 | 4 | 5 | **PASS** |
| 3 | Newborn addition age + infant formula/baby wipes | 4 | 3 | 3 | 3 | **FAIL** |
| 4 | CPAP machine + arm sling after accidental injury | 4 | 4 | 4 | 4 | **PASS** |
| 5 | Pregnancy/childbirth + baby food/diapers/delivery kit | 5 | 3 | 2 | 3 | **FAIL** |

**Pass rate: 3/5 (60%)** · Average scores: relevance 4.6/5, groundedness 4.0/5, context precision 3.6/5, context recall 4.0/5 (overall avg 4.05/5).

### Key finding

Both failures are **compound questions** that bundle an eligibility/waiting-period sub-question with a consumables-exclusion sub-question in one query. The three single-topic procedural questions (claim timing, exclusion-only, device-only) all scored 4–5 across every dimension. The worst score (context precision 2/5, on the maternity query) shows retrieval pulling mostly noise when a query needs two distinct clause types satisfied at once; the newborn-age answer is even internally inconsistent ("91–180 days" vs. "Day 1 if newborn cover opted"), suggesting the top-K=10 single-pass retrieval never cleanly resolved to one specific figure. This is a classic multi-hop retrieval weakness, not a hallucination problem — the fix is decomposing compound queries into sub-retrievals rather than raising K on a single pass.

## Stack

n8n (no-code orchestration) · Pinecone (vector store) · OpenAI embeddings (512-dim) · GPT-4.1-mini (answer generation) · GPT-4.1 (LLM-as-a-Judge)

## Repo Structure

```
workflows/   VP_MeridianHealth_Data_Ingestion.json  — full n8n workflow (ingestion + chat + eval)
docs/        Business context + 4 source policy PDFs
data/        evaluation_results.xlsx — 5 test-query judge scores
```
