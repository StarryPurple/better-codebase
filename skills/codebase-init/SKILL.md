---
name: codebase-init
description: "Audit an Inception, Greenfield, or Brownfield repository, require the user's declared project language set, inventory existing instruction and skill surfaces, run a conditional discovery grill, and wire ecosystem-native formatting, linting, boundary sensors, hooks, and thin architecture contracts (or produce a read-only brownfield refactor plan for codebase-refactor). Use when initializing codebase conventions on a new project plan or preparing an existing repository for standardization and refactoring."
---

# Initialize Codebase Governance (`codebase-init`)

Establish ecosystem-native formatting, linting, structural boundaries, hooks, and thin progressive-disclosure contracts without forcing foreign wrappers, hardcoded language packs, or LLM-paraphrased copies of `codebase-*` skills onto target repositories.

Read [references/grill-protocol.md](references/grill-protocol.md) for the interactive discovery sequence, [references/selection-rubric.md](references/selection-rubric.md) for language-agnostic tool and sensor criteria, and [references/ecosystem-lookup.md](references/ecosystem-lookup.md) for non-normative idiomatic tooling defaults.

## Mode detection

Classify the target root before proposing changes:

1. **Inception (empty directory or rough plan only)**:
   - Do not fail inspection on a missing `.git` directory or empty folder. Offer `git init` if absent.
   - Wire the universal stack-agnostic floor (`.editorconfig`, `.gitattributes`, `.gitignore`) plus native configs only for languages the user explicitly declares now.
   - Never generate speculative source trees, empty module skeletons, or bloated lint overrides before code exists.
2. **Greenfield (converged architecture plan, little or no code)**:
   - Wire the universal repo floor (`.editorconfig`, `.gitattributes`, `.gitignore`), native toolchain pinning, formatters, linters/typecheckers, hook runner, and coarse module-boundary rules matching the declared architecture.
   - Keep architectural contracts declarative (layer table + ownership map in `docs/architecture.md` or an equivalent existing doc, linked from `AGENTS.md`) without premature abstractions.
3. **Brownfield (existing source code, legacy configs, or structural debt)**:
   - Run **read-only first**. Make zero edits to source code or existing configs during `codebase-init`.
   - Audit languages, existing formatter/linter/hook configs, instruction and skill surfaces, build/test commands, generated/vendored directories, git submodules, and structural hotspots.
   - Output a reviewable **refactor plan** and target harness draft for `codebase-refactor`, then stop for approval.

## Workflow

### 1. Read-only inspection

Inspect the target repository without mutating files:

1. **Git and submodule state**: check `git rev-parse --is-inside-work-tree`, `git status --short`, `HEAD` SHA, and `.gitmodules` (including nested submodules). Treat every gitlink as **default-closed** until classified by the user.
2. **Language, hook, and toolchain inventory**: detect manifest files (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `CMakeLists.txt`, `Makefile`, `justfile`, `mise.toml`, `*.sh`, etc.), existing formatter/linter configs, existing hook runners (`lefthook.yml`, `.pre-commit-config.yaml`, `.husky/`), CI workflows, and test commands.
3. **Existing instruction and skill inventory**: walk **all** nested `**/AGENTS.md` and `**/CLAUDE.md` files, plus `.agents/skills/*/SKILL.md`, `.claude/skills/*`, `.cursor/rules/*`, `CONTRIBUTING.md`, and any existing architecture doc. Record each discovered convention's **source path, scope, and authority** (team contract vs. tool-specific hint vs. historical workflow).
4. **Exclusion inventory**: identify vendored trees (`vendor/`, `third_party/`, `node_modules/`), generated files (`*.pb.*`, `dist/`, `build/`, migrations, lockfiles), and binary fixtures.
5. **Scoped `better-docs` detection**: check for `docs-check.conf`, `.agents/notes/`, and root `AGENTS.md`.
   - If `better-docs` is present: preserve its `AGENTS.md` sections, budget rules, and `.agents/notes/` conventions; route brownfield refactor plans into `.agents/notes/proposed/architecture/` when `feature_notes=true`. When `docs-check.conf` already declares `submodule_*` entries, surface them as proposed defaults in the grill and verify that code ownership matches doc ownership before reusing them.
   - If `better-docs` is absent: emit one concise, non-blocking suggestion to consider `better-docs` for documentation governance, and continue cleanly in standalone mode.

### 2. Conditional discovery grill

Follow [references/grill-protocol.md](references/grill-protocol.md):

