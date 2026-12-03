---
description: Execute spec tasks using TDD methodology
allowed-tools: Bash, Read, Write, Edit, Grep, Glob, WebFetch, WebSearch
argument-hint: <feature-name> [task-numbers]
---

# Execute Spec Tasks with TDD

## Path Resolution

Before proceeding, resolve the specification and steering directory paths from configuration:

Use the Bash tool to execute the following path resolution logic:
```bash
CONFIG_FILE=".claude/spec-config.json"

if [ -f "$CONFIG_FILE" ]; then
  # Read paths from config file
  SPECS_DIR=$(grep -o '"specs": *"[^"]*"' "$CONFIG_FILE" | cut -d'"' -f4)
  STEERING_DIR=$(grep -o '"steering": *"[^"]*"' "$CONFIG_FILE" | cut -d'"' -f4)
else
  # Fallback: detect legacy paths or use defaults
  if [ -d ".kiro/specs" ]; then
    SPECS_DIR=".kiro/specs/"
    STEERING_DIR=".kiro/steering/"
    echo "⚠️  Using legacy paths (.kiro/). Consider creating .claude/spec-config.json" >&2
  else
    SPECS_DIR=".spec/"
    STEERING_DIR=".spec-steering/"
  fi
fi

echo "SPECS_DIR=$SPECS_DIR"
echo "STEERING_DIR=$STEERING_DIR"
```

Store the resolved paths as variables: `$SPECS_DIR` and `$STEERING_DIR` for use in subsequent steps.

---

Execute implementation tasks for **$1** using Kent Beck's Test-Driven Development methodology.

## Instructions

### Pre-Execution Validation
Validate required files exist for feature **$1**:
- Requirements: `$SPECS_DIR$1/requirements.md`
- Design: `$SPECS_DIR$1/design.md`
- Tasks: `$SPECS_DIR$1/tasks.md`
- Metadata: `$SPECS_DIR$1/spec.json`

**すでに締めてある場合**: `$SPECS_DIR$1/` が無く `${SPECS_DIR}_archived/$1/` がある場合は、この spec は Finalize（下記）で締め済み。新しいタスクを実装せずに止まり、次のどちらかを案内する。
- レビュー指摘の小さな修正だけなら: コードを直してコミットする。tasks.md / session-state.md を直すときは `${SPECS_DIR}_archived/$1/` 側を編集する。`/spec:impl` は使わない。
- 実装をやり直すなら: `/spec:complete $1 --reopen` で戻してから `/spec:impl $1` を実行する。

### Git Branch Management (GitHub環境の場合)

**IMPORTANT**: Before starting implementation, check if we should create a feature branch.

#### 1. Detect GitHub Environment

Check if this is a GitHub repository:
```bash
# Check if it's a git repository
git rev-parse --git-dir 2>/dev/null

# Check if remote is GitHub
git remote get-url origin 2>/dev/null | grep -q github.com
```

#### 2. Determine Branch Strategy

If GitHub environment detected:

**Check current branch**:
```bash
git branch --show-current
```

**Branch creation conditions**:
- ✅ Current branch is `main` or `master`
- ✅ Working directory is clean (no uncommitted changes)
- ✅ Feature branch `feature/$1` does NOT exist

**Skip branch creation if**:
- ❌ Already on a feature branch
- ❌ Working directory has uncommitted changes
- ❌ Feature branch already exists

#### 3. Create Feature Branch (with confirmation)

If all conditions met, ask user:
```
🔀 GitHub環境を検出しました

新しいfeatureブランチを作成しますか?
ブランチ名: feature/$1
ベースブランチ: {current_branch}

作業ディレクトリ: クリーン ✓

[Y/n]
- Y: ブランチを作成して実装開始
- n: 現在のブランチ ({current_branch}) で実装開始
```

If user confirms (Y):
```bash
# Create and checkout feature branch
git checkout -b feature/$1

# Update session-state.md with branch info
```

If user declines (n) or conditions not met:
```
⚠️  現在のブランチで実装を続けます: {current_branch}
```

#### 4. Update session-state.md with Branch Info

Add to FrontMatter:
```yaml
---
# ... existing fields ...
gitBranch: "feature/$1"  # or current branch if not created
gitBaseBranch: "main"     # branch we branched from
---
```

Add to Implementation Notes section:
```markdown
## 📝 Implementation Notes
- **Git Branch**: feature/$1 (created from main)
- **Base Branch**: main
```

#### 5. Error Handling

