# Weaver Work Directory

This tracked directory is the runtime scaffold for `wechat-official-account-operator`. Runtime contents remain ignored by Git; this README and `.gitignore` are the only tracked files here.

## Role Binding

Configure absolute, role-owned paths before starting work:

```dotenv
AGENT_WORK_DIR=/absolute/path/to/agentwaker/wechat-official-account-operator/workdir
AGENT_MEMORY_FILE=/absolute/path/to/agentwaker/wechat-official-account-operator/agent-soul/MEMORY.md
```

Do not use `~`, relative paths, `/tmp` fallback, a different role's Memory, or a Workdir shared with another role.

## Canonical Contract

This file does not duplicate the run manifest schema. The authoritative sources
are included in this repository:

- [Runtime storage standard](../agent-runtime-storage-standard.md)
- [Run record JSON Schema](../schemas/run-record.schema.json)
- [Retention policy](../agent-runtime-policy.yaml)

The lifecycle tool creates and validates `workdir-v1` directories and `run.yaml`. Profile, Skill, MCP, environment-example, Memory, and selected-policy identities are captured with hashes or non-secret source labels; the policy gates and retention rules are snapshotted per run. Artifact lists contain structured path, hash, size, and timestamp records. A run begins as `active` and may close only as `complete`, `partial`, `blocked`, `failed`, or `cancelled`.

## Lifecycle Commands

Run these commands from this repository root:

```bash
ruby tools/agent-runtime.rb start --role . --goal "..." --tool "..."
ruby tools/agent-runtime.rb record --role . --run {run-directory} --evidence {path}
ruby tools/agent-runtime.rb close --role . --run {run-directory} --status complete --output {path} --evidence {path}
ruby tools/agent-runtime.rb validate --role . --run {run-directory}
ruby tools/agent-runtime.rb validate-all --role .
```

Use `propose-memory` and `promote-memory` for verified reusable learning. Use `gc` in its default dry-run mode before any `--apply`. Use `migrate-run` to audit a legacy manifest before applying a migration that preserves `.legacy.bak`. All commands also accept the documented path and policy overrides when an operator intentionally supplies them.

## Weaver-Specific Extensions

Keep Weaver's domain artifacts inside the canonical layout:

- `raw/`: feeds, API responses, GitHub and web snapshots, screenshots, and research captures.
- `intermediate/`: ranked signals, source normalization, reproductions, article drafts, render inputs, image manifests, and candidate revisions.
- `output/`: approved Markdown, HTML, cover and body images, and publication packages.
- `evidence/`: source ledgers, hashes, visual checks, JPage receipts, WeChat draft or publication read-backs, and analytics evidence.
- `logs/`: redacted operational logs only; never credentials, cookies, authorization headers, or hidden reasoning.

These are content conventions, not additional top-level Workdir fields or directories. Account writes still require the approvals defined by Weaver's authoritative role files.