1. **Require the declared language set first**: confirm every language the project uses or plans to use (in brownfield, propose the detected set and ask for additions/removals). Treat Bash as the fallback only when a repo is shell-only or has no native task runner.
2. **Triage existing skill and instruction conventions**: ask whether the user relies on any external/global coding or framework skills for this repo, and classify every relevant discovered convention into one of five explicit outcomes:
   - **Absorb into sensor**: promote a mechanically checkable rule into a native linter, boundary check, or AST rule.
   - **Adopt in architecture/subtree docs**: preserve a structural or ownership rule in `docs/architecture.md` or a subtree `**/AGENTS.md` (linking the owning skill instead of duplicating its workflow).
   - **Resolve conflict explicitly**: decide whether an existing skill's legacy convention stays or is superseded (and updated during `codebase-refactor` Phase 6).
   - **Link workflow-only**: leave narrow bespoke workflows intact and link them from relevant architecture or subtree docs.
   - **Retain in place / ignore**: leave tool-specific, personal, or out-of-scope rules untouched without elevating them into team policy.
3. **Confirm governance depth, native tools, and hooks**: apply [references/selection-rubric.md](references/selection-rubric.md) and verify candidates from [references/ecosystem-lookup.md](references/ecosystem-lookup.md) against live versions. Preserve an existing healthy hook runner; sequence mutating formatters before read-only checks, parallelize only independent read-only checks where the runner supports it, and place `./scripts/check-docs.sh` (when present) in pre-commit vs. pre-push/CI based on its actual runtime and inputs.
4. **Confirm architecture, exclusions, and submodules**: lock coarse layer/module dependency rules, generated-file rebuild commands, vendored exclusions, and submodule classifications (`owned`, `shared`, `external`).
5. **Brownfield only — preview invariants and test oracle**: identify existing test/build commands and candidate external contracts for `codebase-refactor` to verify and classify.

### 3. Apply or output plan (write boundary by mode)

Never generate LLM-paraphrased copies of `codebase-*` skills inside target repositories, and do not vendor skills automatically. (If the user explicitly requests self-contained vendored steady-state skills for collaborators, copy the complete `codebase-review` and/or `codebase-gc` directories—`SKILL.md` plus `references/`—verbatim, pin the kit version, and document that repo-local `.agents/skills/` overrides global installs; never vendor `codebase-init` or `codebase-refactor`.)

- **Inception / Greenfield (write and verify)**:
  1. Write the universal repo floor: `.editorconfig`, `.gitattributes`, `.gitignore` (always ignoring `.agents/scratch/` and `.env*`).
  2. Write ecosystem-native toolchain pinning, formatter, linter/typechecker, boundary sensor, secret-scan, and hook configs in their native homes.
  3. Write or update a lean `docs/architecture.md` (or preserve an equivalent existing architecture doc) containing only conditional sections that carry real repo truth not already owned elsewhere (layer/boundary table, golden principles & domain invariants, generated-file rebuild rules & exclusions, direct links to any narrow bespoke skills). Put directory-scoped rules in subtree `**/AGENTS.md` files rather than root `AGENTS.md`.
  4. Update or create root `AGENTS.md` (with `CLAUDE.md -> AGENTS.md` symlink if missing), keeping it proportional to always-needed standing orders: repository layout, unified check/format/test commands, conditional read trigger pointing to `docs/architecture.md` (and any subtree `**/AGENTS.md`), and triggers to `codebase-review` and `codebase-gc`. Preserve any existing `better-docs` sections verbatim.
  5. Run every configured local check command and confirm exit code `0`. Report any optional/uninstalled tools explicitly instead of silently skipping them.

- **Brownfield (read-only output)**:
  1. Do not overwrite existing configs or reformat code yet.
  2. Write the refactor plan to:
     - `.agents/notes/proposed/architecture/YYYY-MM-DD-codebase-refactor.md` when `better-docs` (`feature_notes=true`) is present; or
     - `.agents/scratch/codebase-refactor.md` (after verifying `.agents/scratch/` is gitignored, or an explicit user-approved untracked path) when standalone.
  3. Required plan contents:
     - Pinned `Source HEAD: <sha>` and working-tree status.
     - Declared language set, approved ecosystem-native tool stack, hook ordering, and config placement map.
     - Discovered instruction/skill convention inventory (source, scope, authority, and 5-way triage outcome).
     - Exclusion list (vendored, generated, `submodule_shared`, `submodule_external`) and approved `submodule_owned` entries (path, repo ID, starting SHA).
     - Target architecture map (layers, allowed dependency directions, golden principles, subtree `**/AGENTS.md` scopes) and structural hotspot inventory.
     - Preliminary list of observable behaviors/APIs and skill-declared contracts for `codebase-refactor` to verify and classify.

### 4. Stop for approval

In brownfield mode, present the proposed harness configs and refactor plan and stop. Do not run formatting, codemods, or structural refactors until the user approves the plan and invokes `codebase-refactor`.
