# RAG Hybrid Retrieval + Cross-Encoder Rerank Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add an opt-in BM25 sparse leg fused with dense retrieval, and an opt-in local cross-encoder reranker. Each is exposed only if a held-out, matched-operating-point evaluation shows no recall loss and a statistically supported precision gain over the current dense pipeline. The dense pipeline stays the default and the fallback.

**Architecture:**
- **Index.** A second Qdrant collection, `nomad_knowledge_base_v2` (schema v2), holds a named dense vector and a named sparse `bm25` vector with Qdrant's `idf` modifier.
- **Migration.** Existing installs migrate by a resumable copy. The copy reuses each stored dense vector and computes the sparse vector from the stored `text` payload, so there is no Ollama re-embedding. Dual-writes start before the copy cursor moves. A two-way, id-based reconcile verifies the result. v1 is retained and dual-written until an admin drops it.
- **Hybrid search.** Dense and sparse legs run in one `queryBatch` call and are fused client-side with RRF (k=60). Every candidate gets a real cosine, so the existing floor scale is kept.
- **Reranker.** The cross-encoder is ONNX MiniLM-L6 via `onnxruntime-node`, with the model baked into the image. It replaces the heuristic order and floor with its own sigmoid-scale floor. If it fails, the turn falls back to the heuristic path.
- **Calibration and gate.** Floors and anchors are calibrated with seeded 5-fold cross-validation over offline candidate-pool dumps. The gate is scored only on held-out folds.