**Uncommitted changes detected**:
```
⚠️  未コミットの変更が検出されました

以下のいずれかを実行してください:
1. 変更をコミット: git add . && git commit -m "message"
2. 変更をstash: git stash
3. 現在のブランチで続行: [Enter]
```

**Feature branch already exists**:
```
ℹ️  feature/$1 ブランチが既に存在します

[c]heckout / [n]ew name / [s]tay
- c: 既存ブランチにチェックアウト
- n: 別の名前でブランチ作成 (feature/$1-2)
- s: 現在のブランチで続行
```

### Context Loading

**Core Steering:**
- Structure: @$STEERING_DIR/structure.md
- Tech Stack: @$STEERING_DIR/tech.md
- Product: @$STEERING_DIR/product.md

**Custom Steering:**
- Additional `*.md` files in `$STEERING_DIR` (excluding structure.md, tech.md, product.md)

**Spec Documents for $1:**
- Metadata: @$SPECS_DIR$1/spec.json
- Requirements: @$SPECS_DIR$1/requirements.md
- Design: @$SPECS_DIR$1/design.md
- Tasks: @$SPECS_DIR$1/tasks.md

### Task Execution
1. **Feature**: $1
2. **Task numbers**: $2 (optional, defaults to all pending tasks)
3. **Load all context** (steering + spec documents)
4. **Resolve the test runner** (do NOT assume `pytest`/`uv`). Detect once, reuse for every task:
   - If `$STEERING_DIR/tech.md` or any custom steering states a test command, use it verbatim.
   - Else detect from the project:
     - Node/TS — read `package.json`: prefer the `test` script (e.g. `npm test`, `pnpm test`, `yarn test`); if it wraps `vitest`/`jest`/`playwright`, that is the runner. Run a single file/suite with the runner's own filter (e.g. `npx vitest run path/to/file.test.ts`, `npx jest path`).
     - Python — `pyproject.toml`/`pytest.ini` ⇒ `uv run pytest` (or `pytest`).
     - Go — `go test ./...`; Rust — `cargo test`; etc.
   - Store the resolved **run-all** command and **single-file** command; use them in every RED/GREEN/Verify step and in the documentation-update step below. If detection is ambiguous, ask the user once, then proceed.
4b. **Resolve the e2e runner (OPTIONAL — only if design.md's Testing Strategy → "E2E/UI Tests"
    names specific Requirement ID(s) as REQUIRED)**:
   - Detect from project markers: `playwright.config.*` / `cypress.config.*` / a `package.json`
     script matching `/e2e/i`.
   - **If no marker exists**: skip entirely. Do NOT bootstrap a new test framework here — that is
     a design/tasks-phase decision (see the Layer 0 bootstrap task tasks.md may have generated).
     Fall back to no e2e execution for this run.
   - **If found**: resolve the e2e run command (e.g. `npx playwright test`). This is a SEPARATE
     runner from the one resolved in step 4 — do not conflate them. It is used ONLY in the E2E
     Verify sub-step below, never in the per-task RED/GREEN/Verify loop.
5. **Execute selected tasks** using TDD methodology

### TDD Implementation
For each selected task:

1. **Update session-state.md (Start)**:
   - Set `currentTaskIndex` to current task number
   - Update `lastUpdated` timestamp
   - Update "Current Focus" with task description
   - Update "Next Steps" with immediate actions

2. **RED**: Write failing tests first

3. **GREEN**: Write minimal code to pass tests

4. **REFACTOR**: Clean up and improve code structure

5. **Verify**:
   - All tests pass
   - No regressions in existing tests
   - Code quality and test coverage maintained

5b. **E2E Verify — Layer 2 integration task ONLY, and only if step 4b resolved an e2e runner**:
   - **Cost control (do not skip this check)**: this sub-step runs exactly ONCE per spec, on the
     task the Parallelization Plan classifies as Layer 2 (integration). It must NEVER run inside
     the RED/GREEN/Verify loop of a Layer 0 or Layer 1 task — e2e is too slow/expensive to pay on
     every cycle. If the current task is not the Layer 2 integration task, skip this sub-step.
   - Write or update the e2e scenario(s) covering the Requirement ID(s) named in design.md's
     Testing Strategy → E2E/UI Tests section, reusing this repo's existing fixture/seed convention
     (check steering for a `testing.md`/harness doc; otherwise follow the pattern of any existing
     files under the e2e test directory).
   - Run the resolved e2e command (from step 4b).
   - Failure handling is IDENTICAL to the primary runner: if the e2e run fails, do not mark this
     task complete and do not update tasks.md/session-state.md (see Error Handling below) — fix
     the scenario or the underlying code and re-run before proceeding.

