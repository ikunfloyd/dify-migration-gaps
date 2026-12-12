# Reproduction log

> **ARMED 2026-09-28.** Issue [#43062](https://github.com/langgenius/dify/issues/43062) opened.
> Budget ends **2026-10-19**; my own check-in is **2026-10-12**, ahead of the stale bot.
>
> **My own time budget for this line of work — not a deadline on anyone else.** Nobody upstream
> owes this a reply, and an unanswered issue is a normal outcome on a busy repository. The rule
> exists so that *I* do not keep pouring effort into it out of sunk cost: *21 days after an issue is
> opened, that date gets written here, and on it I stop investing further engineering time and
> publish the analysis as it stands.* Nothing about it asks upstream for anything.
>
> Two practical notes. Earliest sensible opening date was **2026-09-02**, chosen so the window did
> not start during a stretch when I could not follow up. And upstream's stale workflow closes an
> issue after 15 days of inactivity plus a 3-day grace period (`.github/workflows/stale.yml` at the
> pinned commit — an externally controlled setting that may have changed since), so a 21-day budget
> would outlast the bot; my own check-in point is therefore around day 14.

**Anchors in this log are as-of their own section.** Sections dated 2026-08-21 and 2026-09-04 cite
line numbers at 1.16.0 (`5c6372d`); the 2026-09-18 section and `docs/upstream-facts.md` cite 1.17.1
(`8387590`). That is deliberate — this log records what was observed when, and rewriting old
sections to new numbers would falsify the record. `baselines/1.17.1/anchor-map.md` maps between them.

Append-only, written during the session it describes. Timestamps come from the commands
themselves (`date -u`, container clocks, the driver script's own clock) rather than from memory —
but a reader has no way to verify that from the repository alone, so treat them as the author's
record, not as attested time. Failures stay in: the two failed tenant-creation attempts below are
the reason the flag disclosure exists at all.

## Conventions

- **Bed**: a single Dify v1.16.0 stack booted from the upstream `docker/` compose files, in its own
  Compose project, isolated from anything else on the machine. No modifications to upstream images.
- Every assertion is either an observation (something a command printed) or an anchor
  (`path:line` at the pinned commit). Inferences are labelled as such inline.
- The experiment's response bodies land in `evidence/` with UUID-shaped values replaced by a
  prefix-plus-hash pseudonym; structure and keys are untouched. They are neither raw nor a
  reconstruction. Steps outside the driver script (boot, tenant creation) are recorded here in
  prose, with the config snapshot in `evidence/bed-config-snapshot.txt`.

---

## 2026-08-21 — Bed prepared

- Upstream compose skeleton copied out of a read-only v1.16.0 checkout (commit `5c6372d`) into a
  standalone working directory. Nothing in the source checkout was modified.
- All required images already present locally at tag `1.16.0`, so the boot needs no registry access:
  `dify-api`, `dify-web`, `dify-agent-backend`, `dify-agent-local-sandbox`, `dify-plugin-daemon`,
  plus `postgres`, `redis`, `weaviate`, `nginx`, `squid`.

## 2026-08-21T17:27:12Z — Bed booted

`docker compose up -d`, own Compose project, ports bound to `127.0.0.1` only. 14 containers.
API answered `GET /console/api/setup` → `{"step":"not_started"}` at **17:36:32Z** (≈9 min, all of it
database migration and gunicorn boot; no image pulls).

## 17:39:31Z — Tenant A

`POST /console/api/init` (the `INIT_PASSWORD` gate — its result lives in the Flask session, so the
cookie jar must be carried into the next call) → `POST /console/api/setup` → HTTP 201.
`setup` takes the password **in plain text**; `login` takes it **base64-encoded**. Upstream's own
docstring is explicit that this is obfuscation, not encryption
(`api/libs/encryption.py:1-9`).

## 17:41:49Z — Tenant B: two failures, then a config disclosure

| Attempt | Config | Result |
|---|---|---|
| 17:41:49Z | stock | `flask create-tenant` → `AccountRegisterError: 400 Bad Request: Account not found.` |
| 17:43:36Z | `ALLOW_CREATE_WORKSPACE=true` | same failure |
| 17:46:15Z | `+ ALLOW_REGISTER=true` | `Account and tenant created.` |

Both are needed, for different reasons: `create_account` raises `AccountNotFound` when registration
is disabled (`api/services/account_service.py:438-441`), and tenant creation is separately gated
(`:1328-1333`). No console endpoint for creating a workspace was found among the routes read in
`api/controllers/console/workspace/workspace.py`, and `/console/api/setup` is one-shot — so on a
stock stack there is no route to a second tenant *that this survey found*. Other supported entry
points were not exhaustively enumerated.

**Disclosure.** The bed therefore runs with two non-default flags: `ALLOW_REGISTER=true`,
`ALLOW_CREATE_WORKSPACE=true`. Neither is read anywhere on the import path under test; they gate
account registration and workspace creation only. `DSL_EXPORT_ENCRYPT_DATASET_ID` is **absent from
the container environment**, so the app uses its declared default of `True`
(`api/configs/feature/__init__.py:1210-1213`). Captured, rather than asserted:
`evidence/bed-config-snapshot.txt` holds the `env` output and the image id.

## 17:50:12Z / 18:00:18Z — The experiment, run twice

One dataset, one workflow app with a single `knowledge-retrieval` node, one export, three imports.
Driver: `scripts/repro_kr_dataset_drop.py`.

Run once at 17:50:12Z, then **re-run at 18:00:18Z after I re-read the first bundle**.
The first run recorded `warnings` via `.get("warnings", [])`, which cannot distinguish an empty
array from a missing key, and it asserted rather than checked whether the target tenant could see
the surviving dataset. Both were fixed in the driver and the run repeated; only the second bundle is
kept, because the first one cannot support the sentences written about it. Results were identical
where the two overlap. Evidence: `evidence/kr-dataset-drop-2026-08-21T180018Z.json`.

Control 1 and the experiment used the **byte-identical** exported artifact. Control 2 by
construction did not: exactly one substring differs (the single `dataset_ids` element, ciphertext
replaced by the plaintext UUID), and it carries its own sha256 in the evidence bundle. Each run's
artifact hash is recorded alongside it.

| Run | Tenant | `dataset_ids` value sent | Import status | `warnings` | Persisted `dataset_ids` |
|---|---|---|---|---|---|
| Source app | A | plaintext UUID | `completed` | `[]` | **preserved** |
| **Control 1** | A → A | ciphertext (64 B) | `completed` | `[]` | **preserved** |
| **Experiment** | A → B | ciphertext (64 B) | `completed` | `[]` | **`[]` — dropped** |
| **Control 2** | A → B | plaintext UUID | `completed` | `[]` | **preserved** |

What each row rules out:

- **Control 1** — the exported artifact is not corrupt, and import does not drop dataset ids in
  general. What differs between this row and the experiment is the target tenant — together with
  everything that necessarily travels with it (the acting account, that tenant's workspace state).
  The source anchors, not this row alone, are what narrow the cause to the tenant-keyed decrypt.
- **Experiment** — the reference is gone from the persisted graph, and the import API response
  carried `status: "completed"` with an explicitly present, empty `warnings` array
  (`warnings_key_present: true` — an absent key would be a different and weaker observation). So
  *the import API response* said nothing about the discard. Server logs, the web UI and any other
  channel were not examined, and no claim is made about them. This is the finding.
- **Control 2** — same target tenant, same app shape, but a *readable* id: it survives into B's
  persisted graph while B's own dataset list is empty (`dataset_visible_to_target_tenant: false`,
  `target_tenant_dataset_count: 0`). So the element removed in the experiment was removed on the
  branch taken when `decrypt_dataset_id` returns `None` — not by an existence or ownership check,
  because this path performs none. (Note what this does *not* say: it does not isolate *why*
  decryption returned `None` — bad base64, padding, or a non-UUID result would all land in the same
  branch — and it does not argue that persisting a dangling foreign id is correct behaviour.)

Expected behaviour, for the record, is **not** "the import should fail", and not that the reference
should be restored, kept, or checked for existence. It is narrower: when a non-empty input element
is omitted, say so. The Agent path is cited only as proof that the structured-warning channel
already exists and is already used for unresolvable references
(`api/services/agent/dsl_service.py:530-544`) — its mechanism is *not* the same one (it holds
plaintext ids and queries the target tenant, so it knows the resource is genuinely missing; this
path only knows that a value would not decode). The machinery it uses is wired up in the very file
where the drop happens (`app_dsl_service.py:529`, `:708-711`).

Not tested at the time this section was written: what the node does at execution time with an
empty `dataset_ids`. Addressed below, 2026-09-04.

---

## 2026-09-04 — Runtime execution behaviour (do-not-claim item #12)

Same bed (`~/dify-oss-bed/docker`), brought back up via `docker compose up -d` after 9+ days
stopped. Postgres data volume survived the stop/start, so `/console/api/setup` still reported
`finished` from the 2026-08-21 session — but the original tenant A/B credentials were never
persisted anywhere outside that session's memory, so two fresh tenants were created instead of
reusing A/B: `flask create-tenant --email c-runtime@example.invalid` and
`--email d-runtime@example.invalid` (both require `ALLOW_REGISTER=true` and
`ALLOW_CREATE_WORKSPACE=true`, already set from the original bed disclosure — see E2).

Driver: `scripts/repro_kr_runtime_execution.py`. It repeats the cross-tenant import (tenant
C → tenant D, same mechanism as the original experiment) and then single-step-runs the
knowledge-retrieval node via `POST /console/api/apps/{app_id}/workflows/draft/nodes/{node_id}/run`
in both tenants.

First attempt (`evidence/kr-runtime-execution-2026-09-04T084119Z.json`, kept rather than deleted)
failed identically in both tenants with `error: "weights is required"` — a defect
in the test DSL, not the system under test: `multiple_retrieval_config.reranking_mode:
"weighted_score"` requires a `weights` object that the minimal DSL never supplied
(`knowledge_retrieval_node.py:229`), and that check runs before `dataset_ids` is ever consulted.
Fixed by switching `reranking_mode` to `"reranking_model"` with no model configured, which takes
the `else: reranking_model = None` branch instead (same file, `:232`) — a test-fixture fix, kept
local to the new script (`source_dsl_runnable`) rather than touching the already-evidenced
`repro_kr_dataset_drop.source_dsl`.

Second attempt: `evidence/kr-runtime-execution-2026-09-04T084155Z.json`.

| Run | Tenant | `dataset_ids` | Node status | `error` | `outputs.result` |
|---|---|---|---|---|---|
| Control | C (source) | present, but dataset has 0 indexed documents | `succeeded` | `null` | `[]` |
| Experiment | D (cross-tenant import) | dropped by the D1 defect | `succeeded` | `null` | `[]` |

What this shows: the node does not error when `dataset_ids` is empty. It returns a normal
`SUCCEEDED` result with no findings — indistinguishable, at the API level, from a query that
legitimately matched nothing.

What this does **not** show, and the control cannot be stretched to claim: the control dataset
had zero indexed documents, so it *also* took the empty-`available_datasets_ids` short circuit at
`dataset_retrieval.py:121-123` (see upstream-facts.md D9) — `_get_available_datasets` filters out
datasets with no completed/enabled documents the same way it filters out an empty `dataset_ids`
list. The control and the experiment therefore ran the identical code path, not two different
ones. That the *specific* branch taken differs between "reference dropped" and "real empty
result" is established by reading the source (D8's anchors), not demonstrated live here. A
tighter control would index real content into the tenant-C dataset first — not done in this
session; noted rather than silently skipped.

---

## 2026-09-04 (continued) — RAG-pipeline DSL import (S4)

Same bed, same tenants C and D. Driver: `scripts/repro_kr_dataset_drop_rag_pipeline.py`, same
four-row shape as the original experiment (source, control 1 same-tenant, experiment cross-tenant)
minus control 2 — plaintext-vs-tenant is not reachable here (see below).

First obstacle, found by reading `rag_pipeline_dsl_service.decrypt_dataset_id` before running
anything: unlike the app-DSL path (D2), it has **no plain-UUID short circuit** — it always
attempts AES decryption, on every import, including a pipeline's very first one. A hand-authored
DSL with a plaintext dataset_id in a `knowledge-retrieval` node would therefore be dropped on its
own bootstrap import — there would be nothing left to export. Worked around by importing a
pipeline with only the required `knowledge-index` node (import fails without one: "DSL is not
valid, please check the Knowledge Index node."), then attaching the `knowledge-retrieval` node
afterward via `POST .../workflows/draft` (`sync_draft_workflow` — writes the graph verbatim, never
calls `decrypt_dataset_id`). This is also why there is no control-2 analogue for this path: control
2 in the original experiment relied on a plaintext id surviving import in the *target* tenant to
show the drop isn't an existence check; here a plaintext id can't survive import in *any* tenant,
so that particular control question doesn't apply the same way.

Ran clean on the first attempt with a real DSL (no fixture bugs this time).
Evidence: `evidence/kr-dataset-drop-rag-pipeline-2026-09-04T085016Z.json`.

| Run | Tenant | `dataset_ids` sent | Import status | `warnings` key present | Persisted `dataset_ids` |
|---|---|---|---|---|---|
| Control 1 | C → C | ciphertext (64 B) | `completed` | no | **preserved** |
| Experiment | C → D | ciphertext (64 B), byte-identical to control 1 | `completed` | no | **`[]` — dropped** |

Two things beyond the drop itself, both checked rather than assumed:

- **Export encryption is unconditional here.** `_append_workflow_export_data` calls
  `encrypt_dataset_id` with no `DSL_EXPORT_ENCRYPT_DATASET_ID` (or any other flag) check anywhere
  in `rag_pipeline_dsl_service.py`. Unlike the app-DSL path, there is no environment variable that
  turns this off for future exports.
- **The response schema has no `warnings` field, not just an empty one.** The driver asserts this
  explicitly (`response_has_warnings_key: false` in the evidence, and the script raises if a
  `warnings` key is ever present in an import response — a canary in case a future upstream change
  adds one). `RagPipelineImportResponse`
  (`controllers/console/datasets/rag_pipeline/rag_pipeline_import.py:51-57`) simply has no such
  field. R1's reporting channel (`DslImportWarning` / `COMPLETED_WITH_WARNINGS`) isn't merely
  unused on this path the way it is on the app-DSL path (R3) — there's nowhere for it to report
  into without a schema change first.

Updated `docs/upstream-facts.md` S4 from "not tested" to confirmed + live, and do-not-claim item 2
now names RAG-pipeline DSL as a second confirmed carrier rather than a scope-bounding exception.


---

## 2026-09-18 — Re-pinned to 1.17.1, everything re-run

Upstream shipped **1.17.1** on 2026-09-10 (`8387590ace4a094de812b7847fc6a4c3a27cd52b`), **1501
commits** past the 1.16.0 baseline this analysis was written against, and both files carrying the
defect had commits in between — `app_dsl_service.py` 13 of them, one landing the same day this
section was written. Filing against a month-old tag invites "can you confirm on latest?", and with
upstream's stale bot at 15 days plus a 3-day grace, a wasted round trip is expensive. So the
baseline moved and everything was re-done rather than argued about.

### What was checked before touching anything

`git blame` at 1.17.1 dates the defect. The app-DSL drop (`:653-664`) was last touched
`1117b6e72d7`, **2026-04-10** — but that commit is `refactor: convert appmode misc if/elif to
match/case (#34869)`, which reindented the block rather than writing it; the logic came from
`2e9997110a`, **2025-04-03** (#17353). The RAG-pipeline drop (`:571-580`) blames to
`85cda47c70a`, **2025-09-18** (#25360), which did introduce it —
a year to the day. `decrypt_dataset_id` (`:1107-1129`) splits between `2e9997110a1` (2025-04-03) and
`598ec07c911` (2025-09-08). In `git diff 1.16.0..1.17.1` the comprehension lines appear only as
*context*, never on either side of a hunk — the behaviour is stable across that span.

Also checked before building anything: no upstream issue reports this. Three searches
(`dataset_ids`; knowledge-retrieval + import + workspace; `DslImportWarning` /
`COMPLETED_WITH_WARNINGS`) turned up nothing matching. #42087 has a similar *symptom* (workflow
retrieval returns `{"result":[]}`) but is Cloud, single-workspace, retrieval-testing-works, root
cause unidentified — not this path. #42499 mentions RAG-pipeline import but is an RBAC regression.

### Bed

New, isolated from the 1.16.0 one rather than upgrading it, so both remain runnable: 1.17.1's own
`docker/` compose files copied to `~/dify-oss-bed-1.17.1/docker`, `COMPOSE_PROJECT_NAME=difybed1171`,
ports `127.0.0.1:18092`/`18454`. Same two non-default flags disclosed for the original bed
(`ALLOW_REGISTER`, `ALLOW_CREATE_WORKSPACE`); `DSL_EXPORT_ENCRYPT_DATASET_ID` again absent from the
environment, so the declared default `True` applies. Images pulled fresh — digests and the effective
container env are in `baselines/1.17.1/evidence/bed-config-snapshot.txt`, which unlike the 1.16.0
bundles also records the upstream commit the run was made against. That omission in the earlier
bundles is real: nothing inside them says which version produced them, only the filename date.

API answered `/console/api/setup` about 10s after `compose up`. (An earlier poll reported "ready"
off a 502 from nginx — the readiness condition was too loose and was tightened to match on `"step"`.)

Tenant A via `/console/api/init` → `/console/api/setup`. Tenants B, C, D via `flask create-tenant`.
**New operational detail:** at 1.17.1 that command prompts for a language and therefore aborts
(`Language: Aborted!`) under `docker compose exec -T`; `--language en-US` must be passed explicitly.
The 1.16.0 log does not mention this because the prompt was not hit there.

### The three existing drivers, unmodified

None needed adaptation. The console paths, the DSL version (`CURRENT_APP_DSL_VERSION = "0.7.0"`,
unchanged between baselines) and the import payload shape all still match. The RAG-pipeline
controller was refactored to `@model_validate(RagPipelineImportPayload)` between baselines, but the
accepted body did not change.

| driver | result on 1.17.1 |
|---|---|
| `repro_kr_dataset_drop.py` | `dropped_without_report: true`, control 1 preserved, control 2 preserved — identical to 1.16.0. `warnings_key_present: true`, `warnings: []`, `status: "completed"` |
| `repro_kr_dataset_drop_rag_pipeline.py` | `dropped_without_report: true`, control 1 preserved, `response_schema_has_no_warnings_field: true` — the script's canary (it raises if a `warnings` key ever appears) did not fire |
| `repro_kr_runtime_execution.py` | node `succeeded`, `error: null` |

Evidence: `baselines/1.17.1/evidence/`.

### D9's caveat, discharged

The 2026-09-04 section closed by naming a limitation instead of hiding it: the control dataset had
zero indexed documents, so `_get_available_datasets` filtered it out with the same `having(count>0)`
predicate an empty `dataset_ids` trips, and control and experiment ran the *same* short circuit. New
driver `scripts/repro_kr_runtime_tighter_control.py` fixes that — it uploads a document with
deliberately distinctive invented tokens ("zarnathine protocol"), waits for `indexing_status:
completed`, confirms via hit-testing, and only then builds the app.

| | `dataset_ids` | node status | `result` |
|---|---|---|---|
| Control — tenant C, dataset **with** indexed content | 1 id | `succeeded` | **2 records** |
| Experiment — tenant D, cross-tenant import | dropped to `[]` | `succeeded` | 0 records |

The control now demonstrably does not take the experiment's short circuit. Two failures on the way,
both kept: the first run assumed `draft_node()` returned a graph when it returns `(node_id,
node_data)`, and the first patch still routed through the sibling script's `run_node()`, whose query
is hardcoded to an unrelated question — which would have made the control return `[]` for entirely
the wrong reason and looked like a confirmation. A local `run_query()` taking the caller's query
replaced it.

What this still does **not** show, and do-not-claim #12 now says so explicitly: that an operator can
tell the two apart. Both read `SUCCEEDED` + `result: []`.

### Re-anchoring the ledger

Every fact relocated section by section, each anchor established by opening the file at 1.17.1 and
quoting the decisive lines rather than adjusting the old number to fit. Every fact graded as
anything other than "moved" was then re-checked by trying to refute it.

43 facts: 2 same anchor, 29 moved, 8 need rewording, 4 changed, **none overturned as a whole**
(individual sub-claims inside the reworded and changed rows did fall — E1, E6). Two refutations
succeeded, both narrowing an overstatement rather than overturning a fact — D6 had been called a
reword on the grounds that a `target_tenant_id` local was new behaviour (it is not; the 1.16.0
assignment sat in the same create-branch), and E2 had been called a change when only the anchors and
the raised class moved. Full comparison: `baselines/1.17.1/anchor-map.md`.

Two errors in the ledger itself surfaced, neither caused by the version bump:

- The CSRF half of E5 cited `wraps.py:564-580`. That was never a CSRF anchor at *either* baseline —
  at 1.16.0 those lines were `decrypt_password_field`. Real anchor: `api/libs/token.py:197-227`.
- S4 said "plus **two** ways it is worse" and then listed three. Now three, and (c) is wider than
  written: the RAG decoder has no post-decrypt UUID validation either, so a non-empty garbage decode
  survives into the persisted graph where the app-DSL path would reject it.

E1 lost half a claim: `ALLOW_REGISTER`/`ALLOW_CREATE_WORKSPACE` now **do** ship in an env example
(`shared.env.example:28-29`), which they did not at 1.16.0. E6 lost more — `/console/api/workspaces/current`
does not exist at 1.17.1 at all, so "POST-only" is not a thing to say about it any more.

### Sweep for carriers the ledger missed

`grep -rn 'pad(\|unpad('` over non-test `api/` returns exactly four DSL hits across two files;
`grep -rn '"dataset_ids"\] ='` exactly five assignment sites across three. **Still exactly two
silent-drop implementations. No third carrier discards a reference.**

Two *propagation* paths were missing from the ledger, though, and one of them matters:

- **The migration-package mover** (`services/data_migration/`) — upstream's own cross-tenant bulk
  mover, i.e. the tool an operator would actually reach for to do what this analysis does by hand.
It delegates to the app-DSL carrier both ways and does not read the warning channel
  either: `import_service.py:345` treats `COMPLETED_WITH_WARNINGS` as success without inspecting
  the list. Fixing the app-DSL branch
  alone would not surface anything here. Recorded as R6/S6 and, because it has **not** been run,
  fenced by new do-not-claim #14.
- The recommended-app catalog / explore templates, same delegation, same silence.

The reporting side got more precise too: exactly **six** `DslImportWarning` construction sites exist
repo-wide, all in `agent/dsl_service.py`, covering six classes of unresolvable reference — the ledger
had cited one. And exactly three sites set `COMPLETED_WITH_WARNINGS`, one of which
(`dsl_version.py:19`, extracted since 1.16.0) is shared by all three importers, making it the only
route by which a RAG-pipeline import can return that status — for version skew, never for a lost
reference.

### Re-derivation from source

The core questions were answered from source a second time without consulting the earlier notes,
so a wrong premise would surface as a rejection rather than be confirmed by suggestion. The
conclusions held and two were sharpened: the RAG decoder's missing post-decrypt UUID validation
(above), and that `RagPipelineImportResponse`'s base sets `extra="ignore"` (`api/fields/base.py:9`),
so a warnings field cannot arrive by accident — the schema change really is a prerequisite.

### Time budget

Still not armed. No upstream issue has been opened.

---

## 2026-09-26 — Before/after run against a patched build

Not a defect reproduction: a check that the proposed fix in `fix/` does what it claims, and that it
does not warn about imports that lost nothing. Same bed as the 1.17.1 section
(`~/dify-oss-bed-1.17.1/docker`, project `difybed1171`), same driver, unmodified in substance.

The patch was ported into the running 1.17.1 container rather than rebuilt from `main`: the block
it replaces is byte-identical at both revisions, and the bed is what exists. Stated because it
bounds the claim — the patch has been *executed* on 1.17.1, and only *applied and compiled* against
`main`.

| run | unpatched | patched |
|---|---|---|
| Control 1 — A → A, byte-identical artifact | `completed`, preserved | `completed`, preserved |
| **Experiment — A → B** | `completed`, `warnings: []` | **`completed-with-warnings`**, one warning |
| Control 2 — plaintext id → B | `completed`, preserved | `completed`, preserved |
| `dropped_without_report` | `true` | `false` |

Evidence: `fix/evidence/kr-dataset-drop-PATCHED-2026-09-26T064145Z.json`. Five unit tests were run
in the same container against the patched service; all pass, and four of the five fail if the loop
is reverted (the fifth pins behaviour that must not change).

One driver defect found and fixed along the way, which had been latent since 2026-08-21: the
experiment step's `shows` narration was a hardcoded sentence asserting that the response "reported
completed without a non-empty warnings list". Against a patched build that sentence became false
while sitting beside the JSON that contradicted it. It is now derived from the observed response.
The earlier bundles are unaffected — the sentence was accurate for the runs that produced them —
but a hardcoded narration in an evidence bundle was a latent way to publish something untrue, and
the same class of mistake is worth watching for elsewhere.

Afterwards the bed was restored to pristine 1.17.1 and the driver re-run to confirm the restoration:
`dropped_without_report` back to `true`.

### Time budget

Still not armed. No upstream issue has been opened.

---

## 2026-09-27 — Before publishing

Before making the repository public I went back over the patch, the prose and the history.
Recorded here because several of its findings were defects in this log and in the evidence, not in
Dify.

**Two things in the published evidence were wrong, and both are fixed by re-running rather than by
editing the bundle.**

The tighter-control section above said the driver "confirms via hit-testing" before building the
app. The bundle for that run records `http: 400, records: 0` — the call failed and the script
recorded the status without checking it, so a failed step was narrated as a successful
confirmation. The cause: `retrieval_model` must be supplied in full. Omitting it defaults to
semantic search, which on a bed with no embedding model configured returns
`"Default model not found for text-embedding"`; supplying it partially fails the same way. The
driver now sends the complete keyword configuration and raises if the corpus does not come back
retrievable. Re-run clean on 2026-09-27: `http: 200, records: 2`.

The same bundle also carried an HMAC-signed file-preview URL with its `nonce` and `sign` intact.
`redact_body` substitutes UUID-shaped strings only — it is a targeted scrubber, and signed query
parameters are not UUID-shaped, so they passed straight through. They are authentication material
and prove nothing about the defect. They are now stripped by name, and the omission is called out
in the function so the next thing a response starts carrying gets considered rather than assumed.

A third, latent: the experiment step recorded `dataset_ids` unredacted while both controls
redacted theirs. It never leaked, for the only reason that matters here — that list is empty
whenever the defect reproduces. It would have leaked the moment it did not.

The 2026-09-18 tighter-control bundle is therefore replaced by the 2026-09-27 re-run rather than
corrected in place. Same bed restored to pristine 1.17.1 first, so it measures the defect and not
the patch; the verdict is unchanged (control 2 records, experiment 0).

**Wording changed, which an append-only log should say out loud.** Two passages framed the age of
the code as a comment on upstream's attention ("across 1501 commits nobody edited them") and
described the migration mover as adding "a second layer of silence". Code age shows persistence,
not neglect, and the mover not reading the warning list is a mechanism, not an accusation. Both
were reworded. No observation was altered — the anchors, dates and measurements are as they were.

**Also corrected, from the same pass:** the front page described the ledger's grade vocabulary
wrongly and promised permalinks where the repo carries `path:line` anchors; "0 refuted" overstated
a result in which two sub-claims (E1, E6) were in fact refuted; a CODEOWNERS sentence survived in
the ledger claiming it routes issues, which it does not; "the failure is not surfaced anywhere"
outran the two channels actually examined; and "there is no third implementation" was stated as
proven where two syntactic greps can only support "none was found". A `LICENSE` and a
`THIRD-PARTY-LICENSES.md` were added: the repo quotes ~46 lines of Dify source and ships a patch,
and Apache 2.0 section 4(a) wants the licence travelling with them.

### Time budget

Still not armed. No upstream issue has been opened.

---

## 2026-09-28 — Filed upstream

[#43062](https://github.com/langgenius/dify/issues/43062), app-DSL carrier, on the `🕷️ Bug report`
template. Title: *Workflow DSL import drops knowledge-retrieval dataset_ids across workspaces
without reporting it*. Version field `1.17.1`, deployment `Self Hosted (Docker)`, no security
label. Rendering checked in the form's preview before submitting: code fences, tables and inline
code all came through, and the outer wrapper fences from the draft file were correctly left out.

The framing changed materially in the last review before filing, and the reason is worth recording.
Every earlier draft opened on `flask create-tenant`, two non-default flags and a non-TTY prompt —
which reads as an exotic self-hosted configuration and invites "multi-tenant self-hosted isn't
supported, just rebind after import". The actual trigger is moving a DSL between **two
installations**: every install generates its own tenant ids, and the tenant id is the entire key.
Staging to production, a colleague's export, a community template. That case had been sitting in
the analysis the whole time without ever being stated, because the reproduction bed used two
tenants on one instance and the writing followed the bed instead of the defect.

Four checkable errors were fixed in the same pass. The worst: the blame date was off by seventeen
months and pointed at `1117b6e72d`, which is a `match/case` refactor that reindented the
comprehension rather than writing it — the logic came from #17353 on 2025-04-03. As filed, the
issue says so explicitly, because a maintainer's first move on "git blame dates this to" is to run
git blame.

Also: neither draft named its import endpoint or said the persisted ids live in the draft rather
than the import response; issue A told the reader to run the node while the linked driver
configures `weighted_score` without `weights`, so following it would have produced
`weights is required` and looked like the runtime claim was false; and "chat apps carry
`dataset_ids` in `model_config`" is falsifiable with one grep — that field does not exist there.

Observed within minutes of filing: a bot, `ghfind-review`, applied a `review: low` label, which is
an author-reputation score ("ghfind author score"), not an assessment of the report. A new account
with no public contribution history scores low by construction. Recorded because it is a real input
to how the issue gets triaged, and it is a consequence of an account decision rather than of
anything in the analysis.

### Time budget

**Armed.** Opened 2026-09-28, so the budget ends **2026-10-19** and my own check-in is
**2026-10-12** — deliberately ahead of the stale bot, which closes at 15 days idle plus a 3-day
grace. Issue B stays unfiled until #43062 gets a response.

## 2026-09-29 — the PR is prepared; a competing PR appeared first

Seven hours after #43062 was filed, [#43083](https://github.com/langgenius/dify/pull/43083) was
opened against it. Its service diff is close to `fix/0001-*.patch` — same variable name, same
empty-string guard. Recorded, not contested: two PRs on one issue is normal, and the body of this
one states the technical differences and nothing else.

The branch `kr-dataset-drop-warning` was rebased onto `origin/main` @ `6decc78fd5`; the block the
patch replaces is byte-identical to 1.17.1, so it applies without conflict. On a re-read of the
patch, two things needed fixing before pushing:

- `ruff format` would have rewritten the hand-wrapped dict literals in the multi-node test.
  autofix.ci would have pushed a formatting commit onto the PR, which is a poor first impression.
  The helper now takes a `nodes` argument and the file is formatted (ruff 0.16.9, `api/.ruff.toml`).
- No test pinned the case that must *not* warn: an id encrypted under the importing workspace's own
  tenant. Added as the second test. A later re-read added the other must-not-warn case, a plain
  dataset id as exported with encryption off, which the PR summary asserts and nothing had pinned.
  Then the multi-node test gained an assertion that the two messages differ (the property the
  title-in-message decision exists for), and an eighth test pinned the default label for an
  untitled node. Eight tests, +179 lines.

Verification on the amended commit, all on real builds: the eight tests pass against 1.17.1
(`docker cp` into `difybed1171-api-1`, bed restored to pristine afterwards; with the loop reverted
to the comprehension, exactly the five reporting tests fail and the three must-not-warn tests
still pass); `ruff check` and
`ruff format --check` clean; `pyrefly check` 1.3.1 on both files, run inside a throwaway
`langgenius/dify-api:1.17.1` container against the `main`-based tree with both the core config and
`tests/unit_tests/pyrefly.toml`, reports nothing beyond the `yaml` untyped-import warning that
pristine `main` also has. import-linter was not run (needs `uv sync`).

The PR title and body live in `docs/pr-a-app-dsl.md`; `fix/0001-*.patch` is regenerated from the
amended commit. Not pushed yet.

## 2026-09-30 — PR opened

[#43280](https://github.com/langgenius/dify/pull/43280), `Fixes #43062`, one commit `2693afaa87`
on `origin/main @ 6decc78fd5`, body as in `docs/pr-a-app-dsl.md`. The reputation bot labelled it
`review: low` within a minute, as it did the issue. Only the labeler workflows ran; the rest wait
for a maintainer to approve workflow runs for a first-time contributor, which is the same state
#43083 has been in since 09-28.

Later the same day: the eight tests, and the whole of `test_app_dsl_service.py`, were run on the
`main`-based tree itself (main's test file, main's `conftest.py`, main's service) rather than the
1.17.1 port — the tree mounted read-only into a throwaway `langgenius/dify-api:1.17.1` container
and run with that image's interpreter. 8 passed with `-k knowledge`; the full file passes. So the
"passes on a patched 1.17.1 build" line in the PR body is now the weaker of two facts.

## 2026-10-28 — competing PR closed in favour of #43280; rebased onto main

On 2026-10-23 a maintainer (`crazywoola`, langgenius) closed
[#43083](https://github.com/langgenius/dify/pull/43083) as a duplicate of #43280, "for the same
topic tracked in #43062", retaining #43280 because its warning carries the affected dataset index
and node. The closing note is explicit that this merges neither implementation and asks for review to
continue on #43280. Still no comment or review on #43280 itself, and only the label checks have run.

The same day's release, 1.18.0, merged #44165 (KnowledgeFS), which appends a `DslImportWarning`
with code `knowledge_fs_space_unresolved` directly under the knowledge-retrieval comprehension — the
same channel this patch reports into, for a sibling kind of unresolvable reference. That block lands
on the lines this patch replaces, so #43280 turned `CONFLICTING` on GitHub.

Rebased `kr-dataset-drop-warning` onto `origin/main @ ea5e4e9e21` (`2693afaa87` → `762f856e9a`).
One conflict, in `app_dsl_service.py`: the old comprehension's closing `)` / `]` against the new
KnowledgeFS block. Resolved by keeping this patch's loop and letting upstream's block follow it
unchanged; `git range-diff` shows the patch's own lines untouched, only trailing context differs.
The test file auto-merged. `missing_control_space_ids` returns early for a graph without KnowledgeFS
spaces, so the existing tests need no database.

Verification on the rebased tree, mounted read-only into a throwaway `langgenius/dify-api:1.18.0`
container and run with that image's interpreter (`--entrypoint`, `-o addopts=""` to drop the
coverage flags in `pytest.ini`): `-k knowledge` 8 passed; the whole of `test_app_dsl_service.py`
108 passed. ruff 0.16.9 (the version pinned in `uv.lock`): check clean, both files already formatted.
pyrefly 1.3.2 (pinned), installed with the image's system pip and pointed at the image's venv:
the patched tree and pristine `main` report the same two diagnostics, both the `yaml` untyped-import
warning. `fix/0001-*.patch` regenerated from the rebased commit.

Pushed to the fork with `--force-with-lease` on `2693afaa87` (`+ 2693afaa87...762f856e9a`, forced
update). GitHub re-evaluated #43280 within seconds: head `762f856e9a`, still one commit,
`MERGEABLE` (`BLOCKED` only on the review requirement, as before). Only the two label workflows
ran on the new head. No comment posted: the push is visible on the PR timeline, the maintainer has
already named this PR as the one to review, and a comment would add nothing they cannot see.

## 2026-12-04 — conflicting again; rebased, tests rebuilt for `main`'s CI guards, PR body corrected

On 2026-12-01 [#45918](https://github.com/langgenius/dify/pull/45918) (external agents) inserted
`graph = self._import_external_graph(...)` directly above the `for` line this patch rewrites, and
#43280 turned `CONFLICTING`. Nothing else had happened on the PR or on #43062 since the 11-20 label.

Rebased `kr-dataset-drop-warning` onto `origin/main @ 409314a4a1` (1402 commits past `ea5e4e9e21`).
One conflict, one line: upstream's call is kept and the patch's `enumerate` loop follows it.
`import_graph` (`services/external_agents/workflow_portability.py`) deep-copies the graph and
rewrites only external-agent nodes in place — it never reorders, adds or removes nodes — so the
index in the warning path is still the node's position. The service hunk's added and removed lines
are unchanged.

Before pushing, `main`'s Style workflow was re-read, and the patch's tests failed two of its guard
scripts: `scripts/check_no_new_test_doubles.py` (no new `Mock`/`MagicMock`/`SimpleNamespace`; on
`main` since 2026-10-14, #43572, so the head pushed on 10-28 already failed it) and
`scripts/check_no_new_cast.py` (since 2026-10-30, #44828). Nothing on GitHub showed it, because CI
has never executed on this PR — first-time-contributor workflows wait for a maintainer's approval.
The 10-28 checks covered ruff and pyrefly but not these guards; they are part of the checks now.

The test helper was rebuilt from `main`'s own fixtures: `_app()` and `_account()` (a real `App` and
`Account`), the `unbound_session` fixture (database access fails loudly), and a dataclass
`_RecordingWorkflowService` installed with `monkeypatch.setattr(..., lambda: ...)`, the way
`_DraftWorkflowService` already is in the same file. It is kept in its own block rather than folded
into `_DraftWorkflowService`, so the diff stays in one place. The tests now read the saved draft's
`graph_dict` (the JSON the draft would store) and the helper requires exactly one save; the
assertions are otherwise unchanged.

The commit message named `DatasetRetrieval.knowledge_retrieval`, which #44483 removed on 11-30. The
sentence now describes the behaviour without naming a class: an empty `dataset_ids` reaches
`list_available_datasets`, which returns `[]`, then `_empty_result()`
(`services/knowledge/retrieval/application.py:88-89`), and the node returns `SUCCEEDED`. Author and
author date unchanged. New head `29a9131d7a`: service +23/−9 (as before), tests +191.

Verification, on `git archive`s of the commit and of `main` in a throwaway `dify-api:1.18.0`
container, with a venv synced from `main`'s `uv.lock` (`--dev --group evaluation`, as CI does; git
had to be installed for the `flask-restx` git dependency):

- `-k knowledge` 8 passed; the whole of `test_app_dsl_service.py` 110 passed.
- `main`'s service with the new tests: 5 failed / 105 passed, each failure on the warning or status
  assertion after the import itself completed.
- All ten guard scripts exit 0 in a scratch repo with `main`'s files as the base commit (the
  `--base-rev HEAD^1` that CI uses); in the same harness the old helper fails `test_doubles`
  (11 hits) and `cast` (2).
- The backend steps of `make lint` and `make type-check`: `ruff format --check` and `ruff check`
  over `api/` (0.17.3) clean; response-contract lint 0 mismatches; `lint-imports` 149 kept,
  0 broken; `dotenv-linter` clean; pyrefly 1.5.0 under the core, `tests/unit_tests` and
  `tests/e2e_tests/containers` configs, 0 diagnostics, same as pristine `main`.
- The 12-line span the patch replaces is still byte-identical between 1.17.1 and `main`, so the
  end-to-end result from the 1.17.1 bed carries over.

Pushed with `--force-with-lease` on `762f856e9a` (`+ 762f856e9a...29a9131d7a`, forced update);
`main` had moved one commit (#47666, console audio, unrelated) and the merge stayed clean. GitHub:
head `29a9131d7a`, one commit, `MERGEABLE` (`BLOCKED` only on review). The two labelers ended in
`startup_failure`, as they did on every PR that day — a repo-wide problem, not this branch;
Semantic Pull Request waits for approval.

The PR body had four statements that were stale or false against `main`, and they were corrected —
the first edit of the body since it was opened: the claim that every `DslImportWarning` under
`services/` names its subject with `!r` (false since 1.18.0 added `knowledge_fs_space_unresolved`
with a fixed message, and #45918 added a second; now scoped to `services/agent/`, where all nine
sites use `!r`); the web file path (moved by #47176); the Verification section (tool versions, a
1.17.1 build, "left to CI"); and the checklist remark. A fifth line changed because the tests did.
Nothing else in the body moved, and its CRLF line endings were kept, so the edit history shows only
those lines. No comment posted.

## 2026-12-12 — rebased so CI could run; description corrected; first comment

Nothing had happened on #43280 or #43062 since the push recorded in the 12-04 entry. The PR's
Actions runs showed why nothing could: the head pushed then (`29a9131d7a`) had only four runs — Semantic Pull Request
waiting for approval and the three labelers in `startup_failure` — while the previous head
(`762f856e9a`) had had all seven `pull_request` workflows, Main CI included, waiting for approval.
The push had landed during the repo-wide Actions failure noted in the 12-04 entry, and Main CI was
never created for it, so approving the one pending run would have run only the title check. That
entry recorded the labelers as repo-wide noise and missed the missing runs; only a new push creates
them. 1.21.0 shipped on 12-11 without the PR.

Rebased onto `origin/main @ a281f3aef7` (2026-12-10) without touching the patch: the stable
patch-id is the same as `29a9131d7a`'s, and author and author date are unchanged. One paragraph of
the commit message was rewritten: #47926 had moved most `DslImportWarning` construction sites from
`services/agent/dsl_service.py` into `services/agent/package_soul.py`, and the agent-package
warnings the message placed "a few lines below" now sit further down the branch (line 980; the
loop starts at 907), with `knowledge_fs_space_unresolved` collected directly after the loop. New
head `51c77d4327`.

Verification, on the exact tree of that commit — a tarball of `main` from GitHub with the patch
applied and the five export-ignored files restored, tree hash `cc224f1760` matched against the
commit — in a throwaway `dify-api:1.18.0` container (Python 3.13.17) with a venv synced from
`main`'s lock (`--dev --group evaluation`):

- `-k knowledge` 8 passed; the whole of `test_app_dsl_service.py` 138 passed;
  `services/app/test_console_service.py`, which also drives the import with knowledge-retrieval
  nodes, 76 passed.
- `main`'s service with the new tests: 5 failed / 133 passed, the same five as before, each on the
  warning or status assertion.
- The Style job's steps, in its order: `lint-imports` 180 kept, 0 broken; response-contract lint
  0 mismatches; the billing-client check; all ten guard scripts exit 0 with `main` as `HEAD^1` (a
  `Mock()` planted in a throwaway commit made `check_no_new_test_doubles` fail, so the harness was
  live); `make type-check-core`, i.e. pyrefly 1.5.0 under the core, `tests/unit_tests` and
  `tests/e2e_tests/containers` configs, 0 diagnostics each; `dotenv-linter` clean. `ruff format
  --check` and `ruff check` (0.17.3) over `api/` clean.
- Not run: `tests/e2e_tests/containers/services/test_app_dsl_service.py`, which needs database
  containers. None of its tests imports a knowledge-retrieval node whose ids fail to decode.

Before pushing, the commit, the description edit and the comment were reviewed a second time,
independently of the checks above; that pass caught the stale commit-message paragraph and two
wording problems in the comment.

Pushed with `--force-with-lease` on `29a9131d7a` (`+ 29a9131d7a...51c77d4327`, forced update).
GitHub: head `51c77d4327`, one commit, +214/−9, `MERGEABLE`; all seven `pull_request` workflows
created, each waiting for approval; both labelers succeeded.

The description had three passages that `main` had made stale, corrected in a second edit: where
the branch already collects warnings ("a few lines below"); the web import hook (`use-import-dsl`,
replaced by `use-app-import` in #48109 on 12-09); and the RAG-pipeline importer, whose
`rag_pipeline_dsl_service.py` #47834 deleted on 12-07 (the drop now lives in
`api/domain/rag_pipeline/dsl.py`). Every other statement in the body was rechecked against the new
tree and still holds. CRLF kept; the live body was read back and matches byte for byte.

The first comment on the PR
([#issuecomment-7659563706](https://github.com/langgenius/dify/pull/43280#issuecomment-7659563706))
asks for the workflow runs to be approved, addressed to crazywoola, who kept this PR when closing
#43083, and points GareArc's #48169 (a knowledge-retrieval node silently returning `[]` after its
knowledge base is deleted) and its fix #48167 at the import-time case, which that fix cannot see
because the ids are gone before the node runs. Before posting: still no comments or reviews, Main
CI still waiting, and a trial merge with #48160 (which touches both files) clean.
