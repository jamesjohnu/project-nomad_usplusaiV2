# RAG Hybrid Retrieval + Cross-Encoder Rerank Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add an opt-in BM25 sparse leg fused with dense retrieval and an opt-in local cross-encoder reranker. Expose each one only if `node ace eval:retrieval` shows no recall loss and a precision gain over the current dense pipeline, which stays the default and the fallback.

**Architecture:** A second Qdrant collection (`nomad_knowledge_base_v2`, schema v2) stores a named dense vector and a named sparse `bm25` vector, with Qdrant's `idf` modifier. Existing installs migrate by copying points out of v1. The copy keeps each stored dense vector and computes sparse vectors from the stored `text` payload, so Ollama is never called. v1 is kept and dual-written until an admin drops it. Hybrid search runs the dense and sparse legs in one `queryBatch` call and fuses them client-side with RRF (k=60). The relevance floor keeps its current calibrated scale because every candidate still gets a real cosine score. The cross-encoder (ONNX MiniLM-L6 via `onnxruntime-node`, model baked into the image) replaces the heuristic floor with its own sigmoid-scale floor, mapped from the user's `rag.minRelevance` through calibrated anchors. If it fails, chat falls back to the heuristic path.

**Tech Stack:** AdonisJS 6 / TypeScript, Qdrant `qdrant/qdrant:v1.16` + `@qdrant/js-client-rest` 1.16.2 (Query API, `queryBatch`, `sparse_vectors` with `modifier: 'idf'`, all verified in the 1.16.2 client's generated schema), `onnxruntime-node` 1.31.x, `@huggingface/tokenizers` 0.2.x, `node:test`.

**Spec:** `docs/superpowers/specs/2026-12-06-competitive-features-design.md` (Phase 6, Goal 6)

## Global Constraints

- Ship only if the existing eval harness (`node ace eval:retrieval`, 99-question golden set) shows no recall loss and a precision gain. Keep the current pipeline as the fallback, with a setting to switch.
- Anti-goal: no feature may need internet at runtime after its content is downloaded. The reranker model ships inside the image.
- Anti-goal: never lock out an existing install on upgrade. Migrations must be additive: v1 stays untouched until an admin drops it.
- Anti-goal: never make the x86 + GPU AI path slower or less accurate. With defaults (`dense`, reranker off), results must be byte-identical to today's (Task 3 proves this).
- Every behaviour change is opt-in or invisible to existing installs.
- Tests: `node:test` unit specs in `admin/tests/unit/*.spec.ts`, run with `npm run test:unit` in `admin/`. Pure decision logic goes in `admin/app/utils/*`.
- Settings live in `KVStore`. Background work runs on BullMQ queues.
- Phase 2 "Library mode" runs with no Qdrant/Ollama. `onnxruntime-node` must be lazily `import()`ed only when the reranker is enabled, never at module load.
- The plan ends with docs updates under `admin/docs/` and a README/FAQ line.
- `npm run test:unit` has 7 known pre-existing failures (see `admin/tests/eval/README.md`, "Implementation"). "Pass" below means no new failures. Use `npm run test:eval` and the named spec files for a clean signal.

## Review Focus

1. **A query with no sparse tokens** (all stopwords or punctuation, e.g. "What is it?"): hybrid must return exactly the dense ordering, not an empty list or an error. Tests are in Task 1 (`buildSparseQueryVector` → `null`, `reciprocalRankFusion` with one empty list) and Task 5 (`effectiveRetrievalMode` keeps the call to dense when the sparse vector is null).
2. **Migration interrupted, or the user deletes or toggles files mid-migration** (container restart during a multi-hour Pi copy): the migration resumes from the stored offset, deleted points stay deleted, and `active` flags match v1. Tests are in Task 2 (`decideReconcile`, `nextMigrationState`).
3. **Reranker unavailable** (model files missing, ORT fails to load on some arm64 board, inference over the timeout): the turn uses the heuristic path and floor, and context is never dropped because the reranker broke. Tests are in Task 6 (`applyRerankOrFallback`).
4. **User picks "Hybrid" while the index is still v1 or migrating:** dense is used, the UI says why, and nothing errors. Tests are in Task 2 (`effectiveRetrievalMode`).
5. **Accented, hyphenated or non-ASCII terms** ("TR-88", "café", "Ébola", "O2"): documents and queries tokenize the same way. The existing `extractKeywords` (`rag_service.ts:338-348`) splits only on spaces and strips non-ASCII with `[^\w]`, so "café" becomes "caf". The new tokenizer must not copy that. Tests are in Task 1.

---

## File Structure

| File | Responsibility |
|---|---|
| `admin/app/utils/sparse_lexical.ts` (create) | Tokenizer, FNV-1a token hashing, BM25 document/query sparse vectors, RRF fusion. Pure. |
| `admin/app/utils/rag_index_routing.ts` (create) | Index schema state machine, read/write collection routing, eval physical routing, migration preflight/reconcile decisions, effective retrieval mode, point-vector shape per schema, parsing of the retrieval settings. Pure. |
| `admin/app/utils/rerank_score.ts` (create) | Cross-encoder input assembly (BERT pair ids, padding), sigmoid, floor mapping onto the reranker scale, rerank-or-fallback decision. Pure. |
| `admin/app/utils/eval/rag_gate.ts` (create) | Ship/no-ship gate over two retrieval reports. Pure. |
| `admin/app/utils/rag_retrieval_settings.ts` (create) | Cached KV resolvers for `rag.retrievalMode` / `rag.reranker` (same pattern as `rag_relevance.ts`). |
| `admin/app/services/rag_index_migration_service.ts` (create) | Runs the v1→v2 copy, reconcile, switch, drop and rollback. |
| `admin/app/jobs/migrate_rag_index_job.ts` (create) | BullMQ wrapper, following the `embed_file_job.ts` pattern. |
| `admin/app/services/cross_encoder_service.ts` (create) | Loads ONNX model and tokenizer from disk. Single-flight `score()`. |
| `admin/commands/rag/migrate_index.ts`, `admin/commands/rag/rerank_bench.ts` (create) | `node ace rag:migrate-index`, `node ace rag:rerank-bench`. |
| `admin/scripts/fetch_reranker_model.sh` (create) | Pinned and checksummed model download, used by the Dockerfile and by dev machines. |
| `admin/app/services/rag_service.ts` (modify) | Routed collections, v2 collection creation, sparse vectors on upsert, hybrid search and rerank stage. |
| `admin/constants/ollama.ts`, `admin/constants/kb_collections.ts`, `admin/types/rag.ts`, `admin/types/kv_store.ts` (modify) | Constants, stage/trace/option types, KV keys. |
| `admin/app/services/rag_pipeline_service.ts`, `eval_retrieval_service.ts`, `commands/eval/retrieval.ts`, `commands/eval/compare.ts` (modify) | Wiring and eval flags. |
| `admin/app/validators/settings.ts`, `app/services/system_service.ts`, `app/controllers/settings_controller.ts`, `app/controllers/rag_controller.ts`, `start/routes.ts`, `inertia/pages/settings/models.tsx` (modify) | Settings and migration endpoints/UI. |
| `Dockerfile`, `admin/package.json` (modify) | Dependencies, ORT binary pruning, model stage. |

---

### Task 1: Lexical scoring utils (tokenizer, BM25 sparse vectors, RRF)

**Files:**
- Create: `admin/app/utils/sparse_lexical.ts`
- Modify: `admin/constants/ollama.ts` (append after `RAG_MIN_RELEVANCE_PRESETS`)
- Test: `admin/tests/unit/sparse_lexical.spec.ts`

**Interfaces:**
- Consumes: `removeStopwords`, `eng` from `stopword` (already a dependency, 3.1.5).
- Produces:
  - `SPARSE_TOKENIZER_VERSION = 1` (exported const; written into eval report params)
  - `type SparseVector = { indices: number[]; values: number[] }`
  - `tokenizeForSparse(text: string): string[]`: tokens in order, duplicates kept
  - `hashToken(token: string): number`: FNV-1a 32-bit over UTF-8 bytes, unsigned
  - `buildSparseDocVector(text: string, title?: string): SparseVector | null`
  - `buildSparseQueryVector(query: string): SparseVector | null`
  - `reciprocalRankFusion<T>(lists: T[][], keyOf: (item: T) => string, k?: number): Array<{ key: string; item: T; score: number; ranks: (number | null)[] }>`
  - constants in `constants/ollama.ts`: `RAG_BM25_K1 = 1.2`, `RAG_BM25_B = 0.75`, `RAG_BM25_AVG_DOC_LEN = 256`, `RAG_RRF_K = 60`

Decisions this task fixes:
- **Do not reuse or change `extractKeywords`.** Its output feeds the heuristic boosts that `RAG_MIN_FINAL_SCORE` was calibrated on, so changing it would move the dense baseline. Its tokenization is also lossy (space-only split, so newline-joined words fuse; ASCII-only `\w`).
- Tokenizer: `normalize('NFKD')`, strip combining marks `\p{M}`, lowercase, split on `/[^\p{L}\p{N}]+/u`, drop empties, drop `eng` stopwords, keep tokens of length 2–40. Length 2 is kept for acronyms and chemistry such as "o2" and "uv"; the existing `>2` cut would lose them. No stemming in version 1; the dense leg covers morphology. If the gate fails on morphology misses, stemming becomes tokenizer version 2, and re-running the migration copy recomputes sparse vectors from the stored payload cheaply.
- Document values use BM25 TF saturation with length normalization: `tf*(k1+1) / (tf + k1*(1-b+b*dl/avgdl))`, where `dl` is the token count. Qdrant's `idf` modifier applies IDF at query time, so query values are `1.0` per unique token. Title tokens (`full_title` ?? `article_title`) are prepended once to the document tokens.
- Hash collisions on the same index are summed, which keeps indices unique (Qdrant rejects duplicate indices).
- RRF uses 1-based ranks: `score = Σ 1/(k + rank)` over the lists containing the item. Ties are broken by the lowest rank in the first list, then by the first list's order.

- [ ] **Step 1: Write the failing tests** in `admin/tests/unit/sparse_lexical.spec.ts` (`node:test` + `node:assert/strict`, same style as `kb_ingest_decision.spec.ts`):

```ts
test('tokenize folds accents, splits hyphens, keeps 2-char tokens, drops stopwords', () => {
  assert.deepEqual(tokenizeForSparse('How do I fix the TR-88 café pump? O2 levels!'),
    ['fix', 'tr', '88', 'cafe', 'pump', 'o2', 'levels'])
})
test('tokenize splits on newlines (extractKeywords fused them)', () => {
  assert.deepEqual(tokenizeForSparse('boil\nwater'), ['boil', 'water'])
})
test('tokenize keeps non-Latin letters', () => {
  assert.deepEqual(tokenizeForSparse('Ébola вода'), ['ebola', 'вода'])
})
test('hashToken is FNV-1a 32-bit unsigned', () => {
  assert.equal(hashToken('boil'), 3835836635)
  assert.equal(hashToken('water'), 1237752336)
  assert.equal(hashToken('88'), 2583803629)
})
test('doc vector: tf=1 at avg length scores 1.0; tf=2 scores 1.375', () => {
  // 256 tokens: 'water' once, 'boil' twice, 253 filler tokens 'x0'..'x252'
  const filler = Array.from({ length: 253 }, (_, i) => `x${i}`).join(' ')
  const v = buildSparseDocVector(`water boil boil ${filler}`)!
  const at = (t: string) => v.values[v.indices.indexOf(hashToken(t))]
  assert.ok(Math.abs(at('water') - 1.0) < 1e-9)
  assert.ok(Math.abs(at('boil') - 1.375) < 1e-9)
})
test('doc vector: a document twice the average length scores tf=1 at 2.2/3.1', () => { /* 512 tokens; expect 0.709677... within 1e-6 */ })
test('doc vector includes title tokens', () => { /* buildSparseDocVector('pump', 'Thornfield Protocol') has hashToken('thornfield') */ })
test('doc vector indices are unique and values finite', () => { /* any text */ })
test('query vector is unique tokens at 1.0', () => {
  assert.deepEqual(buildSparseQueryVector('boil boil water'),
    { indices: [hashToken('boil'), hashToken('water')], values: [1, 1] })
})
test('query vector is null when nothing survives tokenization', () => {
  assert.equal(buildSparseQueryVector('What is it?'), null)
  assert.equal(buildSparseQueryVector('   '), null)
})
test('RRF: item ranked first in both lists scores 2/61', () => {
  const out = reciprocalRankFusion([['a', 'b'], ['a', 'c']], (x) => x)
  assert.equal(out[0].key, 'a'); assert.ok(Math.abs(out[0].score - 2 / 61) < 1e-12)
  assert.deepEqual(out[0].ranks, [1, 1])
  assert.deepEqual(out.find((r) => r.key === 'c')!.ranks, [null, 2])
})
test('RRF with an empty second list reproduces the first list order', () => {
  assert.deepEqual(reciprocalRankFusion([['a', 'b', 'c'], []], (x) => x).map((r) => r.key), ['a', 'b', 'c'])
})
test('RRF ties break toward the first list', () => {
  assert.deepEqual(reciprocalRankFusion([['a', 'b'], ['b', 'a']], (x) => x).map((r) => r.key), ['a', 'b'])
})
```

- [ ] **Step 2: Run the tests and confirm they fail**

Run: `cd admin && node --import ts-node-maintained/register/esm --test tests/unit/sparse_lexical.spec.ts`
Expected: FAIL, cannot find module `../../app/utils/sparse_lexical.js`

- [ ] **Step 3: Implement the exports above in `admin/app/utils/sparse_lexical.ts`, and add the four constants to `admin/constants/ollama.ts`.** Add a doc comment on `RAG_BM25_AVG_DOC_LEN` explaining that it matches Qdrant's own BM25 default (`Bm25Config.avg_len` = 256) and is close to a post-stopword NOMAD chunk (~3000 chars at `CHAR_TO_TOKEN_RATIO` 2).

- [ ] **Step 4: Run the tests and confirm they pass**

Run: same command. Expected: all PASS.

- [ ] **Step 5: Commit**

```bash
git add admin/app/utils/sparse_lexical.ts admin/tests/unit/sparse_lexical.spec.ts admin/constants/ollama.ts
git commit -m "feat(rag): BM25 sparse tokenizer and RRF fusion utils"
```

---

### Task 2: Index routing and migration decisions

**Files:**
- Create: `admin/app/utils/rag_index_routing.ts`
- Modify: `admin/constants/kb_collections.ts` (add `KB_EVAL_PHYSICAL_COLLECTION = 'nomad_eval_kb'`)
- Test: `admin/tests/unit/rag_index_routing.spec.ts`

**Interfaces:**
- Consumes: `SparseVector` (Task 1).
- Produces:
  - `type IndexSchema = 'v1' | 'v2'`
  - `type IndexState = 'v1' | 'migrating' | 'v2_retaining_v1' | 'v2'`
  - `type CollectionTarget = { name: string; schema: IndexSchema }`
  - `type RetrievalMode = 'dense' | 'hybrid'`
  - `V1_COLLECTION = 'nomad_knowledge_base'`, `V2_COLLECTION = 'nomad_knowledge_base_v2'`, `DENSE_VECTOR_NAME = 'dense'`, `SPARSE_VECTOR_NAME = 'bm25'`
  - `parseIndexState(raw: string | null | undefined): IndexState | null`
  - `initialIndexState(v1Exists: boolean, defaultMode: RetrievalMode): IndexState`
  - `routeCollections(state: IndexState): { read: CollectionTarget; writes: CollectionTarget[] }`
  - `routeForTag(tag: string | undefined, state: IndexState): { read: CollectionTarget; writes: CollectionTarget[] }`: `KB_EVAL_COLLECTION` always routes to `{ name: KB_EVAL_PHYSICAL_COLLECTION, schema: 'v2' }`
  - `nextMigrationState(state: IndexState, event: 'start' | 'copied_and_verified' | 'drop_old' | 'rollback'): IndexState | { error: string }`
  - `effectiveRetrievalMode(requested: RetrievalMode, readSchema: IndexSchema, hasSparseQuery: boolean): RetrievalMode`
  - `pointVectors(schema: IndexSchema, dense: number[], sparse: SparseVector | null): number[] | Record<string, number[] | SparseVector>`
  - `decideMigrationPreflight(input: { points: number; freeBytes: number }): { ok: true; neededBytes: number } | { ok: false; neededBytes: number; reason: string }`
  - `decideReconcile(v2: Array<{ id: string; active: unknown }>, v1: Map<string, { active: unknown }>): { deleteIds: string[]; setActive: Array<{ id: string; active: boolean }> }`
  - `parseRetrievalMode(raw: string | null | undefined, fallback: RetrievalMode): RetrievalMode`, `parseRerankerEnabled(raw: unknown): boolean`
  - `type SearchOptions` and `pickSearchOptions(...)`: Task 5 adds and tests them in this file

Decisions this task fixes:
- **A new collection is required.** In Qdrant 1.16, `UpdateCollection.sparse_vectors` only updates sparse vectors that already exist; there is no endpoint that adds a named vector. v1 was also created with an unnamed dense vector (`rag_service.ts:164-170`), so dense queries against v2 must name `using: 'dense'`.
- State table (reads ← / writes →):
  - `v1`: v1 ← / v1 →
  - `migrating`: v1 ← / v1+v2 →
  - `v2_retaining_v1`: v2 ← / v1+v2 →, so rollback stays lossless
  - `v2`: v2 ← / v2 →
- `nextMigrationState` transitions:
  - `start`: v1→migrating
  - `copied_and_verified`: migrating→v2_retaining_v1
  - `drop_old`: v2_retaining_v1→v2
  - `rollback`: migrating|v2_retaining_v1→v1
  - Anything else returns an `{ error }`.
- `initialIndexState`: if v1 exists, return `'v1'`. Otherwise return `'v2'` only when `defaultMode === 'hybrid'`; else `'v1'`. Fresh installs therefore pay no sparse overhead until the gate flips the default (Task 9).
- `effectiveRetrievalMode`: returns `'hybrid'` only when requested, `readSchema === 'v2'` and `hasSparseQuery`.
- Preflight `neededBytes = ceil(points * 9000 * 1.25)`. Per point, 9000 bytes ≈ the dense vector (3072) + payload text (~3000) + sparse vector and index (~3000); the 1.25 factor is headroom. `ok` when `freeBytes >= neededBytes`.
- `decideReconcile`: ids in v2 but not in v1 go to `deleteIds`. Ids whose `active` differs go to `setActive` with v1's value (`active !== false` → `true`).

- [ ] **Step 1: Write the failing tests:**
  - `routeCollections` for all four states (the exact read/writes above).
  - `routeForTag(KB_EVAL_COLLECTION, 'v1')` → read and writes are both `nomad_eval_kb`/v2.
  - `routeForTag('recipes', 'migrating')` equals `routeCollections('migrating')`.
  - `nextMigrationState('v1','drop_old')` returns an error, and `('v2','rollback')` returns an error ("old index already dropped").
  - `initialIndexState(true,'hybrid') === 'v1'`, `initialIndexState(false,'dense') === 'v1'`, `initialIndexState(false,'hybrid') === 'v2'`.
  - `effectiveRetrievalMode('hybrid','v1',true) === 'dense'`, `('hybrid','v2',false) === 'dense'`, `('hybrid','v2',true) === 'hybrid'`, `('dense','v2',true) === 'dense'`.
  - `pointVectors('v1',[0.1],null)` deep-equals `[0.1]`. `pointVectors('v2',[0.1],null)` deep-equals `{ dense: [0.1] }` (no empty sparse key). `pointVectors('v2',[0.1],{indices:[1],values:[1]})` includes `bm25`.
  - `decideMigrationPreflight({points: 1_000_000, freeBytes: 10e9})` → `ok: false, neededBytes: 11_250_000_000`.
  - `decideReconcile`: `[{id:'a',active:true},{id:'b',active:true},{id:'c',active:undefined}]` against v1 `{a:{active:false}, c:{active:undefined}}` → `{ deleteIds: ['b'], setActive: [{id:'a',active:false}] }`. `c` stays untouched because `undefined` and `undefined` agree.
  - `parseRetrievalMode('hybrid','dense') === 'hybrid'`, `parseRetrievalMode('bogus','dense') === 'dense'`, `parseRetrievalMode(null,'dense') === 'dense'`.
  - `parseRerankerEnabled('true'|true|1) === true`, and `false` for `null`/`'false'`/`'yes'`, mirroring `isRelevanceCheckEnabled`.

- [ ] **Step 2: Run and confirm FAIL** — `node --import ts-node-maintained/register/esm --test tests/unit/rag_index_routing.spec.ts` → module not found.
- [ ] **Step 3: Implement** the exports in `admin/app/utils/rag_index_routing.ts` and the constant in `kb_collections.ts`.
- [ ] **Step 4: Run and confirm PASS.**
- [ ] **Step 5: Commit** — `git commit -m "feat(rag): index schema routing and migration decisions"`

---

### Task 3: Schema v2 collection and routed reads/writes in RagService (dense behaviour unchanged)

**Files:**
- Modify: `admin/app/services/rag_service.ts` (`_ensureCollection` 150-212, `embedAndStoreText` 350-532, `searchSimilarDocuments` 956-1186, every `RagService.CONTENT_COLLECTION_NAME` use (41 in total), `countChunksInCollection` 1721, `deleteCollectionPoints` 1739, `resetAndRebuild` 2717-2790)
- Modify: `admin/types/kv_store.ts` (add `'rag.indexState': 'string'`, `'rag.indexMigration': 'string'`)
- Modify: `admin/tests/eval/README.md` ("Isolation" section)

**Interfaces:**
- Consumes: Task 1 `buildSparseDocVector`. Task 2 `routeCollections`, `routeForTag`, `initialIndexState`, `pointVectors`, `parseIndexState`, names.
- Produces (on `RagService`):
  - `public async getIndexState(): Promise<IndexState>`: reads KV `rag.indexState`. If unset, computes `initialIndexState(v1Exists, RAG_DEFAULT_RETRIEVAL_MODE)` and persists it.
  - `private async _routing(tag?: string): Promise<{ read: CollectionTarget; writes: CollectionTarget[] }>`
  - `private async _ensureTarget(target: CollectionTarget): Promise<void>`: v1 → today's create; v2 → `createCollection(name, { vectors: { dense: { size: 768, distance: 'Cosine' } }, sparse_vectors: { bm25: { modifier: 'idf', index: { on_disk: true } } } })`; then the same payload indexes and `active` backfill as today.
  - `public static resetEnsuredCache(name: string)`, or keep the instance-level `ensuredCollections.delete`. Used by Task 4.
  - `RAG_DEFAULT_RETRIEVAL_MODE: RetrievalMode = 'dense'` in `constants/ollama.ts`.

Decisions this task fixes:
- Each upsert builds one point per write target, with the same UUID in every target (`pointVectors(target.schema, embeddings[i], sparse)`). The sparse vector is built once per chunk from `sanitizedText` plus the title.
- Every `setPayload`/`delete` loops over `writes`. Every `facet`/`count`/`getCollection`/`scroll`/search uses `read`.
- On a v2 read target, dense search becomes `qdrant.query(name, { query: vec, using: 'dense', limit, score_threshold, filter, with_payload: true })` and maps `.points`. The v1 path keeps `qdrant.search` exactly as it is.
- Eval isolation: `routeForTag(KB_EVAL_COLLECTION)` sends eval points to a physical `nomad_eval_kb` collection (always v2). This is required because Qdrant's IDF statistics are collection-wide and ignore filters. Leaving eval points in the user's collection would make the sparse leg's eval scores depend on whatever library the developer has, which breaks the README's "deterministic and hardware-independent" promise. `deleteCollectionPoints(KB_EVAL_COLLECTION)` also deletes legacy tagged eval points from the user collections, as a one-time cleanup. Keep `EXCLUDE_EVAL_FILTER` for those legacy points.
- `resetAndRebuild`: drops every existing user collection (v1 and v2) and starts at `initialIndexState(false, RAG_DEFAULT_RETRIEVAL_MODE)`. It has to re-embed everything anyway, so building the target schema costs nothing extra.
- Leave the corpus fingerprint inputs alone (`eval_corpus_service.ts:136-148`), so dense-on-v2 can be compared with the committed baseline directly.

- [ ] **Step 1: Write the acceptance check first.** Record the pre-change dense numbers on a dev stack (Qdrant + Ollama up):

```bash
cd admin && node ace eval:corpus --status   # note the fingerprint; at time of writing b4ebe5dce8699f5d
node ace eval:corpus --ingest && node ace eval:retrieval --report
```
Expected: the metrics equal `tests/eval/baselines/<fingerprint>/retrieval.json` (precision@5 0.4883, recall@5 0.9911 at b4ebe5dce8699f5d).

- [ ] **Step 2: Implement the routing refactor and v2 creation** described above.
- [ ] **Step 3: Verify that dense output is byte-identical on v1 and v2:**

```bash
node ace eval:corpus --ingest              # now lands in nomad_eval_kb (v2)
node ace eval:retrieval --report
node ace eval:compare tests/eval/baselines/<fingerprint>/retrieval.json <new report.json> --tolerance=0 --verbose
```
Expected: exit 0, no metric differs. Also confirm in the Qdrant dashboard (`:6333/dashboard`) that `nomad_knowledge_base` no longer holds `collection: __nomad_eval__` points.

- [ ] **Step 4: Smoke-test user paths on a v1 install.** Upload a file, toggle it inactive, delete it, then run `npm run test:unit`. Expected: v1 behaves as before, and no new unit failures.
- [ ] **Step 5: Update the README "Isolation" section.** Eval now uses a physical collection; explain why (IDF), and drop the paragraph that rejected threading a collection name through.
- [ ] **Step 6: Commit** — `git commit -m "feat(rag): schema-v2 collection, routed writes, physically isolated eval collection"`

---

### Task 4: v1→v2 migration (service, job, command, API)

**Files:**
- Create: `admin/app/services/rag_index_migration_service.ts`, `admin/app/jobs/migrate_rag_index_job.ts`, `admin/commands/rag/migrate_index.ts`
- Modify: `admin/app/controllers/rag_controller.ts`, `admin/start/routes.ts` (inside the `/api/rag` group, after `/reset-and-rebuild`)

**Interfaces:**
- Consumes: Task 2 `nextMigrationState`, `decideMigrationPreflight`, `decideReconcile`, `pointVectors`. Task 1 `buildSparseDocVector`. Task 3 `RagService.getIndexState`, `_ensureTarget`.
- Produces:
  - `RagIndexMigrationService.start(): Promise<{ ok: boolean; message: string }>`: preflight, `nextMigrationState('start')`, dispatch the job
  - `RagIndexMigrationService.runCopy(onProgress?: (copied: number, total: number) => void): Promise<void>`: called by the job
  - `status(): Promise<{ state: IndexState; copied: number; total: number; startedAt: string | null; error: string | null }>`
  - `dropOld(): Promise<...>`, `rollback(): Promise<...>`
  - Routes: `GET /api/rag/index-migration`, `POST /api/rag/index-migration/start`, `POST /api/rag/index-migration/drop-old`, `POST /api/rag/index-migration/rollback`
  - CLI: `node ace rag:migrate-index [--status] [--drop-old] [--rollback] [--foreground]`

Decisions this task fixes:
- Copy loop: `scroll(V1, { limit: 256, offset, with_payload: true, with_vector: true })`. For each point, compute `buildSparseDocVector(payload.text, payload.full_title ?? payload.article_title)` and upsert into V2 with the same id via `pointVectors('v2', vector, sparse)`. After each page, persist `{ offset: next_page_offset, copied, total, startedAt }` in KV `rag.indexMigration`. Restarting resumes from the stored offset, and re-copying an id overwrites it, so the copy is idempotent.
- After the copy, reconcile. Scroll V2 ids with payload `['active']` in pages of 1024, `retrieve` the same ids from V1 with payload `['active']`, and apply `decideReconcile`. This catches deletes and toggles that raced the copy, since dual-writing starts at `start`. Then verify `count(V1, exact) === count(V2, exact)`. If they match, `copied_and_verified`; otherwise record the error and stay `migrating`.
- `dropOld`: `deleteCollection(V1)`, then state `v2`. `rollback`: `deleteCollection(V2)`, then state `v1`. Both refuse when `_hasInflightEmbedJobs()` is true, matching `reembedAll`.
- Cost: no Ollama calls; I/O-bound. The job logs points/s every page. The 1.25×9 KB/point preflight figure is what users see ("needs ~11 GB free for 1M chunks"). The old collection is kept until `dropOld`, so disk peaks at roughly 2× during the migration.
- Queue: `rag-index-migration`, concurrency 1, deterministic jobId `rag-index-migration`, so it cannot be dispatched twice. Follow `embed_file_job.ts`'s `QueueService` usage.

- [ ] **Step 1: Write the failing tests** for any pure helper this task adds. Expected: none beyond Task 2's. If you extract `migrationProgressPercent(copied, total): number` (0 when total is 0, capped at 100), test it in `rag_index_migration.spec.ts`.
- [ ] **Step 2: Implement the service, job, command and routes.** Gate the routes like the existing `/reset-and-rebuild` route; if Phase 1 auth exists, they are admin-only.
- [ ] **Step 3: Verify on a dev stack with real data.** Ingest a ZIM or several files (aim for 10k+ chunks), then run:

```bash
node ace rag:migrate-index --foreground
```
While it runs, delete one file and toggle another inactive from the KB UI. Expected:
  - It ends in state `v2_retaining_v1`.
  - V1 and V2 counts are equal.
  - The deleted file has 0 points in V2, and the toggled file is `active:false` in V2.
  - The log shows points/s. Record that rate in the commit message.

  Then `docker restart nomad_admin` mid-copy on a second run, and confirm it resumes rather than restarting at 0.
- [ ] **Step 4: Verify rollback and drop-old.** Run `node ace rag:migrate-index --rollback`; expected state `v1`, V2 gone, chat works. Re-run the migration, then `--drop-old`; expected state `v2`, V1 gone.
- [ ] **Step 5: Commit** — `git commit -m "feat(rag): resumable v1→v2 index migration without re-embedding"`

---

### Task 5: Hybrid search path, retrieval-mode setting and eval flag

**Files:**
- Create: `admin/app/utils/rag_retrieval_settings.ts`
- Modify: `admin/app/services/rag_service.ts` (`searchSimilarDocuments`), `admin/types/rag.ts` (`StageEntry`, `RetrievalStages`, `PipelineOptions`, `PipelineTrace`), `admin/types/kv_store.ts` (`'rag.retrievalMode': 'string'`, `'rag.reranker': 'boolean'`), `admin/app/validators/settings.ts`, `admin/app/services/system_service.ts:960`, `admin/app/services/rag_pipeline_service.ts:139-160`, `admin/app/services/eval_retrieval_service.ts`, `admin/commands/eval/retrieval.ts`, `admin/constants/ollama.ts`

**Interfaces:**
- Consumes: Task 1 `buildSparseQueryVector`, `reciprocalRankFusion`. Task 2 `effectiveRetrievalMode`, `parseRetrievalMode`, `parseRerankerEnabled`. Task 3 `_routing`.
- Produces:
  - `export type SearchOptions = { mode?: RetrievalMode; rerank?: boolean; minRerankScore?: number }`. These are the new 9th parameter of `searchSimilarDocuments(query, limit, scoreThreshold, collection?, stagesOut?, minFinalScore = 0, floorOut?, options?: SearchOptions)`. When omitted: `mode: 'dense'`, `rerank: false` (today's behaviour).
  - `StageEntry` gains `sparseScore?: number; rrfScore?: number; rerankScore?: number`. `RetrievalStages` gains `sparse?: StageEntry[]; fused?: StageEntry[]; crossEncoded?: StageEntry[]`.
  - `PipelineOptions` gains `retrievalMode?: RetrievalMode; reranker?: boolean`. `PipelineTrace` gains `retrievalMode: RetrievalMode; rerankUsed: boolean; rerankFallbackReason: string | null` and `timings.rerankMs`.
  - `resolveRetrievalMode(): Promise<RetrievalMode>`, `resolveRerankerEnabled(): Promise<boolean>`, `invalidateRetrievalSettingsCache(): void` in `rag_retrieval_settings.ts` (60 s TTL, same pattern as `rag_relevance.ts`)
  - Eval: `RetrievalRunOptions.retrievalMode?`. CLI `--retrieval-mode=dense|hybrid`. Report params gain `retrievalMode`, `reranker`, `sparseTokenizerVersion`, `suite`.
  - Constants: `RAG_HYBRID_LEG_MULTIPLIER = 3` (each leg fetches `limit*3`, the current `searchLimit`).

Hybrid algorithm (after the existing preprocess/embedding, read target v2, `effectiveRetrievalMode(...) === 'hybrid'`):
1. One `queryBatch(read.name, { searches: [denseReq, sparseReq] })`. `denseReq` is today's request (`using: 'dense'`, `score_threshold`). `sparseReq` is `{ query: sparseQuery, using: 'bm25', limit: limit*3, filter, with_payload: true }` with no threshold. Both use the same `active`/`collection` filter.
2. For sparse-only hits, fetch the real cosine with one `query(read.name, { query: vec, using: 'dense', filter: { must: [{ has_id: ids }, ...sameFilter] }, limit: ids.length })`. Every candidate then has a cosine `score`, so `rerankResults` and the relevance floor work on the scale they were calibrated on. **The floor needs no recalibration in hybrid mode**; heuristic `finalScore` is computed identically for every candidate. Sparse-only hits are not cut at `scoreThreshold` (see the `ollama.ts:114-117` note about not starving the sparse leg). The floor removes weak ones.
3. `rerankResults` → `finalScore` (unchanged). Dense order = sort by `finalScore`. Sparse order = sparse leg order.
4. Fuse with `reciprocalRankFusion([denseOrder, sparseOrder], id, RAG_RRF_K)`. Order is by RRF score, and the gate is still `applyRelevanceFloor` on `finalScore`.
5. Diversity: run `applySourceDiversity` over survivors using the RRF score as the ranking value (multiplicative, so scale-free). The returned `score` stays `finalScore` (relevance scale). `metadata` adds `sparse_score` and `rrf_score`.
6. Record `stagesOut.sparse` and `stagesOut.fused` (sliced to `limit`). `candidates` gets every union member with `semanticScore`, `sparseScore` and `rrfScore`.

Dense mode and v1 reads take exactly today's code path.

- [ ] **Step 1: Write the failing tests.** Pipeline option resolution goes through a pure helper, `pickSearchOptions(opts: { retrievalMode?: RetrievalMode; reranker?: boolean }, stored: { retrievalMode: RetrievalMode; reranker: boolean }): SearchOptions`, which lives in `rag_index_routing.ts`. No existing `node:test` spec fakes the pipeline's RagService; `ollama_controller_chat.spec.ts` is Japa.
  - `rag_index_routing.spec.ts`: `pickSearchOptions({}, { retrievalMode: 'hybrid', reranker: true })` deep-equals `{ mode: 'hybrid', rerank: true }`. `pickSearchOptions({ retrievalMode: 'dense', reranker: false }, { retrievalMode: 'hybrid', reranker: true })` deep-equals `{ mode: 'dense', rerank: false }`, because an explicit option wins, as `minFinalScore` already does.
  - New `tests/unit/settings_rag_retrieval.spec.ts`, using `validateSettingValue` as in `service_logs_url.spec.ts`: `'rag.retrievalMode'` accepts `'dense'`, `'hybrid'` and `''`, and rejects `'bm25'` with exactly `Retrieval method must be "dense" or "hybrid".` `'rag.reranker'` accepts `true`/`false`.
- [ ] **Step 2: Run and confirm FAIL.**
- [ ] **Step 3: Implement the hybrid path, settings resolvers, validator and pipeline wiring.** The pipeline's `opts.retrievalMode ?? await resolveRetrievalMode()` mirrors `minFinalScore`. In `eval_retrieval_service.ts`, default to `RAG_DEFAULT_RETRIEVAL_MODE`, never the KV value. Ablation printing: add rows `sparse only`, `+ RRF fusion` when the stages are present.
- [ ] **Step 4: Run the unit tests and confirm PASS** (`npm run test:eval` and the new spec files).
- [ ] **Step 5: Run the eval in both modes:**

```bash
node ace eval:retrieval --report                                     # dense; must still equal the Task 3 report exactly
node ace eval:retrieval --retrieval-mode=hybrid --ablate --report
node ace eval:retrieval --retrieval-mode=hybrid --suite=off_topic --verbose
```
Expected: the dense report is unchanged, and the hybrid run completes with `unresolvedChunks = 0`. Keep the report paths for Task 9.
- [ ] **Step 6: Commit** — `git commit -m "feat(rag): hybrid dense+BM25 retrieval with client-side RRF"`

---

### Task 6: Cross-encoder scoring utils

**Files:**
- Create: `admin/app/utils/rerank_score.ts`
- Modify: `admin/constants/ollama.ts`
- Test: `admin/tests/unit/rerank_score.spec.ts`

**Interfaces:**
- Produces:
  - `sigmoid(x: number): number`
  - `buildPairInput(queryIds: number[], passageIds: number[], maxLen: number, special: { cls: number; sep: number }): { inputIds: number[]; tokenTypeIds: number[] }`: produces `[CLS] q [SEP] p [SEP]`. Truncates the passage first, then the query only if the query alone exceeds `maxLen - 3`. Token types are 0 for the CLS/q/SEP segment and 1 for p/SEP.
  - `padBatch(rows: Array<{ inputIds: number[]; tokenTypeIds: number[] }>, padId: number): { inputIds: BigInt64Array; attentionMask: BigInt64Array; tokenTypeIds: BigInt64Array; dims: [number, number] }`
  - `mapFloorToRerankScale(floor: number, anchors: ReadonlyArray<readonly [number, number]>): number`: piecewise-linear, monotone, clamps to [0,1]. Anchors are sorted by the first element.
  - `applyRerankOrFallback<T>(candidates: T[], outcome: { ok: true; scores: number[] } | { ok: false; reason: string }, floor: number): { mode: 'reranked'; kept: Array<T & { rerankScore: number }>; belowFloor: number } | { mode: 'fallback'; reason: string }`: on `ok`, attaches scores, sorts descending (stable), and drops items below the floor. A length mismatch between `scores` and `candidates` counts as a fallback with the reason `'score count mismatch'`.
  - Constants:
    - `RAG_RERANK_MODEL_ID = 'Xenova/ms-marco-MiniLM-L-6-v2'`
    - `RAG_RERANK_MODEL_DIR = process.env.RERANK_MODEL_DIR ?? '/app/models/reranker'`
    - `RAG_RERANK_MAX_LENGTH = 512`
    - `RAG_RERANK_CANDIDATES = 15`
    - `RAG_RERANK_TIMEOUT_MS = 4000`
    - `RAG_RERANK_FLOOR_ANCHORS`: placeholder `[[0,0],[0.55,0.05],[RAG_MIN_FINAL_SCORE,0.2],[0.66,0.4],[1,1]]`. Clearly marked as uncalibrated; Task 8 replaces the middle three.

Placement decision: the cross-encoder replaces heuristic `finalScore` as both the order and the gate. It runs on the top `RAG_RERANK_CANDIDATES` of the pre-rerank order (heuristic order in dense mode, RRF order in hybrid). The floor applied to it is `options.minRerankScore ?? mapFloorToRerankScale(minFinalScore, RAG_RERANK_FLOOR_ANCHORS)`. That way the user's existing `rag.minRelevance` preset (Off/Lenient/Balanced/Strict, stored as a number on the heuristic scale) keeps its meaning without a new setting. On fallback, the heuristic path and the `minFinalScore` floor apply unchanged.

- [ ] **Step 1: Write the failing tests:**

```ts
test('sigmoid(0) is 0.5 and is monotone', () => { assert.equal(sigmoid(0), 0.5); assert.ok(sigmoid(3) > sigmoid(2)) })
test('pair input: CLS q SEP p SEP with segment ids', () => {
  assert.deepEqual(buildPairInput([5, 6], [7, 8, 9], 512, { cls: 101, sep: 102 }),
    { inputIds: [101, 5, 6, 102, 7, 8, 9, 102], tokenTypeIds: [0, 0, 0, 0, 1, 1, 1, 1] })
})
test('pair input truncates the passage to fit maxLen', () => {
  const r = buildPairInput([5, 6], [1, 2, 3, 4, 5, 6, 7, 8], 8, { cls: 101, sep: 102 })
  assert.deepEqual(r.inputIds, [101, 5, 6, 102, 1, 2, 3, 102])
})
test('padBatch pads to the longest row with mask 0', () => { /* rows of length 3 and 5 → dims [2,5]; mask row0 = [1,1,1,0,0] */ })
test('floor mapping interpolates between anchors and clamps', () => {
  const a = [[0, 0], [0.62, 0.5], [1, 1]] as const
  assert.equal(mapFloorToRerankScale(0, a), 0)
  assert.ok(Math.abs(mapFloorToRerankScale(0.31, a) - 0.25) < 1e-12)
  assert.ok(Math.abs(mapFloorToRerankScale(0.81, a) - 0.75) < 1e-12)
  assert.equal(mapFloorToRerankScale(1.5, a), 1)
})
test('rerank outcome ok: sorted by score, below-floor dropped', () => {
  const r = applyRerankOrFallback(['a', 'b', 'c'].map((id) => ({ id })), { ok: true, scores: [0.1, 0.9, 0.5] }, 0.3)
  assert.equal(r.mode, 'reranked'); assert.deepEqual(r.mode === 'reranked' && r.kept.map((k) => k.id), ['b', 'c'])
  assert.equal(r.mode === 'reranked' && r.belowFloor, 1)
})
test('rerank failure falls back with the reason', () => {
  assert.deepEqual(applyRerankOrFallback([{ id: 'a' }], { ok: false, reason: 'timeout' }, 0.3), { mode: 'fallback', reason: 'timeout' })
})
test('score count mismatch is a fallback, not a crash', () => { /* 2 candidates, 1 score → fallback 'score count mismatch' */ })
```

- [ ] **Step 2: Run and confirm FAIL.** `node --import ts-node-maintained/register/esm --test tests/unit/rerank_score.spec.ts`
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run and confirm PASS.**
- [ ] **Step 5: Commit** — `git commit -m "feat(rag): cross-encoder input, score mapping and fallback utils"`

---

### Task 7: CrossEncoderService, offline model packaging, latency bench

**Files:**
- Create: `admin/app/services/cross_encoder_service.ts`, `admin/scripts/fetch_reranker_model.sh`, `admin/commands/rag/rerank_bench.ts`
- Modify: `admin/package.json` (add `onnxruntime-node` 1.31.1 and `@huggingface/tokenizers` 0.2.0, pinned exactly like the other deps), `Dockerfile`

**Interfaces:**
- Consumes: Task 6 `buildPairInput`, `padBatch`, `sigmoid`, the constants.
- Produces:
  - `CrossEncoderService.isAvailable(): Promise<boolean>`: all four model files exist under `RAG_RERANK_MODEL_DIR/<model id>/`
  - `CrossEncoderService.score(query: string, passages: string[], timeoutMs?: number): Promise<{ ok: true; scores: number[]; ms: number } | { ok: false; reason: string }>`: never throws. Scores are probabilities in input order.
  - CLI `node ace rag:rerank-bench [--pairs=15] [--runs=20]`: prints `p50_ms`, `p95_ms`, `threads`, and `arch`.

Decisions this task fixes:
- **Runtime: `onnxruntime-node` plus the pure-JS `@huggingface/tokenizers`, not `@huggingface/transformers`.** transformers 4.x depends on `sharp ^0.35`, while admin pins `sharp 0.34.5`, so two libvips copies would load in one process. It also pulls in `onnxruntime-web`. The admin base image is `node:22-slim` (glibc), and `onnxruntime-node` ships linux x64 and arm64 CPU binaries. Verify with `ls node_modules/onnxruntime-node/bin/napi-v*/linux` after install; both `x64` and `arm64` must be present.
- **Model: `Xenova/ms-marco-MiniLM-L-6-v2`, `onnx/model_quantized.onnx` (int8, ~23 MB), plus `tokenizer.json`, `tokenizer_config.json` and `config.json`.** It has 22M params and one logit, and its model card says Apache-2.0. **Open question for the maintainer:** it was trained on MS MARCO, whose data terms are non-commercial. If that is unacceptable, swap the ID to `mixedbread-ai/mxbai-rerank-xsmall-v1` (Apache-2.0, roughly 3× slower), re-run Task 8, and change nothing else.
- **Packaging: baked into the image** in a `reranker-model` Docker stage that runs `fetch_reranker_model.sh /models/reranker`. The production stage then does `COPY --from=reranker-model /models/reranker /app/models/reranker`. The script pins a Hugging Face commit SHA and a SHA256 per file, the same way `PMTILES_SHA256_*` is pinned. Resolve both once with `curl -s https://huggingface.co/api/models/Xenova/ms-marco-MiniLM-L-6-v2` and `sha256sum`, and write them into the script. The model is architecture-independent, so one download serves both arches, and nothing is fetched at runtime. Developers run the same script with `RERANK_MODEL_DIR=./storage/models/reranker`.
- **Image size:** `onnxruntime-node` is 307 MB unpacked because it ships every platform. In the `production-deps` stage, after `npm ci`, prune the `darwin` and `win32` directories and the other arch's linux directory under `node_modules/onnxruntime-node/bin/`. Before `npm ci` in both deps stages, set the environment variable that skips the CUDA download in its postinstall; confirm the variable name by reading `node_modules/onnxruntime-node/script/install.js`. Record the before/after image size in the commit message.
- Session: module-scope `let sessionPromise` (services are not singletons; see `rag_relevance.ts`), created by a lazy `await import('onnxruntime-node')`, with `intraOpNumThreads = max(1, min(4, os.availableParallelism() - 1))`, `executionProviders: ['cpu']` and `graphOptimizationLevel: 'all'`. A module-scope single-flight promise chain serialises `score()` calls, so concurrent chats queue instead of oversubscribing the CPU that Ollama also needs. Timeouts use `Promise.race`. An ORT run cannot be cancelled, so a timed-out run still finishes before the next queued call starts. Document that.
- Passage text: `(full_title ?? article_title ?? '') + '\n' + text`. Query text is the preprocessed query **without** the `search_query:` prefix.
- Expected latency (an estimate to confirm in Step 3): roughly 13 GFLOP per pair at 512 tokens, so 15 pairs take about 0.5–1.5 s on a 4-core x86 and about 3–6 s on a Raspberry Pi 5. Chunks run around 750 real tokens (`TARGET_TOKENS_PER_CHUNK` 1500 at the conservative ratio 2), so the reranker sees only the first ~490 passage tokens of each.

- [ ] **Step 1: Write the failing test** `tests/unit/cross_encoder_service.spec.ts`: with `RERANK_MODEL_DIR` pointing to an empty temp dir, `isAvailable()` resolves `false`, and `score('q', ['p'])` resolves `{ ok: false, reason: 'model not installed' }` without importing `onnxruntime-node`. Assert by checking that the call takes under 50 ms and does not throw.
- [ ] **Step 2: Run and confirm FAIL.**
- [ ] **Step 3: Implement the service, script, bench command, `package.json` and Dockerfile changes.** Run `bash admin/scripts/fetch_reranker_model.sh ./admin/storage/models/reranker`, then `RERANK_MODEL_DIR=./storage/models/reranker node ace rag:rerank-bench`. Expected: it prints p50/p95. Sanity check: for the query "how long to boil water at altitude", a passage about boiling at altitude gets a higher score than a passage from `distractor-*`.
- [ ] **Step 4: Run the unit test and confirm PASS.** Build both arches: `docker buildx build --platform linux/amd64,linux/arm64 -t nomad-admin:rerank .`. Expected: the build succeeds. Run the bench inside the arm64 image (under QEMU it only proves the binaries load; time it on a real Pi 5 if one is available) and record p50/p95 for both arches in `admin/docs/faq.md` (Task 9).
- [ ] **Step 5: Commit** — `git commit -m "feat(rag): local ONNX cross-encoder service, baked model, latency bench"`

---

### Task 8: Wire the reranker into search; calibrate its floor

**Files:**
- Modify: `admin/app/services/rag_service.ts` (`searchSimilarDocuments`), `admin/app/services/rag_pipeline_service.ts`, `admin/app/services/eval_retrieval_service.ts`, `admin/commands/eval/retrieval.ts`, `admin/constants/ollama.ts` (replace the placeholder anchors and add a calibration table comment in the style of `ollama.ts:120-171`)

**Interfaces:**
- Consumes: Task 5 `SearchOptions`, stages. Task 6 `applyRerankOrFallback`, `mapFloorToRerankScale`. Task 7 `CrossEncoderService.score`.
- Produces: eval CLI `--rerank=none|cross-encoder` and `--min-rerank-score=<x>`; the report params record both. Trace fields from Task 5 are populated. `stagesOut.crossEncoded`; `candidates[].rerankScore`.

Placement in `searchSimilarDocuments` when `options.rerank`:
1. Build the candidate list as before: heuristic order (dense) or RRF order (hybrid).
2. Take the top `RAG_RERANK_CANDIDATES` and call `score(...)`.
3. Pass the result to `applyRerankOrFallback(..., floor)`.
4. If it returns `reranked`, set `finalScore = rerankScore`, fill `floorOut` from its counts, and apply `applySourceDiversity` to `kept`. The returned `score` is `rerankScore`; `metadata.semantic_score` stays.
5. If it returns `fallback`, continue down the non-rerank path unchanged and set `trace.rerankFallbackReason`.

- [ ] **Step 1: Write the failing test** in `rerank_score.spec.ts`. `resolveRerankFloor(minFinalScore: number, override: number | undefined, anchors)` (add it to `rerank_score.ts`) returns `override` when it is defined. Otherwise it returns `mapFloorToRerankScale(minFinalScore, anchors)`. `resolveRerankFloor(0, undefined, anchors) === 0` keeps "Off" meaning off.
- [ ] **Step 2: Run and confirm FAIL. Step 3: Implement. Step 4: Run and confirm PASS.**
- [ ] **Step 5: Calibrate the anchors.** Run the sweep over grid `G = 0 0.001 0.005 0.01 0.02 0.05 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9` for both modes:

```bash
for m in dense hybrid; do for x in $G; do
  node ace eval:retrieval --retrieval-mode=$m --rerank=cross-encoder --min-rerank-score=$x --suite=core
  node ace eval:retrieval --retrieval-mode=$m --rerank=cross-encoder --min-rerank-score=$x --suite=off_topic
done; done
```

Pick the anchor values by these rules, using the dense-mode sweep; it sets the constants for both modes, and the hybrid sweep is recorded alongside for the record:
  - **Strict** (anchor for 0.66) = the largest `x` in `G` where core recall@k for k = 1, 3, 5 and 10 equals the dense no-rerank baseline and `emptyRateOnAnswerable` = 0.
  - **Balanced** (anchor for `RAG_MIN_FINAL_SCORE`) = the smaller of two values: the smallest `x` where core `nonEmptyRateOnRefusal` reaches its minimum over `G`, and the grid value one step below Strict.
  - **Lenient** (anchor for 0.55) = Balanced / 2.

Write the table (x, recall@5, precision@5, emptyOnAnswerable, nonEmptyOnRefusal, off_topic leaked) into the constant's doc comment, and replace the placeholder anchors.
- [ ] **Step 6: Commit** — `git commit -m "feat(rag): cross-encoder rerank stage with calibrated floor mapping"`

---

### Task 9: Ship gate, then settings UI and docs for whatever passes

**Files:**
- Create: `admin/app/utils/eval/rag_gate.ts`, `admin/tests/unit/eval_rag_gate.spec.ts` (the `eval_` prefix puts it under `npm run test:eval`)
- Modify: `admin/commands/eval/compare.ts` (add `--gate`), `admin/app/controllers/settings_controller.ts:83-110`, `admin/inertia/pages/settings/models.tsx` (after the `minRelevance` Select at ~line 365), `admin/constants/ollama.ts` (`RAG_DEFAULT_RETRIEVAL_MODE`), `admin/tests/eval/README.md`, `admin/docs/faq.md`, `README.md` (line 44), `FAQ.md`

**Interfaces:**
- Produces: `decideRagGate(baseline: Record<string, number>, candidate: Record<string, number>, opts?: { minPrecisionGain?: number }): { pass: boolean; reasons: string[] }`, plus `RAG_GATE_MIN_PRECISION_GAIN = 0.02`. Inputs are the reports' flat `metrics` objects.

Gate rule. Pass only if every condition holds; the retrieval tier is deterministic, so there is no tolerance band:
- `recall@1`, `recall@3`, `recall@5` and `recall@10`: candidate ≥ baseline − 1e-9 (**no recall loss**).
- `emptyRateOnAnswerable`: candidate ≤ baseline + 1e-9.
- `nonEmptyRateOnRefusal`: candidate ≤ baseline + 1e-9.
- `precision@5`: candidate ≥ baseline + 0.02 (**precision gain**, the same size as the harness's default noise band, so the gain is worth shipping).
- `compare --gate` also requires equal `corpusFingerprint` and equal `meta.params.suite`. It runs the core-suite gate, and with a second pair of reports, a non-regression check on the `off_topic` suite: `nonEmptyRateOnRefusal` must not rise. The plain `eval:compare` default tolerance (0.02) would allow a recall drop, so it is **not** the gate.

- [ ] **Step 1: Write the failing tests:**
  - Identical metrics → `pass: false`, with reasons containing `precision@5 gain 0.000 < 0.02`.
  - `precision@5` +0.03 with equal recall → `pass: true`.
  - `precision@5` +0.1 but `recall@5` −0.005 → `pass: false`, reason mentions `recall@5`.
  - `nonEmptyRateOnRefusal` up 0.2 → `pass: false`.
  - A missing metric key → `pass: false`, reason `missing metric recall@10`.
- [ ] **Step 2: Run and confirm FAIL. Step 3: Implement `rag_gate.ts` and `compare --gate`. Step 4: Run and confirm PASS** (`npm run test:eval`).
- [ ] **Step 5: Run the gate** for three candidates against a same-session dense baseline:

```bash
node ace eval:corpus --ingest
node ace eval:retrieval --suite=core --report                                      # B  (dense, no rerank)
node ace eval:retrieval --suite=core --retrieval-mode=hybrid --report              # C1
node ace eval:retrieval --suite=core --rerank=cross-encoder --report               # C2
node ace eval:retrieval --suite=core --retrieval-mode=hybrid --rerank=cross-encoder --report  # C3
# repeat all four with --suite=off_topic → B', C1', C2', C3'
node ace eval:compare B.json C1.json --gate --off-topic=B'.json,C1'.json   # likewise C2, C3
```
Expected: each run prints PASS or FAIL with reasons. Record all four metric rows in `tests/eval/README.md` under a new "Hybrid and rerank" section. Precision@5 on this corpus is driven mostly by the floor; at the current fingerprint the baseline is 0.488, not the spec's 0.524. Hybrid alone keeps the heuristic gate, so it may move precision little. Report that honestly.
- [ ] **Step 6: Apply the outcome.**
  - If **C1 passes**: set `RAG_DEFAULT_RETRIEVAL_MODE = 'hybrid'`, which makes fresh installs start on v2 via `initialIndexState`. Existing installs stay on dense until they migrate.
  - If **C2 or C3 passes**: the reranker stays **opt-in** (off by default) because of its CPU latency.
  - Promote the new default configuration's core report: `node ace eval:compare <report> --promote=retrieval`.
  - In Settings > Models, show only the passing options:
    - a "Retrieval method" Select: "Semantic (default)" / "Semantic + keyword (hybrid)". When `rag.indexState` is `v1`, choosing hybrid opens a confirm dialog with the preflight size, then calls `POST /api/rag/index-migration/start`. During migration it shows `copied/total` from `GET /api/rag/index-migration`. In `v2_retaining_v1` it offers a "Remove old index (frees N GB)" button.
    - a "Re-rank passages with a local model" Switch, with help text built from the measured p50 numbers.
  - If **nothing passes**: ship no UI. Leave the defaults (`dense`, reranker off, fresh installs on v1), keep the code and the eval flags for future tuning, and say so in the README section.
- [ ] **Step 7: Write the docs.**
  - `admin/docs/faq.md`: what hybrid/rerank do, the migration's disk need (~9 KB × 1.25 per chunk, old index kept until removed), the measured latency per arch, that the reranker is English-only, and the rollback command.
  - `README.md:44`: append "hybrid keyword + semantic search and optional local re-ranking" only if something shipped.
  - `FAQ.md`: one line pointing at the admin FAQ entry.
- [ ] **Step 8: Run `npm run test:unit`.** Expected: no new failures beyond the 7 pre-existing ones.
- [ ] **Step 9: Commit** — `git commit -m "feat(rag): eval-gated rollout of hybrid retrieval and reranker"`