6. **Update session-state.md (Complete)**:
   - Update `testsPass` / `testsTotal` from test results
   - Add modified files to `modifiedFiles` array
   - Move task to "Last Completed Actions"
   - Update "Next Steps" with next task

7. **Automatic Documentation Updates**:
   - **Update tasks.md**:
     - Change checkbox from `- [ ]` to `- [x]` for completed task
     - Add commit hash: `  - **完了**: コミット \`{short_hash}\``
   - **Update session-state.md**:
     - Update FrontMatter `currentTaskIndex` to next task number
     - Update FrontMatter `testsPass` and `testsTotal` from the resolved runner's output
     - Calculate progress: `{completed}/{total}タスク完了（{percentage}%）`
     - Update FrontMatter `lastUpdated` with current timestamp (ISO 8601)
     - Add task to "Last Completed Actions" section
     - Update "Current Focus" with next task description
   - **Commit documentation changes**:
     - Stage: `$SPECS_DIR$1/tasks.md` and `$SPECS_DIR$1/session-state.md`
     - Commit: `docs: update task tracking for $1 (task {task_number})`

**Note**: Follow Kent Beck's TDD methodology strictly, implementing only the specific task requirements.

### Session State Updates

**Before starting task**:
```yaml
---
currentTaskIndex: 3
lastUpdated: "2025-11-27T14:30:00Z"
phase: "implementation"
# ... other fields ...
---
```

**After completing task**:
```yaml
---
currentTaskIndex: 3
testsPass: 8
testsTotal: 10
modifiedFiles:
  - "src/auth/middleware.py"
  - "tests/auth/test_middleware.py"
lastUpdated: "2025-11-27T15:45:00Z"
# ... other fields ...
---
```

Update markdown sections:
- "Last Completed Actions": Add completed task
- "Next Steps": Update with next task from tasks.md
- "Key Files Modified This Session": Update with new files

### Automatic Documentation Update Workflow

When a task is completed (after successful test execution and code commit):

#### Step 1: Extract Test Results
```bash
# Run tests with the RESOLVED run-all command (see Task Execution step 4 — NOT hardcoded to pytest).
# Examples by runner:
#   vitest : npx vitest run        → "Tests  17 passed (17)"     → testsPass=17, testsTotal=17
#   jest   : npx jest              → "Tests: 15 passed, 2 failed, 17 total"
#   pytest : uv run pytest -v      → "17 passed in 2.34s"
#   go     : go test ./...         → count ok/FAIL packages
# Capture stdout/stderr to a file and parse pass/total for the detected runner's output format.
```

#### Step 2: Get Current Commit Hash
```bash
# Get short commit hash (7 characters)
git rev-parse --short HEAD
# Example output: 9559de7
```

#### Step 3: Update tasks.md
Find the current task line and:
1. Change `- [ ]` to `- [x]`
2. Add completion marker with commit hash

Example transformation:
```markdown
# Before
- [ ] 4.2 SystemExit例外のハンドリングを実装
  - cache_command呼び出しをtry-except SystemExitブロックで囲む
  - _Requirements: 1.4, 2.5, 4.4_

# After
- [x] 4.2 SystemExit例外のハンドリングを実装
  - cache_command呼び出しをtry-except SystemExitブロックで囲む
  - _Requirements: 1.4, 2.5, 4.4_
  - **完了**: コミット `9559de7`
```

#### Step 4: Update session-state.md FrontMatter

Calculate progress by counting checked tasks in tasks.md:
```python
# Pseudo-code
total_tasks = count("- [ ]" + "- [x]" in tasks.md)
completed_tasks = count("- [x]" in tasks.md)
percentage = (completed_tasks / total_tasks) * 100
```

Update YAML FrontMatter:
```yaml
---
lastUpdated: "2025-11-27T15:30:00Z"  # Current timestamp (ISO 8601)
phase: "implementation"
currentTaskIndex: 12  # Next task index
totalTasks: 28
testsPass: 17  # From pytest output
testsTotal: 17  # From pytest output
modifiedFiles:
  - "main.py"
  - "tests/test_analyze_command.py"
  - ".kiro/specs/043-analyze-command-cache-metrics-update-option/tasks.md"
  - ".kiro/specs/043-analyze-command-cache-metrics-update-option/session-state.md"
blockers: []
sourceIssue: 43
gitBranch: "feature/043-analyze-command-cache-metrics-update-option"
gitBaseBranch: "main"
---
```

#### Step 5: Update session-state.md Markdown Sections

