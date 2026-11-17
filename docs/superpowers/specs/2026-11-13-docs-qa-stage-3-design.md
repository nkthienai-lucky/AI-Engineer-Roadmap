# Stage 3 Docs-QA Design

**Date:** 2026-11-13  
**Status:** Approved by the user on 2026-11-13

## Intent

Build the Stage 3 project from the AI Engineer Roadmap: a Vietnamese Docs-QA application that answers questions over uploaded documents, shows precise source citations, and measures retrieval and answer quality with reproducible evaluation.

The project is both a learning artifact and a portfolio demo. Its central outcome is not merely a chat UI; it is a transparent RAG pipeline where each change can be explained and measured:

```text
PDF / document
    -> parse -> chunk + metadata -> embed -> vector index
question
    -> retrieve -> optional rerank / hybrid fusion -> grounded generation
    -> answer + citations
    -> evaluation on the same fixed dataset
```

The initial corpus is a Vietnamese PDF with a native text layer (see the Corpus decision below). The corpus adapter must remain replaceable so the RAG project is not coupled to one document or to the separate OCR project.

## Goals

- Build an end-to-end RAG pipeline that is initially written by hand, without LangChain or LlamaIndex.
- Preserve source metadata (`doc_id`, page, section, chunk ID) through ingestion, retrieval, generation, and UI citation rendering.
- Provide three measurable configurations on the same corpus and eval set:
  1. V1 naive vector retrieval;
  2. V2 vector retrieval plus cross-encoder reranking;
  3. V2 hybrid BM25 + vector retrieval with reciprocal-rank fusion.
- Create an evaluation set of 40–60 Vietnamese questions (15–20 held out) with human-written ground truth, including factual, multi-chunk, reasoning, rare-keyword, and out-of-scope cases.
- Run Ragas for faithfulness, answer relevancy, context precision, and context recall, and publish a real comparison table rather than illustrative numbers.
- Provide a small web UI: upload/index a document, see the list of indexed documents, ask a question, read the grounded answer, and inspect the cited source chunk.
- Produce a README, reproducible commands, architecture explanation, benchmark/eval results, known limitations, and a deploy-ready demo (actual deployment is a follow-up, see Deployment).

## Non-goals

- No agentic RAG, GraphRAG, multi-hop planning, or web search in this stage.
- No LangChain/LlamaIndex abstraction in V1; a framework comparison can be a later experiment.
- No fine-tuning of the embedding, reranker, or generation model.
- No multi-tenant permissions, enterprise authentication, billing, or document collaboration features.
- No attempt to support every document format; PDF is the required input, with the ingestion boundary designed for later extensions.
- No claim that the target metrics guarantee production quality; scores must be reported together with dataset composition and limitations.

## Anti-goals

- Do not optimize for a polished UI at the expense of understanding or measuring retrieval.
- Do not change chunking, embedding, retrieval, prompting, and reranking simultaneously and then attribute a score change to one cause.
- Do not hide missing evidence behind a fluent answer: the system must be able to say that the document does not contain enough information.
- Do not silently mix embeddings produced by different models or versions in one index.
- Do not commit large source documents, model weights, generated indexes, API keys, or evaluation secrets to the repository.

## Constraints and decisions

### Approach

Use the approved learning-first, vertical-slice approach. Implement a minimal working V1 before adding each V2 improvement, and evaluate after every meaningful pipeline change.

### Runtime and stack

