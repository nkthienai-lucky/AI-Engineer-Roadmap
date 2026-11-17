# Stage 3 Docs-QA Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a local Vietnamese Docs-QA app (handwritten RAG, cited answers, small web UI) and a reproducible evaluation that compares V1, V2a and V2b with confidence intervals.

**Architecture:** An independent Python package `docsqa` with one module per boundary: ingest/chunk, embed/store, retrieve (vector, BM25, RRF, rerank), generate, pipeline, API/UI, and a separate eval package that the web app never imports. Postgres+pgvector holds chunks and vectors; BM25 is built in Python from the chunk table. Ollama serves generation and embeddings; the reranker runs on CPU.

**Tech Stack:** Python 3.12, uv, FastAPI, Gradio, psycopg 3, pgvector (`pgvector/pgvector:pg16`, container `roadmap_pg`), Docling, Ollama (`qwen3.5:9b`, `qwen3-embedding:0.6b`), `sentence_transformers.CrossEncoder` with `BAAI/bge-reranker-v2-m3`, `rank_bm25`, Ragas, pytest.

**Spec:** `AI-Engineer-Roadmap/docs/superpowers/specs/2026-11-13-docs-qa-stage-3-design.md`

## Global Constraints

- Independent Git repository at `D:\Thien\Code\docs-qa`, run from WSL2 with a project-local uv venv and a lock file; never the shared `~/ai-roadmap/.venv`.
- No LangChain or LlamaIndex imports anywhere in `src/docsqa` (enforced by a test).
- Normalize all text to Unicode NFC. Citations carry `page_start`/`page_end`.
- All three headline configurations pass the same final top-5 contexts and the same prompt to the generator: V1 vector top-5; V2a vector top-50 → rerank → top-5; V2b RRF(vector top-50, BM25 top-50) → rerank → top-5. Also report `v2b_norerank` (RRF top-5).
- Generation: temperature 0, thinking disabled, explicit `num_ctx`. Abstention is the fixed sentence `Tài liệu không có đủ thông tin để trả lời.`
- Chunk sweep 256/512/1024 tokens, overlap 64, chosen on the dev split only. RRF constant 60 by default, configurable.
- Eval set 40–60 questions, 15–20 held out, at least 6 out-of-scope, split frozen by committed IDs and hash before any scoring. Tuning is capped at 3 logged rounds. Held-out is run once, last.
- Thresholds (faithfulness 0.8, context recall 0.7) are reference markers, judged on the primary judge's held-out confidence-interval lower bound.
- App, Postgres and Ollama bind `127.0.0.1`. The API judge is eval-only and never imported by the web app.
- Credentials are never committed, logged, or written to results. Run metadata uses an allow-list and never holds the gateway base URL or token.
- Database defaults: `host=localhost port=5432 user=roadmap password=roadmap`; production DB `docsqa`, test DB `docsqa_test`.

## Review Focus

- **Unreadable PDF:** an empty, encrypted, or image-only PDF must fail with a clear error and index zero chunks, never silently succeed (Task 3 tests).
- **Empty retrieval:** an empty index, empty question, or no hits must return an abstention, not a crash or a made-up answer (Task 6 tests).
- **Vietnamese input variants:** a query typed without diacritics or in NFD form must still normalize and retrieve the same chunk as the NFC form (Tasks 2 and 9 tests).
- **Duplicate upload:** the same bytes under a different filename yield the same `doc_id` and no duplicate chunks (Tasks 4 and 7 tests).
- **Hostile document text:** a chunk containing the prompt delimiter or "ignore previous instructions" cannot close the context block or change the abstention contract (Task 5 tests).

---

### Task 1: Bootstrap project, settings and secret hygiene

**Files:**
- Create: `docs-qa/.gitignore`, `docs-qa/.env.example`, `docs-qa/pyproject.toml`, `docs-qa/src/docsqa/__init__.py`, `docs-qa/src/docsqa/settings.py`
- Test: `docs-qa/tests/test_settings.py`, `docs-qa/tests/test_import_hygiene.py`

**Interfaces:**
- Produces `Settings` (pydantic-settings) with fields `database_url: str`, `ollama_host: str`, `generator_model: str`, `embed_model: str`, `reranker_model: str`, `num_ctx: int`, `api_judge_base_url: SecretStr | None`, `api_judge_token: SecretStr | None`, `api_judge_model: str | None`; and `get_settings() -> Settings` (cached).