**Tech Stack:** AdonisJS 6 / TypeScript, Qdrant `qdrant/qdrant:v1.16`, `@qdrant/js-client-rest` 1.16.2 (`query`, `queryBatch`, `sparse_vectors.modifier: 'idf'`, `HasIdCondition`, `versionInfo()`; verified in the client's generated schema), `onnxruntime-node` 1.31.1 (ships `bin/napi-v6/linux/{x64,arm64}`), `@huggingface/tokenizers` 0.2.0, `node:test`.

**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (Phase 6, Goal 6). Review: `docs/superpowers/reviews/2026-12-06-6-rag-review.md` (disposition at the end of this plan).

## Global Constraints

- Ship only if the existing eval harness (`node ace eval:retrieval`, 99-question golden set) shows no recall loss and a precision gain. Keep the current pipeline as the fallback and a setting to switch. The exact pass rule is in Task 9.
- Anti-goal: no feature may need internet at runtime after its content is downloaded. The reranker model ships in the image.
- Anti-goal: never lock out an existing install on upgrade. Migrations are additive; v1 is untouched until an admin drops it.
- Anti-goal: never make the x86 + GPU AI path slower or less accurate.
  - With defaults (`dense`, reranker off, v1 index), the request path is unchanged, and Task 3 proves it on the v1 eval schema.
  - The v1 ingest path does no extra sparse work (R23).
- Every behaviour change is opt-in or invisible to existing installs.
- Tests are `node:test` unit specs in `admin/tests/unit/*.spec.ts`, run with `npm run test:unit` in `admin/`. Pure decision logic goes in `admin/app/utils/*`.
- Settings live in `KVStore`; a user-settable key must also be in `SETTINGS_KEYS` (`admin/constants/kv_store.ts`). Background work runs on BullMQ queues registered in `admin/commands/queue/work.ts`.
- `admin/constants/*.ts` is bundled into the browser (`inertia/pages/settings/models.tsx:15` imports `constants/ollama`), so it must never read `process.env`.
- **Phase 0 (fork distribution) is a prerequisite.** The Dockerfile model stage and the multi-arch build in Task 7 publish through the fork's own CI and registry, as set up in `plans/2026-12-06-0-fork-distribution.md`, not upstream Crosstalk's.
- **Phase 2 (ARM64 + Library mode) interaction:**
  - The reranker must load on arm64. `onnxruntime-node@1.31.1` ships `linux/arm64` (25 MB), and Task 7 verifies it in the arm64 image.
  - Library mode (no Qdrant/Ollama) must never import `onnxruntime-node`. It is loaded lazily, only when the reranker is enabled and used.
- Plans end with docs updates under `admin/docs/` and a README/FAQ line.
- `npm run test:unit` has 7 pre-existing failures (`admin/tests/eval/README.md`, "Implementation"). "Pass" means no new failures; use `npm run test:eval` and the named specs for a clean signal.

## Review Focus

1. **A query with no sparse tokens** ("What is it?") must give exactly the dense ordering. Tested in Task 1 (`buildSparseQueryVector` returns `null`; RRF with an empty list) and Task 2 (`effectiveRetrievalMode`).
2. **Migration under concurrent writes, crash or restart.** No point may be lost, resurrected or stale (`active`, `collection`), and migration must resume rather than dead-end. Tested in Task 2 (`decideReconcile`, `nextMigrationState`, `resumeDecision`, `mayCreateTarget`) and Task 4 (`runCopyPage` / `reconcilePass` interleaving tests with fakes).
3. **Reranker unavailable or slow** (missing model, ORT load failure, timeout). The turn uses the heuristic path. A turn that already timed out does not occupy the CPU queue for the next one. Tested in Task 6 (`applyRerankOrFallback`) and Task 7 (injected loader, queue drop).
4. **Hybrid selected while the index is v1 or migrating, or Qdrant is too old for the Query API.** Dense is used, the UI explains why, and nothing errors. Tested in Task 2 (`effectiveRetrievalMode`, `qdrantSupportsHybrid`).
5. **Accented, hyphenated or non-ASCII terms** ("TR-88", "café", "Ébola", "O2"). Documents and queries tokenize identically. The existing `extractKeywords` (`rag_service.ts:338-348`) turns "café" into "caf" and fuses newline-joined words. Tested in Task 1.

---

## File Structure

| File | Responsibility |
|---|---|
| `admin/app/utils/sparse_lexical.ts` (create) | Tokenizer, FNV-1a hashing, BM25 sparse vectors, RRF. Pure. |
| `admin/app/utils/rag_index_routing.ts` (create) | Index state machine, read/write routing, create permissions, resume, reconcile and preflight decisions, effective mode, search-option picking. Pure. |
| `admin/app/utils/rag_index_copy.ts` (create) | `runCopyPage`, `reconcilePass`, with injected Qdrant/KV dependencies so they can be unit-tested with fakes. |
| `admin/app/utils/source_diversity.ts` (create) | `applySourceDiversity`, moved out of `RagService` (body unchanged) so the offline gate simulation runs the same code. |
| `admin/app/utils/rerank_score.ts` (create) | `fitPairToLength` (tokenizer-agnostic), `padBatch`, `sigmoid`, floor mapping, rerank-or-fallback. Pure. |
| `admin/app/utils/eval/cv_gate.ts` (create) | Seeded stratified folds, offline floor simulation, the calibration rule, paired bootstrap, gate decision. Pure. |
| `admin/app/utils/rag_retrieval_settings.ts` (create) | Cached KV resolvers for `rag.retrievalMode` and `rag.reranker`. |
| `admin/app/services/rag_index_migration_service.ts`, `admin/app/jobs/migrate_rag_index_job.ts` (create) | Migration orchestration and the BullMQ job. |
| `admin/app/services/cross_encoder_service.ts` (create) | ORT session and tokenizer; owns the server-only model directory. |
| `admin/commands/rag/migrate_index.ts`, `admin/commands/rag/rerank_bench.ts`, `admin/commands/eval/gate.ts` (create) | CLIs. |
| `admin/scripts/fetch_reranker_model.sh` (create) | Pinned, checksummed model fetch. |
| `admin/tests/eval/corpus/long-*.md`, `admin/tests/eval/goldens/long_chunks.jsonl` (create) | Multi-chunk and late-answer fixtures. |
| Modified | `rag_service.ts`, `rag_pipeline_service.ts`, `eval_retrieval_service.ts`, `commands/eval/retrieval.ts`, `commands/queue/work.ts`, `constants/ollama.ts`, `constants/kb_collections.ts`, `constants/kv_store.ts`, `types/rag.ts`, `types/kv_store.ts`, `validators/settings.ts`, `system_service.ts`, `settings_controller.ts`, `rag_controller.ts`, `start/routes.ts`, `inertia/pages/settings/models.tsx`, `Dockerfile`, `admin/package.json`, docs. |

---

### Task 1: Lexical scoring utils (tokenizer, BM25 sparse vectors, RRF)

**Files:**
- Create: `admin/app/utils/sparse_lexical.ts`
- Modify: `admin/constants/ollama.ts` (append after `RAG_MIN_RELEVANCE_PRESETS`)
- Test: `admin/tests/unit/sparse_lexical.spec.ts`

**Interfaces:**
- Consumes: `removeStopwords`, `eng` from `stopword@3.1.5`.
- Produces:
  - `SPARSE_TOKENIZER_VERSION = 1`
  - `type SparseVector = { indices: number[]; values: number[] }`
  - `tokenizeForSparse(text: string): string[]`
  - `hashToken(token: string): number`
  - `buildSparseDocVector(text: string, title?: string): SparseVector | null`
  - `buildSparseQueryVector(query: string): SparseVector | null`
  - `reciprocalRankFusion<T>(lists: T[][], keyOf: (item: T) => string, k?: number): Array<{ key: string; item: T; score: number; ranks: (number | null)[] }>`
  - Constants `RAG_BM25_K1 = 1.2`, `RAG_BM25_B = 0.75`, `RAG_BM25_AVG_DOC_LEN = 256`, `RAG_RRF_K = 60`

Decisions:
- **`extractKeywords` is neither reused nor changed.** It feeds the heuristic boosts `RAG_MIN_FINAL_SCORE` was calibrated on.
- **Tokenizer pipeline:**
  - `NFKD`, then strip `\p{M}`, then lowercase.
  - Split on `/[^\p{L}\p{N}]+/u`.
  - Drop `eng` stopwords.
  - Keep tokens of length 2–40.
  - No stemming in version 1.
- **Document values** are `tf*(k1+1)/(tf + k1*(1-b+b*dl/avgdl))`. Title tokens are prepended once. Hash collisions are summed, so indices stay unique.
- **Query values** are 1.0 per unique token; Qdrant applies IDF at query time.
- **RRF** uses 1-based ranks and `Σ 1/(k+rank)`. Ties break by first-list rank, then first-list order.

- [ ] **Step 1: Write the failing tests**:

```ts
test('tokenize folds accents, splits hyphens, keeps 2-char tokens, drops stopwords', () => {
  assert.deepEqual(tokenizeForSparse('How do I fix the TR-88 café pump? O2 levels!'),
    ['fix', 'tr', '88', 'cafe', 'pump', 'o2', 'levels'])
})
test('tokenize splits on newlines', () => assert.deepEqual(tokenizeForSparse('boil\nwater'), ['boil', 'water']))
test('tokenize keeps non-Latin letters', () => assert.deepEqual(tokenizeForSparse('Ébola вода'), ['ebola', 'вода']))
test('hashToken is FNV-1a 32-bit unsigned', () => {
  assert.equal(hashToken('boil'), 3835836635); assert.equal(hashToken('water'), 1237752336); assert.equal(hashToken('88'), 2583803629)
})
test('doc vector: tf=1 at avg length → 1.0; tf=2 → 1.375', () => { /* 'water boil boil' + 253 filler tokens x0..x252 */ })
test('doc vector: twice the average length, tf=1 → 2.2/3.1 (±1e-6)', () => { /* 512 tokens */ })
test('doc vector includes title tokens; indices unique; values finite', () => {})
test('query vector is unique tokens at 1.0', () => {
  assert.deepEqual(buildSparseQueryVector('boil boil water'), { indices: [hashToken('boil'), hashToken('water')], values: [1, 1] })
})
test('query vector is null when nothing survives', () => {
  assert.equal(buildSparseQueryVector('What is it?'), null); assert.equal(buildSparseQueryVector('   '), null)
})
test('RRF: first in both lists scores 2/61; ranks recorded', () => {
  const out = reciprocalRankFusion([['a', 'b'], ['a', 'c']], (x) => x)
  assert.equal(out[0].key, 'a'); assert.ok(Math.abs(out[0].score - 2 / 61) < 1e-12)
  assert.deepEqual(out.find((r) => r.key === 'c')!.ranks, [null, 2])
})
test('RRF with an empty second list reproduces the first list', () => {
  assert.deepEqual(reciprocalRankFusion([['a', 'b', 'c'], []], (x) => x).map((r) => r.key), ['a', 'b', 'c'])
})
test('RRF ties break toward the first list', () => {
  assert.deepEqual(reciprocalRankFusion([['a', 'b'], ['b', 'a']], (x) => x).map((r) => r.key), ['a', 'b'])
})
```

- [ ] **Step 2: Run and confirm FAIL.** `cd admin && node --import ts-node-maintained/register/esm --test tests/unit/sparse_lexical.spec.ts` should report module not found.
- [ ] **Step 3: Implement the exports and constants.**
- [ ] **Step 4: Run and confirm PASS.**
- [ ] **Step 5: Commit** with `git commit -m "feat(rag): BM25 sparse tokenizer and RRF fusion utils"`.

---

### Task 2: Index routing and migration decisions

**Files:**
- Create: `admin/app/utils/rag_index_routing.ts`
- Modify: `admin/constants/kb_collections.ts` (add `KB_EVAL_PHYSICAL_COLLECTION_V2 = 'nomad_eval_kb'` and `KB_EVAL_PHYSICAL_COLLECTION_V1 = 'nomad_eval_kb_v1'`)
- Test: `admin/tests/unit/rag_index_routing.spec.ts`

**Interfaces:**
- Consumes: `SparseVector` from Task 1.
- Produces:
  - Types and constants:
    - `type IndexSchema = 'v1' | 'v2'`
    - `type IndexState = 'v1' | 'migrating' | 'v2_retaining_v1' | 'v2'`
    - `type CollectionTarget = { name: string; schema: IndexSchema }`
    - `type RetrievalMode = 'dense' | 'hybrid'`
    - `V1_COLLECTION = 'nomad_knowledge_base'`, `V2_COLLECTION = 'nomad_knowledge_base_v2'`, `DENSE_VECTOR_NAME = 'dense'`, `SPARSE_VECTOR_NAME = 'bm25'`
  - State and routing:
    - `parseIndexState(raw): IndexState | null`
    - `initialIndexState(probe: { ok: true; v1Exists: boolean } | { ok: false }, defaultMode: RetrievalMode): { state: IndexState; persist: boolean }`
    - `routeCollections(state): { read: CollectionTarget; writes: CollectionTarget[] }`
    - `routeForTag(tag: string | undefined, state: IndexState, evalSchema: IndexSchema): { read; writes }`
    - `mayCreateTarget(target: CollectionTarget, state: IndexState): boolean`
    - `nextMigrationState(state, event: 'start' | 'resume' | 'copied_and_verified' | 'drop_old' | 'rollback'): IndexState | { error: string }`
  - Migration decisions:
    - `type MigrationProgress = { generation: number; offset: string | null; copied: number; total: number; startedAt: string; error: string | null }`
    - `resumeDecision(state: IndexState, progress: MigrationProgress | null, v2Exists: boolean): { action: 'fresh' } | { action: 'resume'; offset: string | null } | { action: 'none'; reason: string }`
    - `type ReconcilePayload = { active: unknown; collection: unknown }`
    - `decideReconcile(page: Array<{ id: string; v1: ReconcilePayload | null; v2: ReconcilePayload | null }>): { copyToV2: string[]; deleteFromV2: string[]; fixPayload: Array<{ id: string; payload: { active: boolean; collection: string | null } }> }`
    - `decideMigrationPreflight(input: { points: number; v1DiskBytes: number | null; freeBytes: number; denseRamBytesPerCopy: number; memAvailableBytes: number }): { ok: boolean; neededBytes: number; denseOnDisk: boolean; reason: string | null }`
  - Mode and options:
    - `qdrantSupportsHybrid(version: string): boolean`
    - `effectiveRetrievalMode(requested: RetrievalMode, readSchema: IndexSchema, hasSparseQuery: boolean, qdrantOk: boolean): RetrievalMode`
    - `pointVectors(schema: IndexSchema, dense: number[], sparse: SparseVector | null): number[] | Record<string, number[] | SparseVector>`
    - `parseRetrievalMode(raw, fallback)`, `parseRerankerEnabled(raw)`
    - `type SearchOptions = { mode?: RetrievalMode; rerank?: boolean; minRerankScore?: number; sparseRescue?: boolean }`
    - `pickSearchOptions(opts: { retrievalMode?: RetrievalMode; reranker?: boolean }, stored: { retrievalMode: RetrievalMode; reranker: boolean }): SearchOptions`

Decisions:
- **A new collection is required.** In Qdrant 1.16, `UpdateCollection.sparse_vectors` only modifies existing sparse vectors. v1 has an unnamed dense vector (`rag_service.ts:164-170`).
- **State table** (reads / writes):

  | State | Reads | Writes |
  |---|---|---|
  | `v1` | v1 | v1 |
  | `migrating` | v1 | v1+v2 |
  | `v2_retaining_v1` | v2 | v1+v2 |
  | `v2` | v2 | v2 |

- **Transitions:**
  - `start`: v1→migrating. The service resets progress and increments `generation`.
  - `resume`: migrating→migrating.
  - `copied_and_verified`: migrating→v2_retaining_v1.
  - `drop_old`: v2_retaining_v1→v2.
  - `rollback`: migrating|v2_retaining_v1→v1.
  - Anything else returns `{ error }`.
- **`mayCreateTarget`.** v1 may be created only in state `v1`. v2 may be created only in `migrating` or `v2`. A write to a collection that may not be created and is missing is skipped and logged. This makes a crash between "state written" and "collection deleted" safe (R6).
- **`initialIndexState`:**
  - A failed probe returns `{ state: 'v1', persist: false }`.
  - If v1 exists, return `'v1'`.
  - Otherwise return `'v2'` only when `defaultMode === 'hybrid'`, else `'v1'`.
  - `persist` is true only when the probe succeeded (R17).
- **`resumeDecision`:**
  - `fresh` when the state is `migrating` and there is no progress or V2 is missing.
  - `resume` with the stored offset otherwise.
  - `none` for any state other than `migrating`.
- **`decideReconcile`** is two-way and compares `active` and `collection` (R2, R3):
  - v1 present, v2 missing: copy to v2.
  - v2 present, v1 missing: delete from v2.
  - Both present but `active !== false` differs or `collection ?? null` differs: fix the payload with v1's values.
- **Preflight:**
  - `perPoint = v1DiskBytes ? v1DiskBytes / points : 12_000`, and `neededBytes = ceil(points * perPoint * 1.5)` (1.5 covers optimizer merge headroom).
  - `denseOnDisk = memAvailableBytes < denseRamBytesPerCopy * 1.5`, where the service computes `denseRamBytesPerCopy = points * 768 * 4 * 1.2`. When it is true, v2 is created with `vectors.dense.on_disk = true` instead of refusing (R7).
  - `ok` when `freeBytes >= neededBytes`.
- **`qdrantSupportsHybrid`** returns true for semver ≥ 1.10.0. `effectiveRetrievalMode` returns `'hybrid'` only when it is requested, the read schema is v2, the query has sparse tokens and `qdrantOk` is true.

- [ ] **Step 1: Write the failing tests** (exact values):
  - `routeCollections` for all 4 states, per the table above.
  - `routeForTag(KB_EVAL_COLLECTION,'v1','v2').read` is `{ name: 'nomad_eval_kb', schema: 'v2' }`, and with `'v1'` it is `nomad_eval_kb_v1`/v1. `routeForTag('recipes','migrating','v2')` equals `routeCollections('migrating')`.
  - `mayCreateTarget(V1,'v2_retaining_v1') === false`, `mayCreateTarget(V2,'v1') === false`, `mayCreateTarget(V2,'migrating') === true`.
  - `nextMigrationState('migrating','start')` is an error, `('migrating','resume') === 'migrating'`, `('v2','rollback')` is an error.
  - `initialIndexState({ ok: false }, 'hybrid')` deep-equals `{ state: 'v1', persist: false }`, and `({ ok: true, v1Exists: false }, 'hybrid')` deep-equals `{ state: 'v2', persist: true }`.
  - `resumeDecision('migrating', null, false).action === 'fresh'`; `resumeDecision('migrating', { …offset: 'abc'… }, true)` deep-equals `{ action: 'resume', offset: 'abc' }`; `resumeDecision('v1', …).action === 'none'`.
  - `decideReconcile`:
    - `[{id:'a',v1:{active:true,collection:'x'},v2:null}]` gives `copyToV2: ['a']`.
    - `[{id:'b',v1:null,v2:{…}}]` gives `deleteFromV2: ['b']`.
    - `[{id:'c',v1:{active:true,collection:'new'},v2:{active:true,collection:'old'}}]` gives `fixPayload: [{id:'c',payload:{active:true,collection:'new'}}]`.
    - `{active:undefined}` against `{active:true}` gives no fix.
  - `decideMigrationPreflight`:
    - `{points: 1_000_000, v1DiskBytes: 8e9, freeBytes: 10e9, denseRamBytesPerCopy: 3.6864e9, memAvailableBytes: 4e9}` gives `{ ok: false, neededBytes: 12_000_000_000, denseOnDisk: true }`.
    - `v1DiskBytes: null` uses 12 000 B per point.
  - `qdrantSupportsHybrid('1.9.7') === false`, `('1.16.3') === true`, `('garbage') === false`.
  - `effectiveRetrievalMode`: `('hybrid','v1',true,true)` is `'dense'`; `('hybrid','v2',false,true)` is `'dense'`; `('hybrid','v2',true,false)` is `'dense'`; `('hybrid','v2',true,true)` is `'hybrid'`.
  - `pointVectors('v2',[0.1],null)` deep-equals `{ dense: [0.1] }`.
  - `pickSearchOptions({}, {retrievalMode:'hybrid',reranker:true})` deep-equals `{ mode: 'hybrid', rerank: true }`; explicit options win.
  - `parseRetrievalMode('bogus','dense') === 'dense'`; `parseRerankerEnabled('yes') === false`.
- [ ] **Step 2: Run and confirm FAIL. Step 3: Implement. Step 4: Run and confirm PASS.**
- [ ] **Step 5: Commit** with `git commit -m "feat(rag): index schema routing and migration decisions"`.

---

### Task 3: Schema v2 collection and per-write routing in RagService

**Files:**
- Modify: `admin/app/services/rag_service.ts`:
  - `_ensureCollection` (150-212)
  - `embedAndStoreText` (350-532)
  - `searchSimilarDocuments` (956-1186)
  - all 41 `RagService.CONTENT_COLLECTION_NAME` uses
  - `countChunksInCollection` (1721), `deleteCollectionPoints` (1739)
  - `resetAndRebuild` (2717-2790)
- Modify: `admin/types/kv_store.ts` (add `'rag.indexState': 'string'` and `'rag.indexMigration': 'string'`; not in `SETTINGS_KEYS`), `admin/types/rag.ts` (add `id: string` to `RAGResult`), `admin/commands/eval/corpus.ts` and `commands/eval/retrieval.ts` (`--eval-schema=v1|v2`, default `v1`), `admin/tests/eval/README.md`

**Interfaces:**
- Consumes: Task 1 `buildSparseDocVector`. Task 2 routing, `mayCreateTarget`, `initialIndexState`, `pointVectors`, `qdrantSupportsHybrid`.
- Produces on `RagService`:
  - `getIndexState(): Promise<IndexState>`: persists only per `initialIndexState(...).persist`.
  - `private _routing(tag?: string): Promise<{ read; writes }>`: re-reads KV `rag.indexState` on every call (no cache), so a state change takes effect at the next write.
  - `private _ensureTarget(target, state): Promise<boolean>`: returns `false` and does not create when `!mayCreateTarget` and the collection is missing. v2 is created with `{ vectors: { dense: { size: 768, distance: 'Cosine', on_disk?: boolean } }, sparse_vectors: { bm25: { modifier: 'idf', index: { on_disk: true } } } }` plus the existing payload indexes and backfill.
  - `getQdrantVersionOk(): Promise<boolean>`: `versionInfo()` combined with `qdrantSupportsHybrid`, cached for the process.
  - `RAG_DEFAULT_RETRIEVAL_MODE: RetrievalMode = 'dense'` in `constants/ollama.ts`.

Decisions:
- **Routing is resolved immediately before each Qdrant write call** (upsert, setPayload, delete), not at method entry (R2). An embed job that spent minutes in Ollama therefore writes to whatever the state is at upsert time.
- **Sparse vectors are built only when `writes` contains a v2 target** (R23). Each upsert builds one point per target with the same UUID. Search results map `result.id` into `RAGResult.id`.
- **Search.** A v2 read uses `qdrant.query(name, { query: vec, using: 'dense', limit, score_threshold, filter, with_payload: true })`. A v1 read keeps `qdrant.search` byte-for-byte.
- **Eval physical isolation** (`routeForTag`). Qdrant IDF statistics are collection-wide and ignore filters, so eval points must not share a collection with user content. `--eval-schema` chooses `nomad_eval_kb_v1` (v1 schema, the production-default code path, R13) or `nomad_eval_kb` (v2). `deleteCollectionPoints(KB_EVAL_COLLECTION)` also removes legacy tagged eval points from the user collections. `EXCLUDE_EVAL_FILTER` stays.
- **`resetAndRebuild`** refuses while the state is `migrating` (R6). Otherwise it drops both user collections and restarts from `initialIndexState`.
- **Corpus fingerprint inputs are unchanged.** The report params record `evalSchema`.
- On large v2 collections, dense results are HNSW-approximate and can differ slightly from v1. Only the full-scan-sized eval collection is identical (R24); the docs say so.

- [ ] **Step 1: Record the pre-change reference** with `node ace eval:corpus --ingest && node ace eval:retrieval --report`. Keep the path as `REF.json`. Note whether it equals the committed baseline; it may not, because of the machine and Ollama build (R14).
- [ ] **Step 2: Implement.**
- [ ] **Step 3: Verify both schemas against `REF.json`:**

```bash
node ace eval:corpus --ingest --eval-schema=v1 && node ace eval:retrieval --eval-schema=v1 --report   # → V1.json
node ace eval:corpus --ingest --eval-schema=v2 && node ace eval:retrieval --eval-schema=v2 --report   # → V2.json
node ace eval:compare REF.json V1.json --tolerance=0 --verbose
node ace eval:compare REF.json V2.json --tolerance=0 --verbose
```
Expected: both exit 0 with no metric difference, and `nomad_knowledge_base` holds no `__nomad_eval__` points afterwards.
- [ ] **Step 4: Smoke-test the v1 user paths.** Upload, toggle, move collection and delete. Then run `npm run test:unit` and confirm there are no new failures.
- [ ] **Step 5: Update the README "Isolation" section** to describe physical eval collections, why IDF forces them, and `--eval-schema`.
- [ ] **Step 6: Commit** with `git commit -m "feat(rag): schema-v2 collection, per-write routing, physically isolated eval collections"`.

---

### Task 4: v1→v2 migration (copy, reconcile, job, command, API)

**Files:**
- Create: `admin/app/utils/rag_index_copy.ts`, `admin/app/services/rag_index_migration_service.ts`, `admin/app/jobs/migrate_rag_index_job.ts`, `admin/commands/rag/migrate_index.ts`
- Modify: `admin/commands/queue/work.ts:190-214` (register handler and queue; `getStallOptionsForQueue`), `admin/app/utils/queue_stall_options.ts` (entry for the new queue), `admin/app/controllers/rag_controller.ts`, `admin/start/routes.ts` (`/api/rag` group), `admin/start/` boot preload or the existing queue-boot hook (re-dispatch when the state is `migrating`)
- Test: `admin/tests/unit/rag_index_copy.spec.ts`

**Interfaces:**
- Consumes: Task 2 `decideReconcile`, `resumeDecision`, `nextMigrationState`, `decideMigrationPreflight`, `pointVectors`. Task 1 `buildSparseDocVector`. Task 3 `_ensureTarget`, `getQdrantVersionOk`.
- Produces:
  - `type CopyDeps = { scrollV1(offset: string | null, limit: number): Promise<{ points: Array<{ id: string; vector: number[]; payload: Record<string, unknown> }>; next: string | null }>; upsertV2(points: unknown[]): Promise<void>; retrieve(collection: 'v1' | 'v2', ids: string[]): Promise<Map<string, ReconcilePayload>>; scrollIds(collection: 'v1' | 'v2', offset: string | null, limit: number): Promise<{ ids: string[]; next: string | null }>; deleteV2(ids: string[]): Promise<void>; setPayloadV2(id: string, payload: object): Promise<void>; saveProgress(p: MigrationProgress): Promise<void>; currentState(): Promise<IndexState> }`
  - `runCopyPage(deps: CopyDeps, progress: MigrationProgress): Promise<{ progress: MigrationProgress; done: boolean; aborted: boolean }>`: aborts if `currentState() !== 'migrating'`.
  - `reconcilePass(deps: CopyDeps): Promise<{ copied: number; deleted: number; fixed: number }>`: walks v1 ids, then v2 ids, in pages of 1024 and applies `decideReconcile`.
  - Service methods:
    - `start()`: preflight, then `start`, then reset progress, then create V2 with `optimizers_config.indexing_threshold: 0`, then dispatch.
    - `resume()`, `runToCompletion(onProgress?)`, `status()`
    - `dropOld()`: state `v2` first, then `deleteCollection(V1)`.
    - `rollback()`: state `v1` first, then wait up to 60 s until the job is not active, then `deleteCollection(V2)`, then clear `rag.indexMigration`.
  - Routes:
    - `GET /api/rag/index-migration`
    - `POST /api/rag/index-migration/{start,resume,drop-old,rollback}`
  - CLI: `node ace rag:migrate-index [--status|--resume|--drop-old|--rollback] [--foreground]`

Decisions:
- **Order of operations:**
  1. Dual-write starts at `start`, before the cursor moves.
  2. The copy is idempotent by point id.
  3. After the cursor finishes, restore the HNSW `indexing_threshold` (Qdrant default) on V2.
  4. Run `reconcilePass` until a pass reports 0 copied, 0 deleted and 0 fixed, up to 5 passes.
  5. A clean pass is the verification; there is no count comparison (R2).
  6. If 5 passes do not converge (constant heavy ingest), record the error and stay `migrating`. `resume` reruns the reconcile loop. Rollback is never the only exit.
- **Job:**
  - Queue `rag-index-migration`, concurrency 1.
  - jobId `rag-index-migration-<generation>`, with `removeOnComplete: true` and `removeOnFail: true`, so re-dispatch is never silently deduplicated (R4).
  - Stall options: `maxStalledCount: 0` and `LONG_LOCK_DURATION`. A stall fails the job rather than starting a second concurrent copier. The boot hook re-dispatches with `resume` when the state is `migrating` and no job is active or waiting.
  - `--foreground` runs `runToCompletion` inline. After a restart, `--resume` continues (R5).
- **Guards:**
  - `start` requires `getQdrantVersionOk()`.
  - `dropOld` and `start` do not wait for the embed queue; per-write routing and `mayCreateTarget` make them safe (R20).
  - Only `rollback` waits for the migration job.
- **Disk and RAM:**
  - Free bytes come from `getFreeBytes` (`image_disk_preflight.ts:29`).
  - `v1DiskBytes` comes from a recursive size of `/app/storage/qdrant/collections/nomad_knowledge_base`; the admin container mounts storage at `/app/storage`. If that read fails, the value is `null`.
  - `memAvailableBytes` comes from `systeminformation` `mem().available`.
- **Cost:** no Ollama calls. The job logs points/s, which Step 4 records.

- [ ] **Step 1: Write the failing interleaving tests** with in-memory fakes of `CopyDeps`:
  - A point written to v1 with an id below the cursor after its page was copied: after `reconcilePass`, it is present in v2.
  - A point deleted from both collections between scroll and upsert (resurrected in v2): `reconcilePass` deletes it.
  - `collection` changed in v1 after the page was read: `reconcilePass` fixes it in v2.
  - `currentState()` returns `'v1'` mid-run (rollback): `runCopyPage` returns `aborted: true` and does not upsert.
  - Restart: `runCopyPage` with stored offset `'p2'` scrolls from `'p2'`, not from `null`.
  - A clean second pass returns `{ copied: 0, deleted: 0, fixed: 0 }`.
- [ ] **Step 2: Run and confirm FAIL.** `node --import ts-node-maintained/register/esm --test tests/unit/rag_index_copy.spec.ts`
- [ ] **Step 3: Implement `rag_index_copy.ts`**, then the service, job, `work.ts` registration, stall entry, boot re-dispatch, routes and CLI. Routes use the same guard as `/reset-and-rebuild`; they are admin-only if Phase 1 auth is present.
- [ ] **Step 4: Run and confirm PASS.** Then verify on a dev stack holding 10k+ chunks:
  1. Run `node ace rag:migrate-index`, which goes through the queue.
  2. While it runs, kill `nomad_admin`.
  3. After it restarts, the job must resume. Expected end state: `v2_retaining_v1`, a final clean reconcile pass, and points/s recorded.
  4. `--rollback` should give `v1` with V2 gone.
  5. Re-run `start`; it is not deduplicated.
  6. `--drop-old` should give `v2` with V1 gone, and chat should still work.
- [ ] **Step 5: Commit** with `git commit -m "feat(rag): resumable two-way-reconciled v1→v2 index migration"`.

---

### Task 5: Hybrid search path, retrieval-mode setting, eval flag

**Files:**
- Create: `admin/app/utils/rag_retrieval_settings.ts`, `admin/app/utils/source_diversity.ts`
- Modify:
  - `admin/app/services/rag_service.ts` (`searchSimilarDocuments`; `applySourceDiversity` moves to the util with its body unchanged)
  - `admin/types/rag.ts` (`StageEntry`, `RetrievalStages`, `PipelineOptions`, `PipelineTrace`, new `RetrievalOut`)
  - `admin/types/kv_store.ts` (`'rag.retrievalMode': 'string'`, `'rag.reranker': 'boolean'`)
  - `admin/constants/kv_store.ts` (add both to `SETTINGS_KEYS`)
  - `admin/app/validators/settings.ts`, `admin/app/services/system_service.ts:960` (cache invalidation), `admin/app/services/rag_pipeline_service.ts:139-160`
  - `admin/app/services/eval_retrieval_service.ts`, `admin/commands/eval/retrieval.ts`, `admin/constants/ollama.ts`

**Interfaces:**
- Consumes: Task 1 `buildSparseQueryVector`, `reciprocalRankFusion`. Task 2 `effectiveRetrievalMode`, `pickSearchOptions`, `SearchOptions`. Task 3 `_routing`, `getQdrantVersionOk`.
- Produces:
  - **Search signature.** The **8th** parameter of `searchSimilarDocuments(query, limit, scoreThreshold, collection?, stagesOut?, minFinalScore = 0, floorOut?, options?: SearchOptions, retrievalOut?: RetrievalOut)` is `options`, and `retrievalOut` is a new 9th sink.
    - `type RetrievalOut = { mode: RetrievalMode; rerankUsed: boolean; rerankFallbackReason: string | null; rerankMs: number; sparseOnlySurvivors: number }`
  - **Stage types.** `StageEntry` gains `id?`, `sparseScore?`, `rrfScore?`, `rerankScore?`, `gateScore?` and `rankScore?`. `RetrievalStages` gains `sparse?`, `fused?` and `crossEncoded?`.
  - **Pipeline types.** `PipelineOptions` gains `retrievalMode?` and `reranker?`. `PipelineTrace` gains `retrievalMode`, `rerankUsed`, `rerankFallbackReason` and `timings.rerankMs`.
  - **Settings helpers:** `resolveRetrievalMode()`, `resolveRerankerEnabled()`, `invalidateRetrievalSettingsCache()`.
  - `applySourceDiversity<T extends { finalScore: number; document_id?: string; source?: string }>(results: T[]): T[]` in `source_diversity.ts`.
  - **Constants:** `RAG_HYBRID_LEG_MULTIPLIER = 3`, `RAG_SPARSE_RESCUE_TOP_N = 3`, and `RAG_SPARSE_RESCUE_MIN_COSINE`. The last is a placeholder of `0.45` until Task 9 calibrates it.
  - **Eval flags:** `--retrieval-mode=dense|hybrid` and `--sparse-rescue`. Report params gain `retrievalMode`, `reranker`, `sparseRescue`, `sparseTokenizerVersion`, `suite` and `evalSchema`.

Hybrid algorithm. It runs only when the read schema is v2 and `effectiveRetrievalMode(...) === 'hybrid'`:
1. **One `queryBatch`** with a dense request (`using: 'dense'`, `score_threshold`, limit `limit*3`) and a sparse request (`using: 'bm25'`, the same filter, limit `limit*3`, no threshold).
2. **Real cosines for sparse-only hits.** Fetch them with one `query(..., { query: vec, using: 'dense', filter: { must: [{ has_id: ids }, …sameFilter] }, limit: ids.length })`.
3. **Heuristic rerank.** `rerankResults` produces `finalScore` for every candidate, unchanged. That is the dense order. The sparse order is the sparse leg's order.
4. **Fusion.** RRF over (dense order, sparse order), keyed by `id`.
5. **Gate.**
   - `gateScore = finalScore`; candidates with `gateScore >= minFinalScore` survive.
   - **Sparse rescue, only when `options.sparseRescue`:** a sparse-only hit with sparse rank ≤ `RAG_SPARSE_RESCUE_TOP_N` and cosine ≥ `RAG_SPARSE_RESCUE_MIN_COSINE` also survives.
   - Count the sparse-only survivors in `retrievalOut.sparseOnlySurvivors`.
6. **Order, diversity and output.** The diversity penalty is applied to the RRF score (`rankScore`); the scale doesn't matter because the penalty is multiplicative. The returned `score` stays `finalScore`. `metadata` adds `sparse_score` and `rrf_score`. The stages record every score.

Dense mode and v1 reads keep today's path. `stagesOut.candidates` always records `id`, `gateScore` and `rankScore`, so Task 9 can replay the floor offline.

**Expected effect (R8, re-derived).** The heuristic adds at most 0.1+0.075+0.1 = 27.5% of a candidate's cosine (`rag_service.ts:1229, 1250, 1275`). A sparse-only hit therefore needs cosine ≥ 0.62/1.275 ≈ 0.486 to clear Balanced. Sparse-only hits, by construction, rank below the 15th dense hit on cosine, and the exact-term rescues hybrid exists for are the lowest-cosine ones. **Without rescue, C1's expected gain is reordering inside the dense survivor set.** Sparse rescue is the variant (C1r) that can add lexical recall. Both are gated in Task 9, and `sparseOnlySurvivors` is reported so the effect is visible.

- [ ] **Step 1: Write the failing tests:**
  - New `tests/unit/settings_rag_retrieval.spec.ts`:
    - `validateSettingValue('rag.retrievalMode', 'bm25')` returns exactly `Retrieval method must be "dense" or "hybrid".`; `'dense'`, `'hybrid'` and `''` return null.
    - `updateSettingSchema` accepts `{ key: 'rag.retrievalMode', value: 'hybrid' }` and `{ key: 'rag.reranker', value: true }`.
    - `updateSettingSchema` **rejects** `{ key: 'rag.indexState', value: 'v2' }` (R10).
  - `tests/unit/source_diversity.spec.ts`: two results from one source at 0.9 and 0.8, and one from another source at 0.7, come out as `[0.9, 0.7, 0.68]` (the second same-source result is 0.8 × 0.85).
- [ ] **Step 2: Run and confirm FAIL. Step 3: Implement.**
  - Pipeline: `pickSearchOptions(opts, { retrievalMode: await resolveRetrievalMode(), reranker: await resolveRerankerEnabled() })`.
  - Eval: defaults come from constants, never from KV.
  - Ablation: add the rows "sparse only" and "+ RRF fusion".
- [ ] **Step 4: Run and confirm PASS** (`npm run test:eval` plus the new specs).
- [ ] **Step 5: Run the eval in all three modes:**

```bash
node ace eval:retrieval --eval-schema=v2 --report                       # dense; must equal V2.json from Task 3
node ace eval:retrieval --eval-schema=v2 --retrieval-mode=hybrid --ablate --report
node ace eval:retrieval --eval-schema=v2 --retrieval-mode=hybrid --sparse-rescue --verbose
```
Expected: dense is unchanged, `unresolvedChunks = 0`, and the sparse-only survivor counts are printed.
- [ ] **Step 6: Commit** with `git commit -m "feat(rag): hybrid dense+BM25 retrieval with client-side RRF"`.

---

### Task 6: Cross-encoder scoring utils

**Files:**
- Create: `admin/app/utils/rerank_score.ts`
- Modify: `admin/constants/ollama.ts` (browser-safe constants only)
- Test: `admin/tests/unit/rerank_score.spec.ts`

**Interfaces:**
- Produces:
  - `type PairEncoder = (q: string, p: string) => { ids: number[]; tokenTypeIds: number[] }`
  - `fitPairToLength(encode: PairEncoder, query: string, passage: string, maxLen: number): { ids: number[]; tokenTypeIds: number[]; truncated: boolean }`
  - `padBatch(rows: Array<{ ids: number[]; tokenTypeIds: number[] }>, padId: number): { inputIds: BigInt64Array; attentionMask: BigInt64Array; tokenTypeIds: BigInt64Array; dims: [number, number] }`
  - `sigmoid(x: number): number`
  - `mapFloorToRerankScale(floor: number, anchors: ReadonlyArray<readonly [number, number]>): number`
  - `resolveRerankFloor(minFinalScore: number, override: number | undefined, anchors): number`
  - `applyRerankOrFallback<T>(candidates: T[], outcome: { ok: true; scores: number[] } | { ok: false; reason: string }, floor: number): { mode: 'reranked'; kept: Array<T & { rerankScore: number }>; belowFloor: number } | { mode: 'fallback'; reason: string }`
  - Browser-safe constants:
    - `RAG_RERANK_MODEL_ID = 'Xenova/ms-marco-MiniLM-L-6-v2'` (subject to the Task 7 licence precondition)
    - `RAG_RERANK_MAX_LENGTH = 512`, `RAG_RERANK_CANDIDATES = 15`, `RAG_RERANK_TIMEOUT_MS = 4000`
    - `RAG_RERANK_FLOOR_ANCHORS`: placeholder `[[0,0],[0.55,0.05],[RAG_MIN_FINAL_SCORE,0.2],[0.66,0.4],[1,1]]`, marked uncalibrated
    - **No `process.env` here** (R9).

Decisions:
- **`fitPairToLength` is tokenizer-agnostic (R15).** It is driven by the tokenizer's own `encode(q, { text_pair: p, return_token_type_ids: true })` post-processor, so swapping models only changes the model ID.
  1. If the encoded pair is longer than `maxLen`, shrink the passage's characters by the ratio `(maxLen - qOnlyLen) / (len - qOnlyLen)` and retry, up to 3 times.
  2. If it is still too long, hard-slice the ids to `maxLen - 1` and re-append the final id (SEP or `</s>`).
- **Placement.**
  - The cross-encoder replaces the heuristic order and floor.
  - It runs on the top `RAG_RERANK_CANDIDATES` of the pre-rerank order: heuristic order in dense mode, RRF order in hybrid.
  - The floor is `resolveRerankFloor(minFinalScore, options.minRerankScore, anchors)`, so the user's existing `rag.minRelevance` preset keeps its meaning.
  - On fallback, the heuristic path and the `minFinalScore` floor apply unchanged.

- [ ] **Step 1: Write the failing tests:**
  - `sigmoid(0) === 0.5`.
  - `fitPairToLength` with a fake encoder that maps each character to one id, plus 3 special ids: a fitting pair is unchanged with `truncated: false`; a 1000-character passage at `maxLen` 64 gives length ≤ 64 and a last id equal to the encoder's final special id.
  - `padBatch` on rows of length 3 and 5 gives `dims` `[2,5]` and a row-0 mask of `[1,1,1,0,0]`.
  - With anchors `[[0,0],[0.62,0.5],[1,1]]`: `mapFloorToRerankScale` gives 0.31 → 0.25 and 0.81 → 0.75, and clamps 1.5 → 1.
  - `resolveRerankFloor(0, undefined, a) === 0`; `resolveRerankFloor(0.62, 0.33, a) === 0.33`.
  - `applyRerankOrFallback` with scores `[0.1,0.9,0.5]` and floor 0.3 keeps `['b','c']` with `belowFloor` 1.
  - A failure gives `{ mode: 'fallback', reason: 'timeout' }`.
  - A score count mismatch gives a fallback with reason `'score count mismatch'`.
- [ ] **Step 2: Run and confirm FAIL. Step 3: Implement. Step 4: Run and confirm PASS.**
- [ ] **Step 5: Commit** with `git commit -m "feat(rag): cross-encoder input, score mapping and fallback utils"`.

---

### Task 7: CrossEncoderService, offline model packaging, latency bench

**Files:**
- Create: `admin/app/services/cross_encoder_service.ts`, `admin/scripts/fetch_reranker_model.sh`, `admin/commands/rag/rerank_bench.ts`
- Modify: `admin/package.json` (`onnxruntime-node` 1.31.1, `@huggingface/tokenizers` 0.2.0, pinned), `Dockerfile`, `admin/types/kv_store.ts` (`'rag.rerankerP95Ms': 'string'`, not user-settable)
- Test: `admin/tests/unit/cross_encoder_service.spec.ts`

**Interfaces:**
- Consumes: Task 6 utils and constants.
- Produces:
  - `new CrossEncoderService(deps?: { modelDir?: string; loadOrt?: () => Promise<typeof import('onnxruntime-node')>; loadTokenizer?: (dir: string) => Promise<PairEncoder & { padId: number }> })`. The default `modelDir` is `process.env.RERANK_MODEL_DIR ?? '/app/models/reranker'`, read only in this server module (R9).
  - `isAvailable(): Promise<boolean>`
  - `score(query: string, passages: string[], timeoutMs?: number | null): Promise<{ ok: true; scores: number[]; ms: number } | { ok: false; reason: string }>`: never throws; `timeoutMs: null` disables the timeout.
  - `bench(pairs: number, runs: number): Promise<{ p50: number; p95: number; threads: number; arch: string }>`
  - CLI `node ace rag:rerank-bench [--pairs=15] [--runs=20] [--save]`: `--save` writes p95 to `rag.rerankerP95Ms`.

Decisions:
- **Precondition (R15). Step 0 blocks the task.** MiniLM-L6-v2 was trained on MS MARCO, whose data terms are non-commercial, while the image is labelled Apache-2.0 and published by a vendor. The maintainer must choose before any code is written:
  - (a) `Xenova/ms-marco-MiniLM-L-6-v2`, accepting the terms; or
  - (b) `mixedbread-ai/mxbai-rerank-xsmall-v1` (Apache-2.0, DeBERTa-v3; speed unverified).
  Record the choice in `RAG_RERANK_MODEL_ID` and in the docs. `fitPairToLength` makes either model work.
- **Runtime:** `onnxruntime-node` with `@huggingface/tokenizers`, not `@huggingface/transformers`. transformers 4.x depends on `sharp ^0.35` (admin pins 0.34.5, so two copies of libvips would load) and also pulls in `onnxruntime-web`. Load it with a lazy `await import`.
- **Session:**
  - A module-scope session promise.
  - `intraOpNumThreads = max(1, min(4, os.availableParallelism() - 1))`, `executionProviders: ['cpu']`, `graphOptimizationLevel: 'all'`.
  - Calls are serialised by a module-scope chain.
  - **A queued call whose caller has already timed out is dropped before it starts** (R11). An in-flight ORT run cannot be cancelled.
- **Input:** passage `(full_title ?? article_title ?? '') + '\n' + text`; the query has no `search_query:` prefix; one logit, passed through sigmoid.
- **Packaging.**
  - A `reranker-model` Docker stage runs the script, which pins the Hugging Face commit SHA and a SHA256 per file, like the `PMTILES_SHA256_*` pins. Resolve them once and write them into the script.
  - The production stage then runs `COPY --from=reranker-model /models/reranker /app/models/reranker`.
  - In both deps stages, set `ONNXRUNTIME_NODE_INSTALL=skip` before `npm ci`. This was verified in `script/install.js`; it otherwise pulls CUDA 12 from NuGet on linux/x64.
  - In `production-deps`, prune `node_modules/onnxruntime-node/bin/napi-v6/{darwin,win32}` and the other architecture's `linux/` directory.
  - The build goes through the fork's CI per Phase 0.
- **Expected latency** (estimate, measured in Step 4): about 13 GFLOP per pair at 512 tokens, so 15 pairs take about 0.5–1.5 s on a 4-core x86 and about 3–6 s on a Pi 5. Real chunks run around 750 tokens, so the reranker sees about 490 tokens of passage. Task 9's `long_chunks` suite measures what that costs.
- **Offer rule (R11).** The Settings switch is offered only when `rag.rerankerP95Ms` exists and is below `RAG_RERANK_TIMEOUT_MS`. Enabling the switch first runs `bench(15, 5)` and saves the result. If p95 ≥ the timeout, enabling is refused with `This device takes about {p95} ms to re-rank, which is over the {timeout} ms budget, so re-ranking would slow replies without helping.`

- [ ] **Step 0: Get the maintainer's licence decision** (a or b) and record it. Do not continue without it.
- [ ] **Step 1: Write the failing tests** with an injected `loadOrt` spy and an empty temp `modelDir`:
  - `isAvailable()` is `false`.
  - `score('q',['p'])` deep-equals `{ ok: false, reason: 'model not installed' }`, and the spy is **never called** (R19).
  - With a fake ORT whose `run` resolves after 50 ms, and two calls with `timeoutMs` 10 where the second is queued behind the first: the second resolves `{ ok: false, reason: 'timeout' }` and fake `run` was called **once**.
- [ ] **Step 2: Run and confirm FAIL. Step 3: Implement** the service, script, bench, `package.json` and Dockerfile.
- [ ] **Step 4: Verify.**
  - Run `bash admin/scripts/fetch_reranker_model.sh ./admin/storage/models/reranker && RERANK_MODEL_DIR=./storage/models/reranker node ace rag:rerank-bench`; p50 and p95 should print.
  - For "how long to boil water at altitude", the altitude passage should score above a `distractor-*` passage.
  - `docker buildx build --platform linux/amd64,linux/arm64 .` should succeed, and the bench inside the arm64 image should load ORT.
  - Record p50/p95 per architecture, with a real Pi 5 if available, plus the image size before and after.
  - Run the unit tests and confirm PASS.
- [ ] **Step 5: Commit** with `git commit -m "feat(rag): local ONNX cross-encoder service, baked model, latency bench"`.

---

### Task 8: Wire the reranker into search; dumps carry everything the gate replays

**Files:**
- Modify: `admin/app/services/rag_service.ts`, `admin/app/services/rag_pipeline_service.ts`, `admin/app/services/eval_retrieval_service.ts` (`CandidatePool.candidates` gains `id`, `gateScore`, `rankScore`, `rerankScore`, `sparseScore`, `sparseRank`, `documentKey`), `admin/commands/eval/retrieval.ts`

**Interfaces:**
- Consumes: Task 5 `SearchOptions`, `RetrievalOut`, stages. Task 6 `applyRerankOrFallback`, `resolveRerankFloor`. Task 7 `CrossEncoderService.score`.
- Produces:
  - Eval flags: `--rerank=none|cross-encoder` and `--min-rerank-score=<x>`.
  - The eval calls `score(..., timeoutMs = null)`. **Any fallback during an eval run is a hard error and exits 1** (R11).
  - Report meta records `platform.cpuArchitecture` (already present) and `rerankModel`.

How the reranker runs when `options.rerank` is set:
1. Score the top `RAG_RERANK_CANDIDATES` of the pre-rerank order.
2. Pass the result to `applyRerankOrFallback`.
3. If it returns `reranked`: `gateScore = rankScore = rerankScore`; fill `floorOut`; run diversity over `kept`; set `retrievalOut.rerankUsed = true`.
4. If it returns `fallback`: continue down the heuristic path and set `retrievalOut.rerankFallbackReason`.
5. The pipeline copies `retrievalOut` into the trace.

Pool dumps are always recorded **pre-floor**, so Task 9 can replay any floor without re-running the search.

- [ ] **Step 1: Write the failing test** in `eval_cv_gate.spec.ts`; it is the Task 9 file, created early. `simulateCase(pool, floor, topK)` applied to a pool with `gateScore`s `[0.9,0.7,0.5]`, `rankScore`s `[0.1,0.3,0.2]` and distinct sources, at floor 0.6 and topK 5, returns docIds in the order `[2nd, 1st]`: floored by gate, ordered by rank, then `applySourceDiversity`.
- [ ] **Step 2: Run and confirm FAIL. Step 3: Implement** the wiring and `simulateCase` in `admin/app/utils/eval/cv_gate.ts`. **Step 4: Run and confirm PASS.**
- [ ] **Step 5: Replay consistency check.** Run `node ace eval:retrieval --eval-schema=v2 --dump=pools_dense.json --report`. Expected: replaying `pools_dense.json` at `RAG_MIN_FINAL_SCORE` through `simulateCase` plus `scoreCase`/`aggregate` reproduces the report's metrics exactly. `eval:gate --check-replay` (Task 9) asserts this.
- [ ] **Step 6: Commit** with `git commit -m "feat(rag): cross-encoder rerank stage; replayable candidate pools"`.

---

### Task 9: Held-out, matched-operating-point eval gate

**Files:**
- Create/extend: `admin/app/utils/eval/cv_gate.ts`, `admin/tests/unit/eval_cv_gate.spec.ts`, `admin/commands/eval/gate.ts`, `admin/tests/eval/goldens/long_chunks.jsonl`, `admin/tests/eval/corpus/long-*.md`
- Modify: `admin/tests/eval/README.md`, `admin/constants/ollama.ts` (calibrated anchors and the rescue cosine, with tables)

**Interfaces:**
- Consumes: pool dumps (Task 8), `scoreCase`/`aggregate` (`retrieval_metrics.ts:267, 291`), `applySourceDiversity`.
- Produces:
  - `assignFolds(goldens: Array<{ id: string; tags: string[] }>, k: number, seed: number): Map<string, number>`: stratified by the first tag, deterministic (mulberry32 seeded shuffle within each stratum, then round-robin).
  - `simulateCase(pool: CandidatePool, floor: number, topK: number): ScoredChunk[]`
  - `edgeFloor(pools: CandidatePool[], grid: number[], referenceRecall: Record<number, number>, topK: number): number`: the **largest** grid floor whose recall@k for k ∈ {1,3,5,10}, over these pools, is ≥ `referenceRecall` (−1e-9), with `emptyRateOnAnswerable` 0.
  - `crossValidate(pools: CandidatePool[], folds: Map<string, number>, grid: number[], topK: number): { perCase: RetrievalCaseResult[]; floors: number[] }`: for each fold f, the reference recall is the unfloored (floor 0) recall of the same pools on the other folds; `edgeFloor` is computed on the other folds, then applied to fold f. Results are concatenated out-of-fold.
  - `pairedBootstrap(a: number[], b: number[], iterations: number, seed: number): { mean: number; lo: number; hi: number; wins: number; losses: number; ties: number }`: 95% percentile CI of mean(b−a).
  - `decideGate(input: { base: RetrievalCaseResult[]; cand: RetrievalCaseResult[]; baseOffTopic: RetrievalCaseResult[]; candOffTopic: RetrievalCaseResult[]; baseLong: RetrievalCaseResult[]; candLong: RetrievalCaseResult[]; basePreFloorNdcg5: number; candPreFloorNdcg5: number }): { pass: boolean; reasons: string[]; precision: ReturnType<typeof pairedBootstrap> }`
  - CLI: `node ace eval:gate --baseline=<pools.json> --candidate=<pools.json> --off-topic=<base>,<cand> --long=<base>,<cand> [--check-replay]`

**Calibration and split decisions (R1):**
- `k = 5` folds, `seed = 20261206`, stratified by first tag (the core set has 53 single-hop, 12 acronym, 8 fictional, 5 out-of-corpus and others). Each fold holds one refusal question.
- **Both baseline and candidate use the same operating-point rule:** their own `edgeFloor` on the training folds, with the grid on each one's own gate scale.
  - Heuristic scale: `0.50…0.80` in steps of 0.01.
  - Reranker scale: `0 0.001 0.005 0.01 0.02 0.05 0.1…0.9` in steps of 0.1.
  - Precision is therefore compared at matched recall (the no-loss edge), not at a deliberately conservative 0.62 against a tuned candidate.
- The same procedure sets the shipped constants. The final anchors and `RAG_SPARSE_RESCUE_MIN_COSINE` are fitted on **all** folds only after the gate passes; for the rescue cosine, the grid is 0.30…0.60 in steps of 0.02 and the rule is the same no-loss edge. Mapping:
  - Strict anchor (heuristic 0.66) = the reranker edge floor.
  - Balanced anchor (`RAG_MIN_FINAL_SCORE`) = the reranker grid value whose out-of-fold precision@5 is closest to the dense pipeline's at 0.62, which keeps "Balanced" equally conservative on both scales.
  - Lenient = Balanced / 2.

**Pass rule (exact).** A candidate C passes against the dense baseline B only if **all** of these hold:
1. **No recall loss.** Out-of-fold core recall@1, @3, @5 and @10 of C are each ≥ B (−1e-9), **and** no single answerable question has lower recall@5 under C than under B.
2. **No new empties.** Out-of-fold `emptyRateOnAnswerable` of C ≤ B.
3. **Refusal non-regression.** `off_topic` `nonEmptyRateOnRefusal` (each at its own fold-calibrated floor) of C ≤ B. `long_chunks` recall@5 of C ≥ B.
4. **Ranking not worse, independent of the floor.** Pre-floor ndcg@5 over the pools: C ≥ B (−1e-9).
5. **Precision gain.** Over answerable core questions, paired bootstrap of out-of-fold precision@5 (10 000 iterations, seed 20261206): mean(C−B) ≥ 0.02 **and** the 95% CI lower bound > 0. Report wins, losses and ties.

**Statistical power is limited.** Recall@5 is already 0.991, and there are 5 refusal questions. The rule detects regressions reliably and improvements only coarsely, and the README says so.

**New fixture suite (R12).**
- `long_chunks` adds 4 documents of about 6 000–9 000 characters each, which split into 2–3 chunks at the current settings, plus 8 goldens.
- Half the goldens are answered only after character 2 000 of a chunk, so past where the reranker truncates at 512 tokens.
- Adding corpus documents **changes the fingerprint**. Re-run the dense baseline (Task 3 Step 3 commands) and promote it in Step 6.
- Before Task 10 flips any default, ingest `install/wikipedia_en_100_mini_*.zim` under the eval tag, run the winning configuration against dense, and record the result. This is non-gating, but a large-library sanity check.

- [ ] **Step 1: Write the failing tests:**
  - `assignFolds` is deterministic for the same seed; every fold gets exactly 1 of 5 `out-of-corpus` ids; fold sizes for 99 ids are 19 or 20.
  - `edgeFloor` on synthetic pools picks the largest floor with no recall loss.
  - `crossValidate` never uses fold f's own pools to choose fold f's floor. Assert this with pools where fold f's best floor differs from its training folds'.
  - `pairedBootstrap([0,0,0,0],[0.1,0.1,0.1,0.1],1000,1)` gives mean 0.1, `lo` 0.1 and `wins` 4.
  - `decideGate`: identical inputs give `pass: false` with `precision@5 gain 0.000 < 0.02`; +0.05 everywhere with one per-question recall@5 loss gives `pass: false`, with a reason naming that question id; a valid gain gives `pass: true`.
- [ ] **Step 2: Run and confirm FAIL. Step 3: Implement** `cv_gate.ts` and `eval:gate`, then add the fixtures and validate them with `node ace eval:corpus --check`. **Step 4: Run and confirm PASS** with `npm run test:eval`.
- [ ] **Step 5: Run the gate.** Every run uses `--eval-schema=v2 --min-final-score=0 --min-rerank-score=0`, so the pools are pre-floor:

```bash
node ace eval:corpus --ingest --eval-schema=v2
for s in core off_topic long_chunks; do
  node ace eval:retrieval --suite=$s --dump=B_$s.json                                   # B   dense
  node ace eval:retrieval --suite=$s --retrieval-mode=hybrid --dump=C1_$s.json         # C1  hybrid
  node ace eval:retrieval --suite=$s --retrieval-mode=hybrid --sparse-rescue --dump=C1r_$s.json
  node ace eval:retrieval --suite=$s --rerank=cross-encoder --dump=C2_$s.json          # C2  dense+CE
  node ace eval:retrieval --suite=$s --retrieval-mode=hybrid --rerank=cross-encoder --dump=C3_$s.json
done
node ace eval:gate --baseline=B_core.json --check-replay
for c in C1 C1r C2 C3; do
  node ace eval:gate --baseline=B_core.json --candidate=${c}_core.json \
    --off-topic=B_off_topic.json,${c}_off_topic.json --long=B_long_chunks.json,${c}_long_chunks.json
done
```
Expected: `--check-replay` exits 0, and each candidate prints PASS or FAIL with reasons, the bootstrap CI, wins/losses/ties and its fold floors. For C1r, the rescue cosine is cross-validated inside the gate with the same fold procedure. Record all rows, plus the CPU architecture, in the README section "Hybrid and rerank".
- [ ] **Step 6: Update the constants** for each passing candidate: anchors and rescue cosine fitted on all folds, with tables in the doc comment. Promote the new-fingerprint dense report with `node ace eval:compare <report> --promote=retrieval`.
- [ ] **Step 7: Commit** with `git commit -m "feat(eval): cross-validated matched-recall gate for hybrid and rerank"`.

---

### Task 10: Roll out whatever passed (defaults, UI, docs)

**Files:**
- Modify: `admin/constants/ollama.ts` (`RAG_DEFAULT_RETRIEVAL_MODE`), `admin/app/controllers/settings_controller.ts:83-110`, `admin/inertia/pages/settings/models.tsx` (after the `minRelevance` Select, ~line 365), `admin/docs/faq.md`, `README.md:44`, `FAQ.md`, `admin/tests/eval/README.md`

**Outcomes:**
- **If C1 or C1r passes** and the wiki-mini check shows no recall loss:
  - Set `RAG_DEFAULT_RETRIEVAL_MODE = 'hybrid'` (and `sparseRescue` if C1r was the winner). Fresh installs start on v2.
  - Existing installs stay on dense until they migrate.
  - Show a "Retrieval method" Select: "Semantic (default)" / "Semantic + keyword (hybrid)".
    - On v1, it opens a confirm dialog with the preflight result ("needs ~N GB free"; when `denseOnDisk` is set, "vectors will be stored on disk because memory is low").
    - During migration it shows `copied/total`, with Resume on error.
    - In `v2_retaining_v1` it offers "Remove old index (frees ~N GB)".
    - If Qdrant is older than 1.10, the Select is disabled with "Update the Qdrant app to use hybrid search."
- **If C2 or C3 passes:** the reranker stays **opt-in**. The Switch "Re-rank passages with a local model" is shown only under Task 7's offer rule, with help text built from the measured p50.
- **If nothing passes:** ship no UI and change no defaults. Keep the code and flags, and say so in the README section.

- [ ] **Step 1: Apply the outcome** to the constants, controller props and UI.
- [ ] **Step 2: Manual check** in the browser. Settings > Models loads with no console error (R9 regression check), saves both settings and survives a reload, and the migration controls show the states above.
- [ ] **Step 3: Write the docs.**
  - `admin/docs/faq.md`:
    - what hybrid and rerank do
    - the migration's disk and memory needs, and that the old index is kept until it is removed
    - resume and rollback commands
    - latency for each architecture
    - the reranker is English-only, and the chosen model and its licence
    - dense results after migration may differ very slightly (HNSW)
  - `README.md:44`: append "hybrid keyword + semantic search and optional local re-ranking" only if something shipped.
  - `FAQ.md`: one pointer line.
- [ ] **Step 4: Run `npm run test:unit`** and confirm no new failures.
- [ ] **Step 5: Commit** with `git commit -m "feat(rag): eval-gated rollout of hybrid retrieval and reranker"`.

---

## Review disposition

Source: `docs/superpowers/reviews/2026-12-06-6-rag-review.md`. Each finding's evidence was re-checked against the tree before deciding.

| ID | Sev | Disposition | Where / why |
|---|---|---|---|
| R1 | blocker | Accepted | Task 9: seeded stratified 5-fold CV over offline pool replays. Each mode is evaluated at its own fold-calibrated no-recall-loss edge (matched operating point). Pre-floor ndcg@5, a per-question recall check, and a paired bootstrap CI with wins/losses are reported; the exact pass rule is stated. |
| R2 | blocker | Accepted | Routing is resolved per write (Task 3). Dual-write starts at `start`, and the copy is idempotent by id. Reconcile is two-way by id; id is exact where source would be lossy. A clean reconcile pass is the verification instead of counts. `resume` replaces rollback as the way out (Tasks 2 and 4). |
| R3 | major | Accepted | `decideReconcile` compares `active` and `collection`. |
| R4 | major | Accepted (verified `work.ts:190-214`) | Registered in `work.ts`. The jobId includes a generation with remove-on-complete/fail; `maxStalledCount: 0`; boot re-dispatch. |
| R5 | major | Accepted | `resume` event, `resumeDecision` with tests, `--resume` CLI. `start` resets progress; rollback clears it. |
| R6 | major | Accepted | State is written before delete. `mayCreateTarget` blocks resurrection. Rollback waits for the job, and reset refuses while `migrating`. |
| R7 | major | Accepted | Preflight checks RAM. Dense goes `on_disk` when memory is low. HNSW indexing is paused during the copy (`indexing_threshold: 0`) and restored afterwards. |
| R8 | major | Accepted (maths re-derived: 0.62/1.275 ≈ 0.486) | C1 is stated to be mainly reordering. A separately gated sparse-rescue variant (C1r) is added, and `sparseOnlySurvivors` is reported. |
| R9 | major | Accepted (verified `models.tsx:15`, no `define` in `vite.config.ts`) | The model dir moved to the server-only service; global constraint added. |
| R10 | major | Accepted (verified `validators/settings.ts:11-14`, `constants/kv_store.ts`) | Keys added to `SETTINGS_KEYS`, tested via `updateSettingSchema`. `rag.indexState` is proven non-settable. |
| R11 | major | Accepted | The eval disables the timeout and fails on any fallback. Timed-out queued calls are dropped. The switch is offered only when measured p95 < timeout. Architecture is recorded. |
| R12 | major | Accepted, partly | Added the `long_chunks` suite, the bootstrap, and the wiki-mini ZIM check before any default flip. Rejected making the wiki ZIM gating: its goldens do not exist, and writing 100s of them is out of scope. |
| R13 | major | Accepted | `--eval-schema=v1\|v2`, with the dense baseline verified on both (Task 3 Step 3). |
| R14 | minor | Accepted | Step 3 compares against the Step 1 reference run. |
| R15 | major | Accepted | The licence decision blocks Task 7 (Step 0). `fitPairToLength` uses the tokenizer's own pair template. |
| R16 | major | Accepted | `rag_index_copy.ts` with injected deps, plus 6 interleaving tests. |
| R17 | minor | Accepted | `initialIndexState` persists only after a successful probe. |
| R18 | minor | Accepted | `RAGResult.id`, the `RetrievalOut` sink, and the parameter count corrected to the 8th. |
| R19 | minor | Accepted | Injected `loadOrt` spy and `modelDir`. |
| R20 | minor | Accepted | Drop-old and start no longer wait for the embed queue; per-write routing makes that safe. |
| R21 | minor | Accepted, partly | `versionInfo()` ≥ 1.10 gates migration and hybrid. Kept the floating `v1.16` tag: patch releases within 1.16 do not remove the Query API, and pinning is a Phase 0/seeder policy matter. |
| R22 | minor | Accepted | Per-point cost comes from v1's actual on-disk size (`/app/storage/qdrant/...`), with a 12 KB fallback and a 1.5 factor. |
| R23 | minor | Accepted | Sparse vectors are built only when a v2 target is written. |
| R24 | minor | Accepted | The byte-identity claim is limited to the full-scan-sized eval collection; the HNSW caveat is in the docs. |