- Python project, with a small web layer using FastAPI plus a simple Gradio or equivalent thin UI.
- PostgreSQL with pgvector is the primary store so the project shares one durable database service and can later deploy on the roadmap's Oracle target. A local in-memory/NumPy fallback may be used only for unit tests.
- Local multilingual embedding model, with the roadmap's Qwen3-Embedding choice as the default if its runtime footprint is acceptable; the exact model identifier and vector dimension must be centralized in configuration.
- Local multilingual cross-encoder reranker: `BAAI/bge-reranker-v2-m3`. This is a deliberate deviation from the roadmap's `bge-reranker-base`, which targets English and Chinese; only the v2-m3 variant is multilingual. Smoke-test the loader in the project environment before V2, with `sentence_transformers.CrossEncoder` as the fallback if `FlagEmbedding` conflicts with the installed `transformers`.
- Ollama-compatible local LLM for answer generation, defaulting to the roadmap's Qwen instruct model. Provider/model settings must be configurable and must not be hard-coded into pipeline logic.
- Docling is the preferred PDF parser, with OCR disabled for this corpus. Chunk from the Docling document items, not from exported Markdown, because Markdown export drops page provenance. A chunk may span pages, so citations carry `page_start`/`page_end`, plus an optional offset from PDF page index to printed page number. Heading hierarchy from PDFs without an outline is often flat, so `section` is best-effort and must be validated on the chosen PDF.
- Normalize all extracted text to Unicode NFC. A native text layer does not guarantee correct Vietnamese: legacy fonts or broken ToUnicode maps give mojibake or mixed NFD/NFC. Candidate PDFs must pass a sampled diacritic-correctness check before they are accepted as the corpus.
- BM25 is implemented in Python over the chunk table (for example `rank_bm25` or a small hand-rolled index), not with Postgres `ts_rank`, which has no corpus-level IDF and is not BM25. Stock Postgres also has no Vietnamese text-search configuration, and the `simple` config would treat every syllable as a word. Tokenize with a Vietnamese word segmenter or syllable unigrams plus bigrams, and optionally index an accent-stripped field. If an in-database option is used instead, it is called FTS, not BM25.
- Qwen3-Embedding expects an instruction prefix on the query side and none on documents. Keep the instruction template, embedding backend (Ollama GGUF or sentence-transformers), dimension and normalization in configuration and run metadata, and test that the index and query backends match.
- Fit the 8 GB GPU deliberately. Put the reranker on CPU (the roadmap marks it CPU-OK) and load the embedder only during ingest and query embedding. Set `OLLAMA_MAX_LOADED_MODELS=1`, run Docling ingestion as its own phase, and record peak VRAM in run metadata. CPU reranking of 50 candidates adds seconds per query and is excluded from latency claims.
- Generation uses temperature 0 with the model's thinking mode disabled (or the reasoning text stripped), and an explicit `num_ctx` so Ollama never silently truncates the prompt. Strip citation markers such as `[1]` from answers before scoring, and record that in run metadata.
- Use a project-local virtual environment with a lock file, not the shared roadmap environment, whose Ragas, `transformers` and `huggingface-hub` pins are fragile. Run an import check after any install.
- Ragas is mandatory for the final comparison. Because some Ragas metrics use an LLM judge, judge provider/model, temperature, and cost/runtime must be recorded with every eval run.
- **Judge LLM (decided by the user):** run two judges and report both side by side: a local Qwen model via Ollama as the default, and a paid API judge through the user's Anthropic-compatible gateway, used for eval only. The API judge is configured through the `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN` and model environment variables, loaded from the environment or an untracked `.env`. Credentials must never be committed, logged, or written into result files; result files record only the judge model name. The gap between the two judges is reported as a reliability note on the scores.

### Data and evaluation

- **Corpus (decided by the user):** a Vietnamese PDF with a native text layer, parsed directly with Docling so page numbers and headings are reliable. It needs stable page boundaries and enough factual content to form 40–60 questions. The OCR-derived textbook output from `doc-ocr` is not used as the baseline corpus, because its systematically corrupted Vietnamese diacritics would add noise to retrieval and eval. The user still has to supply or pick the specific PDF; the builder should propose candidates if none is chosen.
- Generate the eval set from human reading and review, not by copying chunks verbatim. Keep a held-out subset that is not repeatedly used while tuning the pipeline.
- Use the same document snapshot, question set, model versions, retrieval candidate limits, and generation settings for V1/V2 comparisons.
- All results must include run metadata: git revision, corpus fingerprint, embedding/reranker/LLM identifiers, chunk configuration, top-k values, device, and timestamp.

### Citation and answer contract

The generator receives numbered retrieved contexts. It must answer only from those contexts, attach citations such as `[1]`, `[2]`, and explicitly state when the evidence is insufficient. The API response should retain structured citation objects, not just rendered citation text:

```text
answer: string
citations: [{source, page_start, page_end, section, chunk_id, excerpt}]
retrieval: {configuration, candidates, scores}
```

The UI shows the answer and a source list. Selecting a source reveals the original chunk excerpt and page/section metadata. The first version may use an excerpt modal rather than a full PDF viewer.

### Deployment

