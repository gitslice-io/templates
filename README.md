# Official First-Party Gitslice Workflow Templates (`gitslice/templates`)

Standalone reusable workflow templates (`version: 2`, `kind: template`) published
by Gitslice so any folder in any account can integrate with external platforms in
a few lines of YAML — with **sealed secrets**, **explicit capabilities**, and
**caller-bounded network allowlists** (zero `reveal:` or `egress: direct` required
for hosted templates).

Each template lives as a standalone `<name>.yaml` file directly in
`//gitslice/templates` (outside `.gitslice/`), with its Dynamic Worker modules
under `workers/` and container/host bash scripts under `scripts/`.

## Catalog

| Template | Reference | Secret slot | Network / Egress | Capabilities | Outputs |
| --- | --- | --- | --- | --- | --- |
| **Slack Notify** | `//gitslice/templates/slack-notify` | `SLACK_WEBHOOK_PATH` | `hooks.slack.com` | _(none)_ | `delivered` |
| **GitHub Actions Dispatch** | `//gitslice/templates/github-dispatch` | `GITHUB_TOKEN` | `api.github.com` | _(none)_ | `dispatched_url`, `mode` |
| **GitHub Actions CI Bridge** | `//gitslice/templates/github-actions-ci` | `GITHUB_TOKEN` | `api.github.com` | _(none)_ | `git_sha`, `repo`, `ref`, `outcome`, `total_checks`, `failed_checks` |
| **Validate Config** | `//gitslice/templates/validate-config` | _(none)_ | `gitslice.io`, `api.gitslice.io` | _(none)_ | `gs_version`, `severity`, `target` |
| **Linear Issue Sync** | `//gitslice/templates/linear-sync` | `LINEAR_API_KEY` | `api.linear.app` | _(none)_ | `issue_keys`, `issue_urls`, `synced_count` |
| **Vercel Deploy** | `//gitslice/templates/vercel-deploy` | `VERCEL_DEPLOY_HOOK_PATH` | `api.vercel.com` | _(none)_ | `job_id`, `job_state` |
| **Cloudflare Deploy** | `//gitslice/templates/cloudflare-deploy` | `CLOUDFLARE_API_TOKEN` | `api.cloudflare.com`, `registry.npmjs.org` | _(none)_ | `version_id`, `deployment_url` |
| **Cloudflare Ops** | `//gitslice/templates/cloudflare-ops` | `CLOUDFLARE_API_TOKEN` | `api.cloudflare.com` | _(none)_ | `worker_count`, `latest_version_id`, `deployment_id`, `deleted`, `purge_id` |
| **Forbid Dependencies** | `//gitslice/templates/forbid-deps` | _(none)_ | `offline` | _(none)_ | `violations_count`, `checked_files`, `skipped_files`, `truncated`, `status` |
| **SCIP Code Intelligence (Go)** | `//gitslice/templates/codeintel-scip` | _(none — scoped run token)_ | `proxy.golang.org`, `sum.golang.org`, `storage.googleapis.com` | `codeintel_publish` | `index_id`, `slice`, `commit_id`, `indexer_name`, `document_count`, `symbol_count`, `occurrence_count` |
| **SCIP Code Intelligence (TypeScript/JS)** | `//gitslice/templates/codeintel-scip-ts` | _(none — scoped run token)_ | `registry.npmjs.org` | `codeintel_publish` | `index_id`, `slice`, `commit_id`, `indexer_name`, `document_count`, `symbol_count`, `occurrence_count`, `mode` |
| **SCIP Code Intelligence (Java/Kotlin/Android)** | `//gitslice/templates/codeintel-scip-jvm` | _(none — scoped run token)_ | `egress: direct` (`runs_on: pool`) | `codeintel_publish` | `index_id`, `slice`, `commit_id`, `indexer_name`, `document_count`, `symbol_count`, `occurrence_count`, `mode` |
| **SCIP Code Intelligence (Rust/Cargo)** | `//gitslice/templates/codeintel-scip-rust` | _(none — scoped run token)_ | `egress: direct` (`runs_on: pool`) | `codeintel_publish` | `index_id`, `slice`, `commit_id`, `indexer_name`, `document_count`, `symbol_count`, `occurrence_count`, `mode` |
| **SCIP Code Intelligence (Swift / Xcode)** | `//gitslice/templates/codeintel-scip-swift` | _(none — scoped run token)_ | `egress: direct` (`self_hosted: [macos], host_exec: true`) | `codeintel_publish` | `index_id`, `slice`, `commit_id`, `indexer_name`, `document_count`, `symbol_count`, `occurrence_count`, `mode` |

