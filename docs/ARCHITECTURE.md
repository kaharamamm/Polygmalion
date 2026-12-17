# Architecture proposal

## One project, multiple ways to operate it

The desktop client and optional MCP adapter call one local core. The core owns projects, job state, permissions, file access and revisions. A job can outlive the conversation or editor window. Start the worker only when needed. Keep its status and a stop action visible.

Suggested starting stack, subject to a prototype:

| Component | Candidate | Responsibility |
| --- | --- | --- |
| Desktop | Electron, React and TypeScript | Familiar studio stack, accessible editing, comparisons and manual correction. Revisit Tauri if measured distribution costs justify it. |
| Viewport | Three.js | Orbit, zoom, lighting, transparency, wireframe, skeleton, clip controls and synchronized comparisons. |
| Worker | Python and background Blender | Geometry, rigging, baking and conversion. Keep numerical operations reproducible without a chat model. |
| Storage | SQLite plus versioned asset files | Transactional job history, references, checksums, approvals and portable project manifests. |
| Tool access | One MCP server | Discover tools and expose the same operations to compatible clients. No separate server per AI. |

## Interchangeable capabilities

An adapter declares supported operations, version, formats, limits, privacy, local or remote execution, expected cost and available controls. The caller requests a capability such as image editing or pose estimation. Resolve using user configuration, permissions and health. Expose specialized options separately. Explain missing support. Never silently change provider, data destination or cost.

Possible image adapters include hosted generation, local inference and workflow tools. Evaluate supported interfaces, terms and cost before adoption. Keep image references usable even if a provider disappears. A deterministic fixture provider is enough for initial tests.

## Proposed operations

| Surface | Operations |
| --- | --- |
| Discovery and input | list_capabilities, inspect_asset, import_asset |
| Production | start_job, get_job, cancel_job, list_revisions |
| Inspection | get_preview, compare_revisions, validate_asset |
| Delivery | request_review, export_revision |

These names are examples. The host grants the permitted subset. A model may request review. Only an authenticated human action records creative approval. Read-only inspection, project writes, disclosure, payments, destructive operations and publishing have distinct permissions.

## Example lifecycle

1. Import into a scoped project. Return an asset ID, immutable revision ID, content hash and metadata. Keep files outside chat transcripts.
2. Submit a job with input revisions, preset, provider and an idempotency key. Persist queued, running, awaiting approval, completed, failed or cancelled status. Duplicate requests must not repeat paid work.
3. Lock only the resource being modified. Return small previews or scoped handles to larger media. Recover from a disconnected client. Explain whether cancellation can still prevent a charge.
4. Bind feedback to the exact revision and stage. A new revision needs its own review. If the input changed, warn before export. Preserve the previous approved output.
5. Export to a new derivative and log checks. Keep project-relative paths, versioned manifests and a human-readable history. Never log credentials.

## Security and portability

Restrict the renderer to validated operations, isolate workers, validate file types and sizes, and prevent references escaping the project. Keep provider secrets in local secure storage. Do not execute arbitrary embedded model scripts. Test revoked permissions, corrupt files, stale approval, conflicting writes, unavailable providers, restart and cancellation.