**Decided by the user: local first, deploy later.** This is an approved waiver of the roadmap's Stage 3 deployment item ("Deploy on Render free or Oracle VPS"), because the local model stack cannot run on either CPU-only target. The roadmap's Stage 3 checklist should be annotated accordingly so it does not show an unexplained unmet box. V1 to V3 run entirely on the local WSL2/RTX 5060 machine. Neither Render free nor Oracle Always Free has a GPU, so deployment is not part of the V1–V3 acceptance. It is a separate follow-up milestone, and if it happens, the embedding and generation models may be called through an API behind a provider abstraction. That abstraction should be kept in mind in the configuration layer, but not built before it is needed.

## Evaluation protocol (assistant's calls from the review round, open to correction)

### Configurations

All three headline configurations pass the same final top-5 contexts to the generator with the same prompt, so score differences are not an artifact of context count:

- **V1:** vector top-5.
- **V2a:** vector top-50, reranked, top-5.
- **V2b:** RRF of vector top-50 and BM25 top-50, reranked, top-5 (cumulative, matching the roadmap's "+ Hybrid" row). Hybrid without reranking is reported as an extra row so the effect of fusion can be separated from reranking.

### Datasets and splits

- Each question carries a category, a source page, and human-labelled gold evidence (page or text span, tied to the corpus fingerprint rather than to chunk IDs, so chunking experiments stay comparable). Record authorship order and date.
- Split into dev and held-out (15–20 held out) before any scoring, stratified by category. Commit the question IDs and a hash to freeze the split. Write the held-out questions in a separate pass before any retrieval is run.
- All tuning (chunk size, k, RRF constant, prompt) happens on the dev split only. The chunk sweep is 256/512/1024 tokens with overlap 64, chosen on dev. V1, V2a and V2b hyperparameters are frozen before the held-out run, which happens once at the end.
- Full-set numbers are labelled "dev, optimistic". The held-out number is the headline.
- Out-of-scope questions: at least 6, including near-miss questions that are topically close to the document but unanswerable. They are excluded from all four Ragas means. Report refusal accuracy on them and a false-refusal rate on answerable questions. The refusal criterion is a structured abstain flag in the response contract, verified by a fixed Vietnamese refusal check, not a third judge.

### Metrics and comparison

- Report non-LLM retrieval metrics (recall@k, precision@k, MRR against the gold evidence) next to Ragas. They are the least noisy way to compare V1, V2a and V2b.
- Publish per-question scores, not only means. Compare configurations with paired bootstrap confidence intervals on per-question differences. If the interval spans 0, report "no detectable difference". Report per-category counts and scores as descriptive only.
- Judges: use temperature 0 and record the exact model ID or digest. Flag the local Qwen judge as the same family as the generator ("expect inflated faithfulness"). Name the embedding used for `answer_relevancy`. Hand-label about 10 answers, including a few deliberately corrupted, and report each judge's agreement with the human label. Report NaN and parse-failure counts rather than silently dropping them, and repeat one configuration 3 times to estimate judge variance.
- Choose one primary judge before running (proposal: the API judge, since a 9B local model is likely noisy on Vietnamese claim checking). A configuration counts as better only if both judges agree on the direction and the interval excludes 0, otherwise it is reported as inconclusive. Report per-question Spearman correlation between the judges.
- Run a one-day spike before V3: each metric on 3 hand-checked Vietnamese samples with both judges. A high NaN rate or unstable parsing is a blocker. Ragas needs `max_workers` of 1–2 and a long timeout against a single local GPU, and structured output from a 9B local model with Vietnamese is fragile. Use `think=false`, an explicit `num_ctx`, and caching of judge calls. The Anthropic-compatible gateway may need Bearer auth and may reject multi-sample generation, so budget for a small adapter.
- The default configuration for the API and demo is chosen before the held-out run using the dev split and the primary judge. If the intervals overlap, default to the simplest and cheapest configuration (V1) and say so.
- Every run is a config file with a recorded parent run ID, and the harness flags a run that changes more than one field relative to its parent. Keep an append-only log of every run, including abandoned ones, so the number of tuning rounds stays visible.
- A single author and a single document limit generalisation. Conclusions are conditional on this document and this category mix.

### Run metadata

In addition to git revision, corpus fingerprint, model identifiers, chunk configuration, top-k values, device and timestamp, record: Ragas, Docling and dependency versions; Ollama model digest and quantisation; generator sampling parameters and `num_ctx`; prompt template hash; RRF constant, candidate limits, BM25 tokenizer and pgvector index parameters; dataset hash and split ID; peak VRAM; NaN counts. Per-sample outputs (answer, retrieved chunk IDs and scores, per-sample scores) are committed as result files. Metadata uses an allow-list schema and never contains the gateway base URL, headers, tokens, or a dump of the environment or settings object.

## Security and privacy (assistant's calls from the review round)

- **Secrets:** the project has its own `.gitignore` (or its own repository, as Stage 2 does) that excludes `.env` and `.env.*` except a committed `.env.example` with empty names. Load settings with a type that masks values in logs. Never pass keys on the command line or echo them in scripts. Use a dedicated, scoped judge key with a spend cap, and do not source the machine-wide deploy token file into the project. Keep HTTP client and Ragas logging at INFO or above, and sanitise judge-call exceptions so request headers are never logged. Notebooks, if any, are committed with outputs stripped. Add a secret scan before commit and a test that scans result files and logs for the token value and the gateway hostname.
- **Committed versus ignored:** commit the comparison table, run metadata JSON, per-sample scores and the eval dataset. Ignore raw judge traces, logs, indexes, caches and `.env`. Judge traces contain document text.
- **Data egress:** the API judge sees only the designated corpus and eval set, never user-uploaded documents. It is an eval-only code path, and a test asserts the web app does not import the judge client. The chosen PDF's licence must permit sending excerpts to a third party. Verify whether the gateway is a third-party proxy and what it retains. If deployment later sends embedding or generation to an API, that is a privacy decision to make at that milestone.
- **Uploads:** bind the app, Postgres and Ollama to `127.0.0.1`. Derive `doc_id` and the stored file name from the content hash, never from the client filename. Enforce a maximum file size and page count, a parse timeout, a magic-byte check, and a cap on chunks per document. Use parameterised queries for filters and for BM25 or full-text query strings. Render citation excerpts and answers as plain text, never as HTML or Markdown with raw HTML. All indexed documents are visible to all users, and evals run on a frozen snapshot, not the live index.
- **Prompt injection:** retrieved text goes in delimited blocks that the prompt marks as data, not instructions, and chunk text has the delimiter strings stripped. The generator has no tools in this stage, so the blast radius is wrong answers, but the UI must not auto-render links or images from model output. Add one injection fixture test.
- **Supply chain:** pin model revisions or hashes, avoid `trust_remote_code`, and do not use the machine's Hugging Face token for downloading public models.

## Decisions from the review round (decided by the user)

- **Eval set size:** 40–60 questions, with 15–20 held out. This exceeds the roadmap minimum of 30 because reviewers found 30 questions with a roughly 10-question held-out set too small to show real differences between configurations. This overrides the "about one third, roughly 10 of 30" and "at least 30" figures elsewhere in this document.
- **Thresholds (faithfulness > 0.8, context recall > 0.7):** reference markers, not a pass/fail gate. A threshold counts as met only when the lower bound of the confidence interval for the primary judge on the held-out set exceeds it. Tuning is capped at 3 rounds, every round is logged, and the roadmap's "iterate until the DoD is met" is overridden. If a threshold is not met, Stage 3 is recorded as complete with exceptions and the README explains why.

## Approaches considered

### A — Learning-first vertical slice (chosen)

Build V1 end-to-end with handwritten ingestion, retrieval, prompt assembly, and citations. Add reranking, hybrid search, eval, UI, and deployment in explicit increments. This best matches the roadmap's learning goals and makes every improvement attributable to a measured change.

### B — Product-first

Build FastAPI, database, upload flow, and chat UI immediately, then improve retrieval behind the API. This produces a demo sooner but hides pipeline boundaries and risks spending the project on product plumbing before the retrieval baseline is understood.

### C — Framework-first

Use LangChain or LlamaIndex to obtain ingestion and retriever integrations quickly. This reduces initial code but conflicts with the explicit V1 requirement and makes the educational core harder to inspect. It remains a possible post-V1 comparison, not the baseline.

## Proposed milestones

### V1 — Week 9: handwritten naive RAG

1. Establish a reproducible project layout and configuration.
2. Parse the chosen PDF with page-aware metadata.
3. Implement chunking experiments (heading-aware where available, with a bounded fixed-size fallback) and stable `doc_id`/`chunk_id` values.
4. Embed chunks and upsert content, vectors, and metadata into pgvector.
5. Implement question embedding, cosine retrieval, metadata filtering, context assembly, grounded generation, and structured citations.
6. Add API/UI smoke flow: index a PDF, ask a question, inspect a citation.
7. Record baseline retrieval and answer examples.

### V2 — Week 10: reranker and hybrid retrieval

1. Retrieve a wider vector candidate set, such as top-50.
2. Apply a multilingual cross-encoder reranker and pass only the final top-5 contexts to generation.
3. Add BM25/full-text retrieval over chunk text.
4. Fuse vector and BM25 rankings using RRF, with the constant and candidate limits configurable.
5. Run targeted tests for rare terms, identifiers, page filters, duplicate chunks, and out-of-scope questions.
6. Keep separate result labels so V1, rerank, and hybrid outputs are directly comparable.

### V3 — Week 11: evaluation and evidence

1. Finalize and review the 40–60 question dataset, with the frozen dev/held-out split.
2. Run Ragas with all four required metrics for V1, rerank, and hybrid configurations.
3. Export machine-readable results plus a Markdown/CSV comparison table.
4. Investigate low scores using the retrieval/answer diagnostic matrix, changing one variable per experiment.
5. Report the thresholds (faithfulness > 0.8 and context recall > 0.7) as reference markers with confidence intervals on the held-out set, within the 3-round tuning cap; if not met, document why rather than tuning until the numbers look good.
6. Update README with architecture, commands, result table, sample citations, limitations, and reproducibility details.

### UI milestone, then optional deployment

After V1 is stable, keep the UI thin and demonstrate the complete flow locally. Deployment comes only after V3 is reproducible and is a separate follow-up, not part of this stage's acceptance (see the Deployment decision above).

## Acceptance criteria

- A clean local setup can parse/index a PDF and answer a question end-to-end.
- V1 does not import LangChain or LlamaIndex and has inspectable handwritten retrieval/prompt logic.
- Every returned citation resolves to the indexed document metadata and an excerpt of the retrieved chunk.
- Re-indexing the same document is idempotent and does not duplicate chunks.
- Metadata filtering by document works.
- Reranking processes a wider candidate set and produces a separately labeled result.
- Hybrid retrieval combines BM25 and vector rankings through RRF and improves or explains rare-keyword behavior.
- 40–60 eval questions cover the required categories (at least 6 out-of-scope), with human-reviewed ground truth and a frozen dev/held-out split.
- Ragas produces all four metrics for all three configurations on the same evaluation snapshot.
- A real comparison table and run metadata are committed; no example scores are presented as actual results.
- The UI supports upload/index, question, grounded answer, and clickable/revealable source excerpts.
- Tests cover chunk metadata, idempotent indexing, retrieval ordering, citation mapping, RRF, out-of-scope behavior, and a small end-to-end smoke run.
- The whole pipeline, UI, and eval run locally and are reproducible from the README. A public deployment is not required for this stage.
- Eval results record both judges (local Qwen and the API judge) side by side, with no credentials in any committed file.
- The eval harness is tested: held-out question IDs never appear in tuning runs (log check), the Ragas adapter returns non-NaN scores on a fixed toy sample for both judges, and result files contain no credentials.
- The security tests exist and pass: secret scan, metadata allow-list, prompt-injection fixture, upload limits, and localhost binding.
- The corpus PDF passes the diacritic-correctness check, and a test with at least 2 indexed documents confirms metadata filtering still returns enough candidates.

## What remains for the builder

- Choose the exact Vietnamese source document and document how to obtain it without committing restricted or generated assets.
- Choose the project repository location and exact module layout while keeping ingestion, retrieval, generation, evaluation, API, and UI boundaries clear.
- Confirm model identifiers, embedding dimension, device placement, and memory budget in the available WSL2/RTX 5060 environment.
- Choose exact chunk/tokenization defaults and candidate/top-k values, then expose them in configuration.
- Select a compatible Ragas version and judge adapter; pin dependencies and record any API compatibility workarounds.
- Decide whether Gradio or a thin FastAPI-served page gives the smallest reliable demo, without changing the pipeline contract.
- Define the database schema, migration/bootstrap path, and local test fallback.
- Define the held-out split and the process for human review of the eval dataset.

## Follow-up backlog

1. Compare a framework-based implementation against the handwritten baseline.
2. Add query rewriting or multi-query only when eval identifies a recall problem.
3. Add OCR-aware ingestion for scanned documents, reusing the separate doc-ocr project.
4. Add streaming answers and a richer PDF viewer.
5. Integrate the stable retrieval core into the Stage 5 capstone.