> **Cross-account pinning:** Workflows in other accounts invoking public templates
> from `//gitslice/templates/*` pin an immutable tag or commit digest (e.g.
> `//gitslice/templates/slack-notify@v3.0.0` or `@sha256:<commit>`).

Inspect any template's full input schema, secrets, network hosts, capabilities,
and available tags from the CLI:

```bash
gs wf inspect //gitslice/templates/slack-notify@v3.0.0
```

---

## Quick Examples (`version: 2` `.gitslice/workflows/<name>.yaml`)

### 1. Slack Notify (`slack-notify`)

Store the path portion after `https://hooks.slack.com/services/` (for example
`T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX`) in a folder secret named
`SLACK_WEBHOOK_PATH` (or map your own secret name in `secrets:`):

```yaml
# //acme/app/.gitslice/workflows/notify-landings.yaml
version: 2
on: [push]
secrets: [SLACK_WEBHOOK_PATH]
network: [hooks.slack.com]
uses: //gitslice/templates/slack-notify@v3.0.0
with:
  status: success
  include_files: true
```

### 2. GitHub Actions Dispatch (`github-dispatch`)

Trigger a GitHub Actions workflow or `repository_dispatch` from Gitslice with a
fine-grained PAT (`actions: write` or `contents: write`) stored in `GITHUB_TOKEN`:

```yaml
# //acme/app/.gitslice/workflows/trigger-gh-release.yaml
version: 2
on: [tag.created]
secrets: [GITHUB_TOKEN]
network: [api.github.com]
uses: //gitslice/templates/github-dispatch@v3.0.0
with:
  owner: acme
  repo: app-mirror
  mode: workflow_dispatch
  workflow: release.yml
  ref: main
```

### 3. GitHub Actions CI Bridge (`github-actions-ci`)

Wait for GitHub Actions check runs on a mirrored draft changeset commit and
report a workflow-owned Gitslice check verdict that can block `gs submit`:

```yaml
# //acme/app/.gitslice/workflows/github-ci.yaml
version: 2
on:
  changeset.mirrored:
    mirror_required: true
checks:
  github-ci:
    required: true
    from: explicit
secrets:
  GITHUB_TOKEN: GITHUB_MIRROR_TOKEN
network: [api.github.com]
uses: //gitslice/templates/github-actions-ci@v3.0.0
with:
  check_name: github-ci
  # checks: "test,lint"
```

### 4. Validate `.gitslice/` Config (`validate-config`)

Validate `.gitslice/` config files in CI using a pinned `gs` CLI release:

```yaml
# //acme/app/.gitslice/workflows/validate-gitslice-config.yaml
version: 2
on:
  changeset: {}
paths: ["**/.gitslice/**/*.yaml"]
checks:
  validate-gitslice-config:
    required: true
    from: workflow
network: [gitslice.io, api.gitslice.io]
uses: //gitslice/templates/validate-config@v3.0.0
with:
  severity: error
  target: local
```

### 5. Linear Issue Sync (`linear-sync`)

Automatically find Linear issue keys like `ENG-123` in changeset titles and
descriptions, attach the Gitslice changeset link, post a status comment, and
optionally move the issue to `In Review` or `Done`:

