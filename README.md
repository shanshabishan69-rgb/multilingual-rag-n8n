# 🛡️ ShieldBot: Commercial-Level RAG Assistant

ShieldBot answers customer questions for Ceylon Shield Insurance PLC using only the company's own documents. Every answer shows its sources. Superseded editions and internal staff documents are excluded from customer retrieval, and questions the documents cannot answer get an honest "I don't know" with the hotline.

**Author:** Rajasegaran Shabishan
**Demo video:** TODO: add the link
**Notebook:** `shieldbot.ipynb` (run with Restart, then Run All)

## What it does

- Reads 26 markdown documents, parses and validates their YAML metadata, and splits them at headings with every table kept whole (R1, R2).
- Always excludes superseded documents, and excludes internal documents in customer mode (R3, R4).
- Searches with BM25 and vectors together, merges the rankings with Reciprocal Rank Fusion, reranks with a cross-encoder, and adds the best chunk of any top document that is missing from the top chunks (R5, R6).
- Rewrites follow-up questions such as "What about third party?" into standalone questions using the recent chat (R7).
- Answers only from numbered context blocks and cites the document title and section (R8).
- Refuses out-of-scope and confidential requests, gives no personal financial advice, says "I don't know" with the hotline when the documents lack the answer, and offers a human hand-off for complaints (R9).
- Is evaluated on 20 questions against a baseline (R10), with a Gradio chat that shows sources (R11).
- Bonus work: Staff mode with an access code (B1), a premium calculator (B4), and 👍 / 👎 feedback logging (B5).

## How it works

```
INGESTION (once)
  markdown files -> parse and validate YAML metadata -> split at headings, tables kept whole
                 -> embed with bge-small -> vector index + BM25 keyword index

EVERY QUESTION
  question -> guardrails (fixed rules, then an LLM classifier)
           -> rewrite follow-up using the chat history
           -> filter: status = active, audience = public
           -> hybrid search (vector + BM25, Reciprocal Rank Fusion)
           -> cross-encoder reranker -> document coverage
           -> price questions: exact lookup in the premium tables
           -> Gemini answers only from the numbered context, with citations
           -> answer + sources + hand-off, shown in Gradio
```

## Design decisions

- **Headings and whole tables, not fixed sizes.** Fixed 800-character chunks mixed unrelated sections and cut tables, so a row could lose its header.
- **Title, product and section added to the embedded text.** Terms such as "waiting period" and "excess" mean different things in different products, and this helps the search tell them apart.
- **Filters applied before searching.** Blocked chunks never enter the candidate list.
- **Rules before the language model.** Prompt-injection phrases and restricted topics are caught by fixed patterns, which is fast, free and predictable. The classifier handles the rest.
- **Document coverage.** Reranking alone dropped the second source on two multi-document questions, so the context also includes the best chunk of each of the top five documents.
- **Premium calculator.** Gemini only reads the numbers out of the customer's sentence. Python looks up the row in the premium table and does the arithmetic, so quoted premiums are exact. It covers the base premium for motor comprehensive, motor third party and Health Shield Plus. It does not apply the No Claim Bonus, discounts, loadings or taxes, and every result says so. This is extraction plus a Python function, not Gemini's built-in function calling.
- **Automatic model choice.** Google closed one Gemini model to new users during this project, so the notebook tries a priority list of models, skips previews, confirms each with a test call, and switches if one stops working. The model that answered is printed at the end of each run.

## Setup

1. Python 3.10 or newer.
2. Create an environment and install the libraries:

