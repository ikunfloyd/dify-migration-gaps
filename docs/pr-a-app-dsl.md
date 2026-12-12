# PR — app-DSL carrier

Opened as [#43280](https://github.com/langgenius/dify/pull/43280) on 2026-09-30 from branch
`kr-dataset-drop-warning` on the fork, and rebased onto `main` on 2026-10-28 and 2026-12-04, each
time after an upstream change conflicted with it, and on 2026-12-12 so that its CI could run. The
title and body below are the ones on the PR. The title is unchanged since it was opened. The body
was edited on 2026-12-04, to correct statements that had gone stale against `main` (a moved web
file, a `!r` claim that 1.18.0 made false, the tool versions and what was run) and to mention the
rebuilt tests, and again on 2026-12-12, for three passages that upstream refactors had made stale
(where the branch already collects warnings, a renamed web hook, the RAG-pipeline importer's new
location).

---

## Title

```
fix(api): report knowledge-retrieval dataset ids dropped on cross-workspace DSL import
```

## Body

````markdown
Fixes #43062

## Summary

With dataset-id encryption on export at its default (`DSL_EXPORT_ENCRYPT_DATASET_ID=true`),
importing a workflow or advanced-chat DSL into a workspace other than the one it was exported from
silently drops every encrypted reference in a `knowledge-retrieval` node's `dataset_ids`. The ids
are encrypted under a key derived from the source workspace's tenant id and decrypted under the
target's, so across workspaces `decrypt_dataset_id` returns `None`, and the comprehension in
`_create_or_update_app` discards those elements with no `else`, nothing appended to the warnings
list, and no log line. The import reports `completed` and nothing in its `warnings` mentions the
loss; at runtime the node then returns `succeeded` with `result: []`, which is the same shape as a
search that legitimately matched nothing.

This change reports the discard through the mechanism the file already has: `DslImportWarning`,
which the same `match`-case branch already collects right after the knowledge-retrieval block
(`knowledge_fs_space_unresolved`) and for agent-package references further down. The encryption
is untouched; the import still succeeds, and the reference is neither
restored nor existence-checked. Only the silent omission is reported, so the operator knows which
node to rebind. This is the patch offered in #43062.

## Differences from #43083, each pinned by a test

#43083 takes the same approach (explicit loop, `DslImportWarning` on the discard branch). What
differs:

- The message carries the node title. The web client de-duplicates import warnings by message
  text (`web/features/dsl-import/warning-description.tsx`: a `Set` over `message.trim()`, then
  at most `MAX_VISIBLE_IMPORT_WARNINGS = 3` shown), so with a fixed message these warnings alone
  collapse to one line without ever reaching the limit or its `…` overflow marker: the count is
  not truncated, it is gone. With the title, each distinctly titled node survives
  de-duplication, subject to the same three-message display limit as every other warning. This
  also matches the `DslImportWarning` construction sites under `services/agent/`, each of which
  names the thing it is about (skill, tool, secret, contact, dataset) with `!r`. A node with no
  `title` is reported under the English default label, `Knowledge Retrieval`.
- The `path` reaches the element (`workflow.graph.nodes.{i}.data.dataset_ids.{j}`) rather than
  stopping at the list, matching the existing `agent_knowledge_unresolved` shape.

The undecodable value itself is not echoed: it is the value the caller just uploaded and cannot
help with reselection. The dataset name is unavailable here, since `decrypt_dataset_id`
performs no database access.

## Changes

- `api/services/app_dsl_service.py`: the walrus comprehension becomes an explicit loop. Decodable
  ids are kept as before; each non-empty id that will not decode appends a `DslImportWarning` with
  `code="workflow_knowledge_unresolved"`, the element path, and `details={"node_id", "node_title"}`.
  Empty strings are skipped, since an empty string was never a reference to lose. The persisted
  `dataset_ids` are identical to before for every input.
- `api/tests/unit_tests/services/test_app_dsl_service.py`: a recording stand-in for
  `WorkflowService`, one helper and eight tests, next to the existing viewport test for the same
  loop. They pin the warning's exact code, path, message and details; one warning per unresolved
  element; separate warnings with distinct messages for two nodes; the default label for an
  untitled node; promotion of the status to `COMPLETED_WITH_WARNINGS`; and three cases that must
  stay silent (own-workspace ciphertext, plain id, empty string). Five of the eight fail if the
  loop is reverted.

One externally visible consequence: a cross-workspace import that loses a reference and would
otherwise return `COMPLETED` now returns `COMPLETED_WITH_WARNINGS`. Every in-tree consumer already accepts that
status: the controllers special-case only `FAILED` and `PENDING`
(`controllers/console/app/app_import.py`, `controllers/openapi/app_dsl.py`,
`controllers/inner_api/app/dsl.py`), `services/app/console_service.py` and
`services/data_migration/import_service.py` accept it explicitly, and the web create-from-DSL
(`use-app-import`) and update-DSL surfaces branch on it. An import that loses nothing is unaffected.

Out of scope, deliberately: the RAG-pipeline importer has a structurally identical drop (now in
`api/domain/rag_pipeline/dsl.py`, since #47834), but its import result has no `warnings` field,
so reporting there needs a schema change first. Separate issue.

## Verification

- With dependencies synced from `main`'s `uv.lock` (`--dev --group evaluation`, as CI does), the
  whole of `test_app_dsl_service.py` passes on this branch, the eight new tests included; with
  the service change reverted, five of the eight fail. The existing tests in the file are
  untouched.
- The backend steps of `make lint` and `make type-check`, run one by one on this branch, are all
  clean: `ruff format --check` and `ruff check` over `api/` (0.17.3), the response-contract
  linter, `lint-imports`, `dotenv-linter`, the `scripts/check_no_*` guards against `main`, and
  `pyrefly check` (1.5.0) under the core, `tests/unit_tests` and `tests/e2e_tests/containers`
  configs.
- End to end, the reproduction from #43062 re-run against a patched 1.17.1 build (the replaced
  block is byte-identical between 1.17.1 and `main`): the cross-workspace import returns
  `completed-with-warnings` naming the node, while a same-workspace re-import of the
  byte-identical artifact and a plaintext-id import both stay at `completed` with no warnings.
  Scripts and evidence: https://github.com/ikunfloyd/dify-migration-gaps

## Checklist

- [ ] This change requires a documentation update, included: [Dify Document](https://github.com/langgenius/dify-docs)
- [x] I understand that this PR may be closed in case there was no previous discussion or issues. (This doesn't apply to typos!)
- [x] I've verified the change and added or updated tests where meaningful regression risk justifies coverage.
- [ ] I've updated the documentation accordingly.
- [ ] I ran `make lint && make type-check` (backend) and `vp staged` (frontend) to appease the lint gods (not as `make` targets: their backend steps were run one by one, all clean, see Verification; no frontend files changed)
````

---

## Notes for posting (not part of the PR; written when it was opened, 2026-09-30)

- The checklist above is the template's current one on `main`; the third item's wording changed
  recently ("where meaningful regression risk justifies coverage"). Verify against the box when
  you open it.
- `ruff check` and `ruff format --check` were run with ruff 0.16.9 against `api/.ruff.toml` and
  are clean on both files. `pyrefly check` 1.3.1 was run inside a throwaway
  `langgenius/dify-api:1.17.1` container (the only local interpreter with Dify's dependencies),
  pointed at the `main`-based tree, with both the core config and `tests/unit_tests/pyrefly.toml`:
  the only diagnostic, on pristine `main` and on the branch alike, is the `yaml` untyped-import
  warning, which CI's `types-PyYAML` silences. import-linter was not run (needs `uv sync`).
- After opening, comment once on #43062 linking the PR, so the issue shows both.
- 2026-12-04: the verification above was redone on the rebased branch and the body's Verification
  section rewritten to match; what was run, and how, is in `docs/repro-log.md`.
- 2026-12-12: rebased again, the verification redone, three stale passages corrected, and a first
  comment posted on the PR; all in `docs/repro-log.md`.