```yaml
# //acme/app/.gitslice/workflows/linear-on-submit.yaml
version: 2
on: [changeset.submitted]
secrets: [LINEAR_API_KEY]
network: [api.linear.app]
uses: //gitslice/templates/linear-sync@v3.0.0
with:
  team_prefix: ENG
  target_state: Done
```

### 6. Vercel Deploy (`vercel-deploy`)

Store the path after `https://api.vercel.com/v1/integrations/deploy/` (for
example `prj_xxxxxxxxxxxx/YYYYYYYYYY`) in `VERCEL_DEPLOY_HOOK_PATH`:

```yaml
# //acme/app/.gitslice/workflows/deploy-frontend.yaml
version: 2
on: [push]
paths: [web/**]
secrets: [VERCEL_DEPLOY_HOOK_PATH]
network: [api.vercel.com]
uses: //gitslice/templates/vercel-deploy@v3.0.0
with:
  project_url: https://app.acme.com
```

### 7. Cloudflare Workers Deploy (`cloudflare-deploy`)

Build and deploy a Worker with `wrangler` inside Gitslice's curated `node`
container runtime:

```yaml
# //acme/app/.gitslice/workflows/deploy-worker.yaml
version: 2
on: [push, manual]
secrets: [CLOUDFLARE_API_TOKEN]
network: [api.cloudflare.com, registry.npmjs.org, api.acme.com]
uses: //gitslice/templates/cloudflare-deploy@v3.0.0
with:
  account_id: "0123456789abcdef0123456789abcdef"
  directory: worker
  build_command: npm run build
  environment: production
  healthcheck_url: https://api.acme.com/healthz
```

### 7b. Cloudflare Day-2 Operations (`cloudflare-ops`)

Run stateless Cloudflare REST API operations (`selftest`, `list-versions`,
`rollback-worker`, `delete-worker`, `purge-cache`) inside a fast zero-container
Dynamic Worker with a sealed `CLOUDFLARE_API_TOKEN`:

```yaml
# //acme/ops/.gitslice/workflows/delete-worker.yaml
version: 2
on:
  manual:
    roles: [admin]
    confirm: "Permanently delete the retired Worker?"
secrets: [CLOUDFLARE_API_TOKEN]
network: [api.cloudflare.com]
uses: //gitslice/templates/cloudflare-ops@v3.0.0
with:
  account_id: "0123456789abcdef0123456789abcdef"
  operation: delete-worker
  protected_workers: "acme-web,acme-api"
```

### 8. Forbid Dependencies (`forbid-deps`)

Enforce directory and package dependency boundaries on changed files across Go,
TypeScript/JavaScript, Python, Rust, and module manifests (`go.mod`,
`package.json`, `Cargo.toml`, `pyproject.toml`) inside a fast zero-container
Worker with inline line annotations via `gs.checks.report`. Canonical repo
directories in `forbid` automatically resolve Go module paths, npm package
names, and Cargo crate names from their nearest enclosing manifest (including
subdirectories such as `//acme/server/postgres`):

```yaml
# //acme/.gitslice/workflows/forbid-server-from-cli.yaml
version: 2
on:
  changeset: {}
paths: ["cli/**", "client/**"]
checks:
  forbid-deps:
    required: true
    from: explicit
uses: //gitslice/templates/forbid-deps@v3.0.0
with:
  from: "cli/**, client/**"
  forbid: |
    //acme/server
    //acme/vfs
  allow: "**/testdata/**"
  check_name: forbid-deps
  reason: "CLI and client packages must remain decoupled from server internals"
```

Pass `rules_json` to enforce multiple architectural boundaries in a single run.

### 9. SCIP Code Intelligence (`codeintel-scip`, `codeintel-scip-ts`, `codeintel-scip-jvm`, `codeintel-scip-rust` & `codeintel-scip-swift`)

Generate compiler-grade SCIP code intelligence indexes and stage/promote them
directly into Gitslice CodeIntelService with **zero user tokens or folder
secrets** — every workflow declaring `capabilities: [codeintel_publish]`
authenticates automatically over its epoch-fenced run bridge and promotes the
staged SCIP index atomically on successful run completion:

```yaml
# //acme/app/.gitslice/workflows/codeintel-go.yaml
version: 2
on: [push, manual]
paths: ["**/*.go", "**/go.mod", "**/go.sum"]
network: [proxy.golang.org, sum.golang.org, storage.googleapis.com]
capabilities: [codeintel_publish]
uses: //gitslice/templates/codeintel-scip@v3.0.0
```

For TypeScript/JavaScript projects, use `codeintel-scip-ts` (curated Node.js 22
container with incremental monorepo deltas and early-cutoff diff classification):

```yaml
# //acme/web/.gitslice/workflows/codeintel-ts.yaml
version: 2
on: [push, manual]
paths: ["**/*.ts", "**/*.tsx", "package.json", "tsconfig.json"]
network: [registry.npmjs.org]
capabilities: [codeintel_publish]
uses: //gitslice/templates/codeintel-scip-ts@v3.0.0
with:
  install_command: "pnpm install --frozen-lockfile"
```

For Java/Kotlin/Android Gradle projects, use `codeintel-scip-jvm` (`scip-java`
with incremental multi-module deltas and early-cutoff diff classification):

```yaml
# //acme/android/.gitslice/workflows/codeintel-jvm.yaml
version: 2
on: [push, manual]
paths: ["**/*.kt", "**/*.java", "**/build.gradle*", "settings.gradle*", "gradle/**"]
egress: direct
capabilities: [codeintel_publish]
runs_on: pool
uses: //gitslice/templates/codeintel-scip-jvm@v3.0.0
with:
  path_prefix: android
```

For Rust/Cargo workspaces, use `codeintel-scip-rust` (`rust-analyzer scip` with
automatic binary provisioning/caching, warm `.cargo-home` isolation, and
CodeIntel v3 early-cutoff fast-path skipping for non-Rust or body-only edits):

```yaml
# //acme/crates/.gitslice/workflows/codeintel-rust.yaml
version: 2
on: [push, manual]
paths: ["**/*.rs", "**/Cargo.toml", "Cargo.lock", "rust-toolchain*", ".cargo/**"]
egress: direct
capabilities: [codeintel_publish]
runs_on: pool
uses: //gitslice/templates/codeintel-scip-rust@v3.0.0
with:
  path_prefix: crates
```

For SwiftPM and Xcode (iOS / macOS) projects, use `codeintel-scip-swift`
(`scip-swift` over Apple's `IndexStoreDB` + `SwiftSyntax`, with automatic macOS
universal binary provisioning, persistent `--cache-dir` caching, and CodeIntel
v3 early-cutoff fast-path skipping). Because `scip-swift` relies on macOS
`xcrun` / `libIndexStore.dylib` and Apple SDKs, run it on a macOS self-hosted
runner (`gs runner start --allow-host-exec --label macos`):

```yaml
# //acme/ios/.gitslice/workflows/codeintel-swift.yaml
version: 2
on: [push, manual]
paths: ["**/*.swift", "**/Package.swift", "**/Package.resolved", "**/*.xcodeproj/project.pbxproj", "**/*.xcconfig"]
egress: direct
capabilities: [codeintel_publish]
runs_on:
  self_hosted: [macos]
  host_exec: true
uses: //gitslice/templates/codeintel-scip-swift@v3.0.0
with:
  build_tool: xcodebuild
  scheme: MyApp
  destination: "generic/platform=iOS Simulator"
```

All five templates auto-resolve the target slice from the workflow's folder
(pass `slice`, `workdir`, or `path_prefix` for monorepo subprojects) and emit
`index_id`, `slice`, `commit_id`, `indexer_name`, `document_count`,
`symbol_count`, and `occurrence_count` outputs (`codeintel-scip-ts`,
`codeintel-scip-jvm`, `codeintel-scip-rust`, and `codeintel-scip-swift` also
emit `mode`).

## Running Tests & Validation Locally

```bash
node --test test/*.test.mjs
gs validate --kind template .
```