Update "Progress Summary":
```markdown
## 📊 Progress Summary
- **Phase**: 実装中（TDD Red-Green-Refactorサイクル）
- **Progress**: 10/28タスク完了（35.7%）
- **Source**: GitHub Issue #43
- **Commits**: 11件（全てのRed-Greenサイクル完了）
```

Add to "Last Completed Actions":
```markdown
## ✅ Last Completed Actions
1. ✓ タスク1.1-1.2: --refreshオプションの追加（Red→Green）- コミット `16da85d2b`, `9c7a913c1`
2. ✓ タスク2.1-2.2: --refresh検出ロジックの実装（Red→Green）- コミット `15b0c93c7`, `80fb9b6ee`
3. ✓ タスク3.1-3.2: 進捗メッセージ表示の実装（Red→Green）- コミット `3dfa03901`, `702621552`
4. ✓ タスク4.1-4.3: エラーハンドリングとログ出力の実装（Red→Green）- コミット `e7d476f25`, `9559de74a`
```

Update "Current Focus":
```markdown
## 🎯 Current Focus
タスク5.1: 複数オプション併用テストの作成 - 次回セッション
```

#### Step 6: Commit Documentation Updates
```bash
# Stage documentation files
git add $SPECS_DIR$1/tasks.md $SPECS_DIR$1/session-state.md

# Commit with standardized message
git commit -m "docs: update task tracking for $1 (task {task_number})"
```

**Automation Triggers**:
- Execute after each successful task completion
- Execute after code commit (not before)
- Skip if tests fail or code doesn't compile

**Error Handling**:
- If the test run fails (any runner, including the e2e runner from step 5b): Don't update documentation
- If git commit fails: Log error and continue (documentation updates can be manual)
- If tasks.md parse fails: Log warning and skip checkbox update

### Finalize（PR を出す前の締め）

仕様書のアーカイブ・完了の印・session-state.md への経緯の追記を、**コードと同じ PR** に入れる。マージ後に仕様書を閉じるだけの 2 本目の PR を作らないための手順。

**いつ動かすか**（すべて満たすときだけ）:
- tasks.md のタスクがすべて `- [x]`（`$2` で一部のタスクだけを実行した回でも、全部が `[x]` になっていれば動かす。残っていれば動かさない）
- 最後の全件テスト（と、あれば 5b の e2e）が通っている
- 実装のコミットと、タスク記録のコミット（Step 6）が終わっている

**手順**:
1. `/spec:complete $1 --pre-merge` の手順を実行する（`commands/complete.md`）。中でやること:
   - spec.json を完了にする（`phase: "completed"`、`implementation.archived_before_merge: true`。マージ前なので `merged_at` は空）
   - `$SPECS_DIR$1/` を `${SPECS_DIR}_archived/$1/` へ移す
   - session-state.md に「実装を終え、完了としてアーカイブへ移した（同じ PR に同梱、まだマージ前）。まだのこと: …」を 1 行足す。**「マージした」とは書かない**
   - 以上を専用の 1 コミット `docs(spec): $1 を完了としてアーカイブへ移す` にする（コードの変更と混ぜない。やり直し時に `git revert` で戻せるように）
2. このコミットを含めて PR を作る（`/spec:impl` 自身は PR を作らない。PR を作る人・スキルは、この締めのコミットの後に作る）。
3. PR がすでにある（レビュー指摘を反映し終えてから締める）場合は、締めのコミットを push するだけで同じ PR に入る。PR 番号は spec.json に自動で記録される。

**締めたあと**:
- レビュー指摘の修正はそのまま同じブランチにコミットしてよい。spec のファイルを直すときは `${SPECS_DIR}_archived/$1/` 側を編集する。
- 実装のやり直しになったら、`/spec:complete $1 --reopen`（または締めのコミットを `git revert`）で戻してから続ける。PR がマージされずに閉じただけなら、main には何も入っていないので戻す作業は無い。
- マージ後に `/spec:complete $1` を実行しても、アーカイブ済みなので何もしない。

**動かさないとき**: タスクが残っている、テストが落ちている、ユーザーが「締めは後で」と言った。この場合は報告の最後に「全タスク完了後に `/spec:complete $1 --pre-merge` で締めてから PR を出す」と書く。

## Implementation Notes

- **Feature**: Use `$1` for feature name
- **Tasks**: Use `$2` for specific task numbers (optional)
- **Validation**: Check all required spec files exist
- **TDD Focus**: Always write tests before implementation
- **Task Tracking**: Update checkboxes in tasks.md as completed