- [ ] **Step 1: Write failing tests**
  - `test_secret_fields_masked_in_repr_and_dump`: `repr(Settings(api_judge_token="sk-x"))` and `model_dump_json()` contain no `sk-x`.
  - `test_env_file_ignored_example_tracked`: `.gitignore` contains `.env` and does not ignore `.env.example`; `.env.example` has empty values only.
  - `test_no_framework_imports`: no file under `src/docsqa` imports `langchain` or `llama_index`.
  - `test_web_app_does_not_import_judge`: AST scan of `api.py` and `ui.py` (once they exist; skip if absent) finds no import of `docsqa.eval`.
- [ ] **Step 2: Run `uv run pytest tests/test_settings.py tests/test_import_hygiene.py -q`; expect import/collection failure.**
- [ ] **Step 3: Init the repo and venv in WSL2** (`git init`, `uv init`, Python 3.12, `uv lock`), implement `Settings`. Judge variables are read from the environment or an untracked `.env`; never from the machine-wide deploy token file.
- [ ] **Step 4: Run the tests; expect PASS. Run `uv run python -c "import docling, ragas, sentence_transformers, psycopg, gradio, fastapi"` as the import check.**
- [ ] **Step 5: Commit** `feat: bootstrap docs-qa project with masked settings`.

---

### Task 2: Text normalization, corpus check and fingerprint

**Files:**
- Create: `src/docsqa/corpus.py`
- Test: `tests/test_corpus.py`

**Interfaces:**
- `normalize_text(s: str) -> str` (NFC, collapse whitespace runs, strip).
- `strip_accents(s: str) -> str` (for the optional accent-stripped BM25 field and diacritic-less queries).
- `fingerprint_bytes(data: bytes) -> str` (sha256 hex); `doc_id_from_bytes(data: bytes) -> str` is the first 16 hex chars of the fingerprint.
- `DiacriticReport(valid_syllable_ratio: float, nfd_ratio: float, passed: bool)` and `check_diacritics(text: str, min_ratio: float = 0.9) -> DiacriticReport`.

- [ ] **Step 1: Write failing tests**
  - `test_nfd_and_nfc_normalize_equal` using "tiếng Việt" in both forms.
  - `test_strip_accents_maps_vietnamese` ("Đại học" → "Dai hoc").
  - `test_same_bytes_same_doc_id_regardless_of_name`.
  - `test_check_diacritics_passes_clean_vietnamese_and_fails_mojibake` (a TCVN3-style garbled sample such as "Tiõng ViÖt" fails).
- [ ] **Step 2: Run `uv run pytest tests/test_corpus.py -q`; expect FAIL.**
- [ ] **Step 3: Implement.** A syllable counts as valid when it matches a Vietnamese syllable pattern (Latin letters plus the Vietnamese diacritic set, no stray Latin-1 symbols).
- [ ] **Step 4: Run tests; expect PASS.**
- [ ] **Step 5: USER DECISION — pick the corpus PDF.** Propose 2–3 candidate native-text Vietnamese PDFs with licences that allow sending excerpts to a third party; the user chooses. Extract a sample with Docling (`do_ocr=False`), run `check_diacritics`, and reject a candidate that fails. Record the chosen file's fingerprint in `docs/corpus.md` (no PDF committed; document how to obtain it).
- [ ] **Step 6: Commit** `feat: add normalization, diacritic check and corpus fingerprint`.

---

### Task 3: PDF parsing and chunking

**Files:**
- Create: `src/docsqa/chunking.py`, `src/docsqa/parse.py`
- Test: `tests/test_chunking.py`, `tests/test_parse.py`, `tests/fixtures/` (tiny generated PDFs)

**Interfaces:**
- `Block(text: str, page: int, heading: str | None)` where `page` is the PDF page index starting at 1.
- `Chunk(chunk_id: str, doc_id: str, text: str, page_start: int, page_end: int, section: str | None, ordinal: int)`; `chunk_id = f"{doc_id}:{ordinal}"`.
- `TokenCounter = Callable[[str], int]`.
- `chunk_blocks(blocks: list[Block], doc_id: str, size: int, overlap: int, count_tokens: TokenCounter) -> list[Chunk]` (split at heading boundaries first, then fixed-size with overlap inside oversized sections).
- `parse_pdf(path: Path, max_pages: int = 300, timeout_s: int = 300) -> list[Block]` (Docling document items with page provenance, `do_ocr=False`, NFC-normalized).
- `class IngestError(ValueError)`.