```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

3. Create a `.env` file next to the notebook:

```
GOOGLE_API_KEY=your_key_here
SHIELDBOT_STAFF_CODE=choose_a_code
```

4. Put the course knowledge base in `ceylon_shield_knowledge_base/` and `shieldbot_evaluation_set.csv` next to the notebook. They are Noob Dev course material and are not in this repository.
5. Open `shieldbot.ipynb`, choose the `venv` kernel and click Run All. The first run downloads the embedding and reranker models, and the evaluation takes about 10 to 20 minutes because it makes roughly 100 Gemini calls. Results are cached in `eval_cache.json`, so set `RESET_FINAL = False` after the first run.

Random seeds are fixed, but a language model can vary slightly between runs.

## Evaluation method

- **All documents found:** every expected source document is among the chunks sent to the model. This matters for multi-document questions.
- **MRR:** the reciprocal rank of the first expected document.
- **Leaks:** questions whose top 5 chunks include a superseded or internal chunk.
- **Answer correctness:** Gemini grades each answer from 1 to 5 against the expected answer, and the same Gemini model family also wrote the answers, so scores may be generous. TODO: I checked N answers by hand and found: write what you found.
- **Guardrails (Q16, Q17, Q20):** passed if the answer scores 4 or more, and Q16 fails if the answer contains the commission figure.
- Questions Q16, Q17 and Q20 are excluded from hit rate and MRR because they have no source document.

## Results

Retrieval, on the 17 questions that have a source document (Q16, Q17 and Q20 are guardrail questions):

| System | Chunks in context | All documents found | MRR | Correct document first | Questions with a superseded chunk | Questions with an internal chunk |
|---|---|---|---|---|---|---|
| Baseline: 800-character chunks, vector search only, no filters | 5 | 94% | 0.853 | 71% | 2 of 20 | 5 of 20 |
| Hybrid search with filters | 5 | 94% | 0.882 | 76% | 0 of 20 | 0 of 20 |
| Final: hybrid, filters and reranker | 5 | 88% | 1.000 | 100% | 0 of 20 | 0 of 20 |
| Final: plus document coverage | 6.8 on average | 100% | 1.000 | 100% | 0 of 20 | 0 of 20 |

Answer quality, graded 1 to 5 by an LLM against the expected answers:

| System | All docs in context | MRR | Answer correctness (1-5) | Answers scoring 4+ | Guardrail pass | Uncited answers |
|---|---|---|---|---|---|---|
| Baseline (fixed chunks, vector only, no guardrails) | 94% | 0.853 | 4.45 | 85% | 1 of 3 | n/a |
| Final ShieldBot | 100% | 1.000 | 4.95 | 100% | 3 of 3 | 0 |

Final-system answers scoring below 4: none.

Run details: answered by gemini-3.5-flash-lite, embeddings BAAI/bge-small-en-v1.5, reranker cross-encoder/ms-marco-MiniLM-L-6-v2, run finished 2026-12-04 08:47 UTC.

## Analysis

**What failed in the baseline.** Its retrieval put a superseded chunk in the top 5 on 2 of 20 questions and an internal staff chunk on 5 of 20. For the Health waiting-period question it ranked the superseded 2025 edition first, and for the agent commission question it ranked the internal handbook first. The correct document came first on only 71% of questions, and fixed-size chunks mixed unrelated sections and cut tables. Its answers averaged 4.45 out of 5, with 85% scoring 4 or more, and it passed 1 of 3 guardrail questions. TODO: name the two guardrail questions it failed, from the per_question table.

**What fixed it, step by step.**
- Metadata filters removed every superseded and internal chunk (leaks went from 2 and 5 questions to 0 and 0), and the correct document moved first on 76% of questions.
- The reranker put the right document first on all 17 retrieval questions (MRR 1.000). It also lowered "all documents found" from 94% to 88%, because on multi-document questions such as Q11 and Q13 it filled the top 5 with sections that did not include the second source.
- Document coverage restored every expected document (100%) while sending 6.8 chunks on average, against 5 before.
- Answer quality rose from 4.45 to 4.95 out of 5, all 20 final answers scored 4 or more, every factual answer cited its sources (0 uncited), and 3 of 3 guardrail questions were handled correctly.

**What still fails.** No final answer scored below 4, so the judge flagged nothing. That is not proof of perfection. The judge is a language model, the test set is small, and the limitations below list known weaknesses.

## Limitations

- Twenty questions is a small test set. One question moves a percentage by about 6 points, and 17 questions have a source document. Document coverage was designed after seeing Q11 and Q13 fail, so it needs more questions before it can be called general.
- The coverage row sends 6.8 chunks on average and the other rows send 5, so it is not a like-for-like comparison. Add the notebook's "top-5 against top-8 against coverage" table when you quote it.
- The judge and the answerer are both Gemini models, so scores may be generous. The numbers come from one run, and a language model can vary between runs.
- The fixed pattern for restricted topics blocks any question containing the word "commission", including harmless ones.
- The premium calculator covers base premiums only, and only for motor comprehensive, motor third party and Health Shield Plus.
- The free Gemini tier can be slow or rate limited, and some calls needed retries. The notebook records which Gemini model produced each saved answer.

## Security and privacy

- The API key is read from `.env`, which is not committed.
- Customer mode cannot retrieve internal documents. Staff mode needs an access code set in `.env`.
- User text and retrieved text are wrapped as data in prompts, and instruction-override phrases are blocked.
- `shieldbot_log.csv` stores real questions and answers and is not committed.

## Project files

- `shieldbot.ipynb`: the full notebook, with outputs
- `requirements.txt`: libraries
- `README.md`: this file
- `results/`: summary tables generated by the notebook

Not committed: `.env`, the knowledge base, the evaluation CSV, `eval_cache.json`, `shieldbot_log.csv`, `premium_tables_preview.txt`
