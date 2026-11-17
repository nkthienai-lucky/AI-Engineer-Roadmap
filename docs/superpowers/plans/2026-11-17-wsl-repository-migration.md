# WSL Repository Migration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move the five active Git repositories from the Windows-mounted workspace into `/home/ad1/Code` with verified Linux-native Git metadata and a reversible Windows backup.

**Architecture:** Preserve repository contents and history by copying each repository into the Linux filesystem, excluding generated environments/caches where they are reproducible, then validate Git state and important untracked work. Recreate active `docs-qa` worktrees under `/home/ad1/Code/docs-qa/.worktrees` using Linux Git so worktree pointers never contain `D:/...` paths. Keep the original Windows workspace untouched as a rollback source until a later explicit cleanup decision.

**Tech Stack:** WSL2 Ubuntu, Bash, Git, `rsync`, Python/uv project checks, VS Code Remote - WSL.

**Spec:** User-approved migration approach: copy and verify first, do not delete Windows sources in the first pass.

## Global Constraints

- Destination root is `/home/ad1/Code`.
- Source root is `/mnt/d/Thien/Code`.
- The five Git repositories are `AI-Engineer-Roadmap`, `chatbot-cli`, `deeptutor`, `docs-qa`, and `mini-gpt`.
- Never delete or overwrite the Windows source during migration.
- Do not copy Windows-specific `.venv` directories, caches, `__pycache__`, build outputs, or secrets when they can be recreated; preserve source files, Git history, tracked configuration, and intentional untracked project artifacts.
- Do not expose or print secret values; preserve `.env.example` files but omit `.env` files and credential stores.
- Preserve dirty changes and untracked user work; classify every omitted path in a migration manifest.
- Recreate Git worktrees with Linux-native paths; never copy `.git` files from Windows worktree directories as authoritative metadata.
- Do not commit migration-only files into any project repository.
- Verification must include Git object/history reachability, branch/HEAD, status, ignored-secret checks, and project-specific smoke tests.

## Review Focus

- Dirty or untracked source work in `docs-qa` must survive migration, especially Task 8 UI files and the active `stage3-task8-ui` branch.
- Nested Claude-created worktrees must not be silently lost; each must be inventoried and either recreated or explicitly listed as deferred.
- Windows `.git` pointer files must not be copied into Linux worktrees as broken `D:/...` references.
- Ignored credentials and generated data must not be copied into the Linux workspace or printed in logs.
- A repository with a successful `git status` but missing large ignored project data must be reported, not treated as fully migrated.

---

### Task 1: Inventory and migration manifest

**Files:**
- Create: `/home/ad1/Code/.migration/manifest.tsv`
- Create: `/home/ad1/Code/.migration/source-status/`
- Do not modify repository files.

**Interfaces:**
- Produces one manifest row per source repository with source path, destination path, HEAD, branch/detached state, dirty/untracked status, worktrees, ignored sensitive/generated paths, and copy policy.
- Consumes Git metadata from each source repository and filesystem size/file lists.

- [ ] **Step 1: Record source repository state**

Run WSL read-only commands for each repository:

```bash
git -C /mnt/d/Thien/Code/<repo> status --short --branch
git -C /mnt/d/Thien/Code/<repo> rev-parse HEAD
git -C /mnt/d/Thien/Code/<repo> worktree list --porcelain
git -C /mnt/d/Thien/Code/<repo> ls-files -z
```

Write only paths/status metadata to `.migration/source-status`; never write file contents or secret values.

- [ ] **Step 2: Classify copy exclusions**

Identify reproducible generated paths (`.venv`, `__pycache__`, `.pytest_cache`, model caches, build outputs) separately from user-created ignored data (PDFs, OCR outputs, datasets, model files). Add each omitted path and restoration requirement to the manifest.

- [ ] **Step 3: Verify destination is safe**

Confirm `/home/ad1/Code` exists, contains no repository directories with the five target names, and has enough free space for the planned copies. Expected: destination is empty or contains only the previously observed empty directory.

- [ ] **Step 4: Commit**

No Git commit; the manifest is migration control-plane data outside all repositories.

---

### Task 2: Copy repository contents into Linux filesystem

**Files:**
- Create: `/home/ad1/Code/<repo>/` for each repository.
- Create: `/home/ad1/Code/.migration/copy-logs/`.

**Interfaces:**
- Consumes Task 1 manifest.
- Produces Linux-native repository working trees with source files and Git object databases available for validation.

- [ ] **Step 1: Create destination directories**

Create only the five destination directories and `.migration/copy-logs`; verify ownership is `ad1:ad1` and no target path pre-existed.

- [ ] **Step 2: Copy each repository with an explicit exclusion policy**

Use `rsync -aHAX --numeric-ids` from `/mnt/d/Thien/Code/<repo>/` to `/home/ad1/Code/<repo>/`, excluding secrets and reproducible environments recorded in the manifest. Preserve `.git` only for the main repository copy; do not treat nested worktree `.git` pointer files as independent repositories.

For large ignored data that is required by a project, copy it separately and record its source/destination and checksum or byte count in the manifest. Never copy credential files such as `.env`, deploy token stores, or machine-local settings containing secrets.

- [ ] **Step 3: Verify copy completeness**

Compare tracked-file lists and SHA-256 checksums for all tracked files between source and destination. For retained untracked files, compare file counts and checksums where practical; for omitted generated paths, verify the manifest has a restoration rule.

- [ ] **Step 4: Commit**

No project Git commit; migration logs stay outside repositories.

---