- [ ] **Step 1: Write failing tests**
  - `test_chunks_never_exceed_size_and_overlap_is_64` with a whitespace token counter.
  - `test_chunk_spanning_pages_sets_page_start_lt_page_end`.
  - `test_heading_boundary_not_crossed_when_section_fits`.
  - `test_chunk_ids_stable_across_runs`.
  - `test_parse_pdf_keeps_page_numbers` on a 3-page fixture.
  - `test_empty_or_image_only_pdf_raises_ingest_error` (zero extracted text) and `test_encrypted_pdf_raises_ingest_error`.
  - `test_page_cap_and_timeout_raise_ingest_error`.
- [ ] **Step 2: Run the tests; expect FAIL.**
- [ ] **Step 3: Implement `chunk_blocks` and `parse_pdf`.** Build chunks from Docling items, never from exported Markdown. Heading levels may be flat; `section` is best-effort. Run parsing in a subprocess so the timeout is enforceable.
- [ ] **Step 4: Run the tests; expect PASS.**
- [ ] **Step 5: Validate on the chosen PDF** (print page range, section coverage and chunk-count per size 256/512/1024); note findings in `docs/corpus.md`.
- [ ] **Step 6: Commit** `feat: add page-aware parsing and chunking`.

---

### Task 4: Embedder and pgvector store

**Files:**
- Create: `src/docsqa/embedding.py`, `src/docsqa/store.py`
- Test: `tests/test_embedding.py`, `tests/test_store.py` (marked `integration`, uses `docsqa_test`)

**Interfaces:**
- `Embedder` protocol: `embed_documents(texts: list[str]) -> list[list[float]]`, `embed_query(q: str) -> list[float]`, and attributes `model: str`, `backend: str`, `dim: int`, `query_instruction: str`.
- `OllamaEmbedder(host: str, model: str, query_instruction: str)`: queries are `f"Instruct: {query_instruction}\nQuery: {q}"`, documents get no prefix, vectors are L2-normalized.
- `Hit(chunk: Chunk, score: float)`.
- `VectorStore(database_url: str, embedder_meta: EmbedderMeta)` with `ensure_schema()`, `upsert_document(doc_id: str, source: str, chunks: list[Chunk], vectors: list[list[float]]) -> int`, `search_vector(qvec: list[float], k: int, doc_ids: list[str] | None = None) -> list[Hit]`, `all_chunks(doc_ids: list[str] | None = None) -> list[Chunk]`, `list_documents() -> list[DocumentInfo]`, `delete_document(doc_id: str)`.
- `EmbedderMeta(model: str, backend: str, dim: int)` is stored with the index; `ensure_schema` raises `EmbedderMismatchError` if an existing index was built with different metadata.

- [ ] **Step 1: Write failing tests**
  - Unit: `test_query_gets_instruction_documents_do_not` (fake HTTP), `test_vectors_are_unit_norm`.
  - Integration: `test_upsert_is_idempotent_no_duplicate_chunks`, `test_reupload_same_bytes_new_filename_same_doc_id`, `test_search_orders_by_cosine`, `test_doc_filter_with_two_documents_still_returns_k_candidates`, `test_embedder_mismatch_raises`.