### Task 3: Normalize Git metadata and recreate docs-qa worktrees

**Files:**
- Modify only Git metadata under `/home/ad1/Code/.git` and `/home/ad1/Code/docs-qa/.git` as needed.
- Create: `/home/ad1/Code/docs-qa/.worktrees/stage3-task8-ui/`
- Create: `/home/ad1/Code/docs-qa-review/` only if its source work is required by the manifest.

**Interfaces:**
- Consumes copied main repositories and Task 1 worktree inventory.
- Produces Linux-native `git worktree list` entries with no `D:/` or `/mnt/d/` pointers.

- [ ] **Step 1: Validate main repository metadata**

For every destination repository, run `git rev-parse --show-toplevel --git-dir --git-common-dir`, `git status --short --branch`, and `git fsck --no-reflogs --full`. Expected: all paths resolve under `/home/ad1/Code`, status matches the source manifest, and no broken Git pointer is reported.

- [ ] **Step 2: Recreate active docs-qa Task 8 worktree**

Do not copy the Windows `.git` pointer as authoritative. From `/home/ad1/Code/docs-qa`, create or repair the branch `feat/stage3-task8-ui` with a Linux-native `git worktree add` at `.worktrees/stage3-task8-ui`. Apply the uncommitted `src/docsqa/ui.py` and `tests/test_ui.py` from the source worktree only after checking their checksums and status against the manifest.

- [ ] **Step 3: Handle secondary review worktree**

If the manifest identifies uncommitted or unique work in `docs-qa-review`, recreate it as a detached Linux worktree at `/home/ad1/Code/docs-qa-review`; otherwise record it as reproducible and omit it. Do not force-delete any source worktree.

- [ ] **Step 4: Verify worktree hygiene**

Run `git worktree list --porcelain` from the Linux main repo and inspect all `gitdir`/`commondir` files. Expected: every worktree is reachable, every path is Linux-native, and `git worktree prune --dry-run` reports nothing that would be removed.

- [ ] **Step 5: Commit**

No project Git commit unless a repository’s existing tracked ignore rule must be changed for the destination; avoid such changes and keep migration metadata outside the repositories.

---

### Task 4: Recreate project environments and run verification

**Files:**
- Create ignored/reproducible environments under `/home/ad1/Code/<repo>/.venv` as required.
- Create: `/home/ad1/Code/.migration/verification/`.

**Interfaces:**
- Consumes Linux-native repository trees and the migration manifest.
- Produces per-repository verification records with commands and pass/fail results, without secrets.

- [ ] **Step 1: Recreate environments only where needed**

For Python repos, use the project’s declared package manager (`uv`, `poetry`, or `pip`) inside `/home/ad1/Code/<repo>`. Do not reuse Windows virtualenvs. For Node repos, run the documented package install only if dependencies are missing.

- [ ] **Step 2: Run Git verification**

For each repo, verify branch/HEAD/status, tracked-file parity, and `git fsck`. For `docs-qa`, verify Task 8 files and all active branches/worktrees.

- [ ] **Step 3: Run project smoke tests**

Run the lightest documented test/import checks first. For docs-qa, run focused UI tests serially and then the existing full suite only if the environment is ready; do not run GPU-heavy ingest concurrently. Record warnings and failures exactly.

- [ ] **Step 4: Verify secret hygiene**

Confirm no `.env`, deploy credential store, token value, or gateway secret was copied. Scan only filenames and safe metadata; do not print secret contents.

- [ ] **Step 5: Commit**

No project Git commit; write verification records under `.migration` only.

---

### Task 5: Switch working conventions and preserve rollback

**Files:**
- Create: `/home/ad1/Code/README-WORKSPACE.md`
- Create: `/home/ad1/Code/.migration/rollback.md`
- Do not delete Windows sources.

**Interfaces:**
- Consumes completed verification and manifest.
- Produces a concise operating guide for opening projects from `/home/ad1/Code` and a rollback procedure.

- [ ] **Step 1: Write workspace guide**

Document the canonical paths, WSL commands, VS Code Remote - WSL workflow, repo-specific environment setup commands, and the rule that new worktrees must be created with Linux Git under `/home/ad1/Code`.

- [ ] **Step 2: Write rollback record**

Document source paths, destination paths, verification timestamp, and the condition for future Windows cleanup. State explicitly that Windows sources remain the authoritative rollback copy until the user approves deletion after a separate backup check.

- [ ] **Step 3: Final acceptance check**

Run one final inventory showing all five repositories under `/home/ad1/Code`, no broken worktrees, clean migration logs, and no secrets in destination. Expected: all required repositories are usable from Linux paths.

- [ ] **Step 4: Commit**

No project Git commit; workspace guide and migration records remain outside project histories.

---

## Self-review

- **Spec coverage:** inventory, copy, Git normalization, active worktree recreation, environment recreation, smoke verification, secret hygiene, operating guide, and rollback are covered by Tasks 1–5.
- **Step scan:** every step is one commandable migration action with a concrete expected result; destructive cleanup is intentionally absent.
- **Type consistency:** manifest feeds copy and Git normalization; Git normalization feeds environment and test verification; verification feeds the workspace guide and rollback record.
- **Review Focus coverage:** each likely failure mode is assigned to Task 1, 2, 3, or 4 with explicit checks.
- **Proportion:** the plan is limited to migration controls and does not prescribe application changes or unrelated repository cleanup.

**Migration decision:** use copy-and-verify, preserve the Windows source, and defer deletion to a separate explicit request after the Linux workspace is accepted.