- [ ] **Step 2: Run `uv run pytest tests/test_embedding.py tests/test_store.py -q`; expect FAIL.**
- [ ] **Step 3: Implement.** Create `docsqa_test` in the existing container; table `chunks` with `vector(dim)`, an HNSW cosine index, `text`, page range, section and `doc_id`. All queries are parameterised. For the filter test enable `hnsw.iterative_scan` (or use exact scan for filtered queries if the image's pgvector lacks it) and document which.
- [ ] **Step 4: Run the tests; expect PASS.**
- [ ] **Step 5: Commit** `feat: add Ollama embedder and pgvector store`.

---

### Task 5: Prompt assembly, generator and citation parsing

**Files:**
- Create: `src/docsqa/generation.py`
- Test: `tests/test_generation.py`

**Interfaces:**
- `ABSTAIN = "Tài liệu không có đủ thông tin để trả lời."`
- `sanitize_chunk_text(text: str) -> str` (removes the delimiter strings).
- `build_messages(question: str, hits: list[Hit]) -> list[dict[str, str]]`: each context sits in `<context id="N">…</context>`, and the system message says the contents are data, not instructions, and to answer only from them with `[N]` citations or reply with `ABSTAIN`.
- `ParsedAnswer(text: str, cited: list[int], abstained: bool)` and `parse_answer(raw: str, n_contexts: int) -> ParsedAnswer` (drops cited indices outside `1..n_contexts`; `abstained` when the text equals `ABSTAIN`).
- `strip_citation_markers(text: str) -> str` (for scoring).
- `OllamaGenerator(host: str, model: str, num_ctx: int)` with `generate(messages) -> str`, using temperature 0 and `think=false`, and raising `GeneratorError` with no request headers in the message.

- [ ] **Step 1: Write failing tests**
  - `test_chunk_containing_closing_delimiter_cannot_escape_block`.
  - `test_injected_instruction_stays_inside_context_block_and_prompt_marks_it_data`.
  - `test_parse_answer_ignores_out_of_range_citations`.
  - `test_abstain_sentence_sets_abstained`.
  - `test_strip_citation_markers`.
  - `test_generator_error_message_has_no_headers` (fake server returning 500).
- [ ] **Step 2: Run the tests; expect FAIL.**
- [ ] **Step 3: Implement.** Check `num_ctx` is sent in every request options.
- [ ] **Step 4: Run the tests; expect PASS.**
- [ ] **Step 5: Commit** `feat: add grounded prompt, generator and citation parsing`.

---

### Task 6: Retrieval interface, V1 pipeline and response contract

**Files:**
- Create: `src/docsqa/retrieval.py`, `src/docsqa/pipeline.py`, `src/docsqa/ingest.py`
- Test: `tests/test_pipeline.py`, `tests/test_ingest.py`

**Interfaces:**
- `Retriever` protocol: `retrieve(query: str, doc_ids: list[str] | None = None) -> list[Hit]`; `VectorRetriever(store, embedder, top_k: int)`.
- `Citation(source: str, page_start: int, page_end: int, section: str | None, chunk_id: str, excerpt: str)`.
- `AnswerResponse(answer: str, abstained: bool, citations: list[Citation], retrieval: RetrievalInfo)`; `RetrievalInfo(configuration: str, candidates: list[str], scores: list[float])`.
- `Pipeline(retrievers: dict[str, Retriever], generator, final_k: int = 5)` with `ask(question: str, config: str = "v1", doc_ids: list[str] | None = None) -> AnswerResponse`.
- `ingest_pdf(path: Path, store: VectorStore, embedder: Embedder, size: int, overlap: int = 64) -> IngestResult(doc_id: str, n_chunks: int, skipped: bool)`.

- [ ] **Step 1: Write failing tests** (fake embedder, fake store/generator)
  - `test_citations_resolve_to_retrieved_chunks_and_excerpts`.
  - `test_empty_index_returns_abstention_without_calling_generator`.
  - `test_empty_or_whitespace_question_returns_abstention`.
  - `test_diacritic_less_and_nfd_query_hit_same_chunk_as_nfc`.
  - `test_ingest_twice_skips_second_time_and_adds_no_chunks`.
  - `test_unreadable_pdf_indexes_zero_chunks_and_raises`.
- [ ] **Step 2: Run the tests; expect FAIL.**
- [ ] **Step 3: Implement.** Normalize questions with `normalize_text` before embedding. Retrievers return at most `final_k` hits to the generator.
- [ ] **Step 4: Run the tests; expect PASS.**
- [ ] **Step 5: End-to-end smoke on the chosen PDF** (local Ollama): ingest, ask 3 questions, save examples to `docs/v1-examples.md`.
- [ ] **Step 6: Commit** `feat: add V1 vector pipeline with structured citations`.

---

### Task 7: FastAPI service and upload safety

**Files:**
- Create: `src/docsqa/api.py`, `src/docsqa/uploads.py`
- Test: `tests/test_api.py`, `tests/test_uploads.py`

**Interfaces:**
- Routes: `POST /documents` (multipart PDF), `GET /documents`, `POST /ask` with body `{question, config, doc_ids}`, `GET /health`.
- `validate_upload(data: bytes, max_bytes: int = 30_000_000) -> None` raising `UploadRejected` (magic bytes `%PDF-`, size cap); stored file name is `{doc_id}.pdf` under a data directory.
- `create_app(pipeline: Pipeline, store: VectorStore, data_dir: Path) -> FastAPI`; `serve()` binds `127.0.0.1`.

- [ ] **Step 1: Write failing tests**
  - `test_non_pdf_and_oversize_rejected_with_4xx`.
  - `test_client_filename_with_path_traversal_never_used_for_storage` (`../../x.pdf` stores as `{doc_id}.pdf`).
  - `test_upload_same_bytes_twice_lists_one_document`.
  - `test_chunk_cap_per_document_rejects_huge_parse`.
  - `test_serve_binds_loopback_only`.
- [ ] **Step 2: Run the tests; expect FAIL.**
- [ ] **Step 3: Implement.** Enforce page cap and parse timeout via `parse_pdf` arguments; cap chunks per document at 5000.
- [ ] **Step 4: Run the tests; expect PASS.**
- [ ] **Step 5: Commit** `feat: add API with upload limits`.

---

### Task 8: Gradio UI

**Files:**
- Create: `src/docsqa/ui.py`
- Test: `tests/test_ui.py`

**Interfaces:**
- `build_ui(api_base: str) -> gr.Blocks` with upload, indexed-documents list, chat box, answer, and a citation list whose selected item shows page range, section and the chunk excerpt as plain text.
- `render_citation(c: Citation) -> str` returns escaped plain text.

- [ ] **Step 1: Write failing tests**
  - `test_render_citation_escapes_html_and_markdown_images` (an excerpt containing `<script>` and `![x](http://evil)` renders as inert text).
  - `test_answer_links_and_images_not_auto_rendered`.
  - `test_ui_builds_and_lists_documents` (API faked).
- [ ] **Step 2: Run the tests; expect FAIL.**
- [ ] **Step 3: Implement** with the Gradio components set to plain-text rendering, launched on `127.0.0.1`.
- [ ] **Step 4: Run the tests; expect PASS.**
- [ ] **Step 5: Manually verify upload → ask → click citation in a browser; note it in `docs/v1-examples.md`.**
- [ ] **Step 6: Commit** `feat: add Gradio UI with citation inspection`.

---

### Task 9: BM25, RRF, reranker and V2 retrievers

**Files:**
- Create: `src/docsqa/bm25.py`, `src/docsqa/rerank.py`
- Modify: `src/docsqa/retrieval.py`
- Test: `tests/test_bm25.py`, `tests/test_rrf.py`, `tests/test_rerank.py`, `tests/test_retrievers.py`

**Interfaces:**
- `tokenize_vi(text: str) -> list[str]`: NFC, lowercase, syllable unigrams plus bigrams (decide on a Vietnamese word segmenter only if it installs cleanly; otherwise keep this default), plus accent-stripped variants.
- `BM25Index.build(chunks: list[Chunk]) -> BM25Index`; `.search(query: str, k: int) -> list[tuple[str, float]]` returning `(chunk_id, score)`.
- `reciprocal_rank_fusion(rankings: list[list[str]], k: int = 60) -> list[tuple[str, float]]`.
- `Reranker(model: str = "BAAI/bge-reranker-v2-m3", device: str = "cpu")` with `rerank(query: str, hits: list[Hit], top_k: int) -> list[Hit]`.
- `RerankRetriever(base: Retriever, reranker: Reranker, candidates: int = 50, top_k: int = 5)`; `HybridRetriever(vector: Retriever, bm25: BM25Index, store, reranker: Reranker | None, candidates: int = 50, top_k: int = 5, rrf_k: int = 60)`.

- [ ] **Step 1: Write failing tests**
  - `test_rrf_matches_hand_computed_scores` (two small rankings, exact values) and `test_rrf_prefers_docs_in_both_lists`.
  - `test_bm25_finds_rare_identifier_that_vector_misses` (e.g. a code like "TX-9000" in one chunk) and `test_bm25_is_diacritic_insensitive_for_query`.
  - `test_bm25_idf_downweights_common_syllables`.
  - `test_reranker_reorders_by_cross_encoder_score` (fake model) and `test_reranker_runs_on_cpu_by_default`.
  - `test_hybrid_without_reranker_returns_rrf_top_k` (config `v2b_norerank`).
  - `test_page_filter_and_duplicate_chunks_handled`.
- [ ] **Step 2: Run the tests; expect FAIL.**
- [ ] **Step 3: Implement.** Smoke-test the reranker loader first; fall back to `sentence_transformers.CrossEncoder` if `FlagEmbedding` conflicts. The BM25 index is rebuilt from `store.all_chunks` and cached per document set.
- [ ] **Step 4: Run the tests; expect PASS.**
- [ ] **Step 5: Register `v2a`, `v2b`, `v2b_norerank` in the pipeline's retriever dict; add a smoke run on the chosen PDF.**
- [ ] **Step 6: Commit** `feat: add BM25, RRF, reranker and V2 retrievers`.

---

### Task 10: Eval dataset schema, split freeze and corpus-aligned gold evidence

**Files:**
- Create: `src/docsqa/eval/__init__.py`, `src/docsqa/eval/dataset.py`, `eval/questions.jsonl`, `eval/split.json`
- Test: `tests/eval/test_dataset.py`

**Interfaces:**
- `Question(id: str, text: str, ground_truth: str, category: Literal["fact","reasoning","multi_chunk","rare_keyword","out_of_scope"], gold_pages: list[int], gold_spans: list[str], author_date: str, split: Literal["dev","held_out"])`.
- `load_questions(path: Path) -> list[Question]`, `validate_dataset(qs: list[Question]) -> None` raising `DatasetError`, `freeze_split(qs: list[Question], path: Path) -> str` (writes question IDs per split plus a hash, returns the hash), `verify_split(qs, path) -> None`.

- [ ] **Step 1: Write failing tests**
  - `test_validate_requires_40_to_60_questions_and_15_to_20_held_out`.
  - `test_validate_requires_at_least_6_out_of_scope_and_all_categories`.
  - `test_in_scope_requires_gold_evidence_out_of_scope_does_not`.
  - `test_ground_truth_not_verbatim_copy_of_gold_span` (flag if ground truth equals a span).
  - `test_verify_split_fails_if_question_moves_between_splits`.
  - `test_split_is_stratified_by_category`.
- [ ] **Step 2: Run the tests; expect FAIL.**
- [ ] **Step 3: Implement the schema and checks.**
- [ ] **Step 4: Run the tests; expect PASS.**
- [ ] **Step 5: USER TASK — write the questions.** The user writes the held-out questions first, in a separate pass, before any retrieval is run, then the dev questions, with ground truth and gold page/span for each. The assistant may suggest question types per category but does not copy chunks into ground truth. Run `validate_dataset`, then `freeze_split` and commit `eval/split.json`.
- [ ] **Step 6: Commit** `feat: add eval dataset schema and frozen split`.

---

### Task 11: Retrieval metrics, bootstrap comparison and run log

**Files:**
- Create: `src/docsqa/eval/metrics.py`, `src/docsqa/eval/stats.py`, `src/docsqa/eval/runlog.py`
- Test: `tests/eval/test_metrics.py`, `tests/eval/test_stats.py`, `tests/eval/test_runlog.py`

**Interfaces:**
- `retrieval_metrics(retrieved: list[Chunk], gold_pages: list[int], gold_spans: list[str], k: int) -> RetrievalScores(recall_at_k: float, precision_at_k: float, reciprocal_rank: float)` (a chunk counts when its page range overlaps a gold page or its text contains a gold span).
- `paired_bootstrap_ci(a: list[float], b: list[float], n_boot: int = 10_000, seed: int = 0, alpha: float = 0.05) -> tuple[float, float, float]` returning `(mean_diff, lo, hi)`; `verdict(lo: float, hi: float) -> Literal["better","worse","no_detectable_difference"]`.
- `spearman(a, b) -> float`.
- `RunConfig` (dataclass: `name`, `parent_run_id: str | None`, `chunk_size`, `overlap`, `top_k`, `candidates`, `rrf_k`, `prompt_hash`, `split: Literal["dev","held_out"]`, …) and `diff_fields(a: RunConfig, b: RunConfig) -> set[str]`.
- `RunLog(path: Path)` append-only JSONL with `record(config, metadata: dict) -> str` (run id); it raises `MultiVariableChange` when a run differs from its parent in more than one field, `HeldOutReuse` when `split="held_out"` is recorded a second time, and `TuningCapExceeded` after 3 tuning rounds.
- `build_metadata(...) -> dict` filtered through an allow-list; `assert_no_secrets(obj, forbidden: list[str])`.

- [ ] **Step 1: Write failing tests**
  - `test_recall_precision_mrr_on_hand_built_example` (exact values).
  - `test_bootstrap_ci_excludes_zero_for_clear_gap_and_spans_zero_for_noise` (seeded).
  - `test_verdict_labels`.
  - `test_diff_fields_and_multi_variable_run_rejected`.
  - `test_held_out_recorded_once_only` and `test_tuning_cap_is_three`.
  - `test_metadata_allow_list_drops_base_url_headers_and_env`.
  - `test_assert_no_secrets_detects_token_and_gateway_host`.
  - `test_heldout_question_ids_never_in_tuning_runs` (log check across recorded runs).
- [ ] **Step 2: Run the tests; expect FAIL.**
- [ ] **Step 3: Implement.** Metadata includes git revision, corpus fingerprint, model identifiers and Ollama digests, dependency versions, sampling parameters, `num_ctx`, prompt hash, RRF constant, candidate limits, BM25 tokenizer, pgvector index parameters, dataset hash, split ID, peak VRAM (from `nvidia-smi`), and NaN counts.
- [ ] **Step 4: Run the tests; expect PASS.**
- [ ] **Step 5: Commit** `feat: add retrieval metrics, bootstrap stats and run log`.

---

### Task 12: Judge adapters and the Ragas spike

**Files:**
- Create: `src/docsqa/eval/judges.py`, `eval/spike_samples.jsonl`, `eval/judge_labels.jsonl`
- Test: `tests/eval/test_judges.py`

**Interfaces:**
- `JudgeConfig(name: str, kind: Literal["local","api"], model: str, temperature: float = 0.0)`; the API token and base URL come from `Settings` only.
- `make_ragas_llm(cfg: JudgeConfig, settings: Settings)` and `make_ragas_embeddings(settings: Settings)` (the same Qwen3 embedder, named in run metadata).
- `Sample(question: str, answer: str, contexts: list[str], ground_truth: str)`, `SampleScores(faithfulness: float | None, answer_relevancy: float | None, context_precision: float | None, context_recall: float | None)`, `HumanLabel(sample_id: str, faithful: bool)`.
- `score_samples(samples: list[Sample], cfg: JudgeConfig) -> list[SampleScores]` with metrics `faithfulness`, `answer_relevancy`, `context_precision`, `context_recall`; NaN or parse failures are kept as `None` and counted, never dropped. Ragas `max_workers` is 1–2 with a long timeout; judge calls are cached on disk (ignored by git).
- `agreement_with_labels(scores: list[SampleScores], labels: list[HumanLabel]) -> float`.

- [ ] **Step 1: Write failing tests** (fake LLM, no network)
  - `test_nan_counted_not_dropped`.
  - `test_judge_exception_message_contains_no_token_or_base_url`.
  - `test_api_judge_requires_token_and_fails_clearly_without_it`.
  - `test_http_client_loggers_not_below_info`.
  - `test_cache_directory_is_gitignored`.
- [ ] **Step 2: Run the tests; expect FAIL.**
- [ ] **Step 3: Implement.** The gateway likely needs Bearer auth and may reject multi-sample generation; add a small adapter if the first call shows it. Local judge uses `think=false` and the same explicit `num_ctx`.
- [ ] **Step 4: Run the tests; expect PASS.**
- [ ] **Step 5: SPIKE (about one day) — run each of the four metrics on 3 hand-checked Vietnamese samples with both judges.** Record NaN rate, runtime and agreement notes in `docs/judge-spike.md`. A high NaN rate or unstable parsing blocks Task 13 until the adapter or model is changed; tell the user and decide together. Verify with the user whether the gateway is a third-party proxy and what it retains, and that the chosen PDF's licence allows excerpts to be sent.
- [ ] **Step 6: USER TASK — hand-label about 10 answers** (including a few deliberately corrupted) in `eval/judge_labels.jsonl`; report each judge's agreement.
- [ ] **Step 7: Commit** `feat: add eval-only judge adapters and spike notes`.

---

### Task 13: Eval runner, tuning rounds and the final comparison

**Files:**
- Create: `src/docsqa/eval/runner.py`, `src/docsqa/eval/report.py`, `results/` (committed outputs), `eval/runs.jsonl`
- Test: `tests/eval/test_runner.py`, `tests/eval/test_report.py`

**Interfaces:**
- `run_config(config_name: str, questions: list[Question], pipeline: Pipeline, run_cfg: RunConfig, log: RunLog) -> list[SampleResult]` where `SampleResult` holds the answer (citation markers stripped), abstained flag, retrieved chunk IDs and scores, and retrieval metrics.
- `score_run(results, judges: list[JudgeConfig]) -> list[SampleScores]`.
- `build_report(dev_results, held_out_results, primary_judge: str) -> Report` with: per-question CSV, Ragas and retrieval means with paired bootstrap CIs for V2a−V1, V2b−V1, V2b−V2a (and `v2b_norerank`), per-category counts and scores (descriptive), out-of-scope refusal accuracy and false-refusal rate, judge Spearman correlation and agreement with human labels, NaN counts, a repeat-run variance row, threshold markers, and a "dev, optimistic" label on full-set numbers.
- `write_report(report, out_dir: Path)` writes Markdown, CSV and metadata JSON, then calls `assert_no_secrets`.

- [ ] **Step 1: Write failing tests**
  - `test_out_of_scope_excluded_from_all_four_ragas_means_but_scored_for_refusal`.
  - `test_false_refusal_rate_counts_abstains_on_answerable_questions`.
  - `test_better_requires_both_judges_agree_and_ci_excludes_zero_else_inconclusive`.
  - `test_threshold_met_only_when_ci_lower_bound_above_marker`.
  - `test_default_config_falls_back_to_v1_when_intervals_overlap`.
  - `test_report_files_contain_no_secret_values_or_gateway_host`.
  - `test_all_configs_receive_same_final_k_and_prompt_hash`.
- [ ] **Step 2: Run the tests; expect FAIL.**
- [ ] **Step 3: Implement the runner and report.**
- [ ] **Step 4: Run the tests; expect PASS.**
- [ ] **Step 5: Tuning on dev only.** Chunk sweep 256/512/1024 (overlap 64) for V1 first, then freeze; each change is one field, logged with its parent run; at most 3 rounds. Choose the primary judge (proposal: the API judge) and the default configuration from dev results before the held-out run.
- [ ] **Step 6: Freeze hyperparameters, run held-out once for every configuration, repeat one configuration 3 times for judge variance, write the report to `results/`.**
- [ ] **Step 7: Commit** `feat: add eval runner, final comparison and results`.

---

### Task 14: Security sweep, README and roadmap annotation

**Files:**
- Create: `README.md`, `docs/corpus.md` (finish), `.pre-commit-config.yaml`
- Modify: `AI-Engineer-Roadmap/docs/cores/03-RAG/07-project-docs-qa.md`
- Test: `tests/test_security_sweep.py`

**Interfaces:**
- Consumes everything above; produces no new public API.

- [ ] **Step 1: Write failing tests**
  - `test_repo_and_results_contain_no_token_value_or_gateway_host` (scan tracked files and `results/` using the runtime env values).
  - `test_services_bind_loopback` (API, Gradio launch args; document Postgres and Ollama bind settings in `docs/`).
  - `test_injection_fixture_document_does_not_change_abstention_contract` (end to end with a fake generator).
  - `test_no_framework_imports` (already exists; keep green).
- [ ] **Step 2: Run the tests; expect FAIL where not yet covered.**
- [ ] **Step 3: Add a secret scan to pre-commit** (for example gitleaks) and fix any findings; strip notebook outputs if notebooks exist.
- [ ] **Step 4: Write the README:** setup, commands, architecture diagram, citation contract, results table (real numbers only), sample citations, limitations (single author, single document, judge caveats), privacy note about the API judge, and the deploy-ready notes.
- [ ] **Step 5: Annotate the roadmap's Stage 3 checklist** in `07-project-docs-qa.md` with the approved deployment waiver, the 40–60 question set, and the threshold policy.
- [ ] **Step 6: Run the full suite** `uv run pytest -q`, then follow the README's setup commands from a clean checkout to confirm they work; expect all tests PASS.
- [ ] **Step 7: Commit** `docs: add README, security sweep and roadmap annotation`.

---

## Self-review notes

- **Spec coverage:** V1 (Tasks 3–8), V2 (Task 9), V3 (Tasks 10–13), UI and doc list (Task 8), security and privacy (Tasks 1, 5, 7, 8, 11, 12, 14), run metadata and log (Task 11), reporting rules (Task 13), roadmap annotation (Task 14). Deployment is deliberately absent, per the spec.
- **Human-dependent steps:** corpus choice (Task 2), writing the questions (Task 10), gateway and licence confirmation plus hand-labelling (Task 12), and the primary-judge confirmation (Task 13).
