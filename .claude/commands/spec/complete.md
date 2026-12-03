---
description: 仕様を完了としてマークし、アーカイブに移動する
allowed-tools: Bash, Read, Write, Edit, Glob
argument-hint: <feature-name> [--pre-merge] [--pr PR_NUMBER] [--allow-incomplete] [--reopen] [--skip-archive] [--dry-run]
---

# Spec Complete Command

仕様を完了としてマークし、`_archived/` へ移す。動き方は 3 つある。

| モード | いつ使うか | PR |
|---|---|---|
| `--pre-merge`（既定の締め） | 実装の締め。`/spec:impl` の Finalize と `impl-parallel` から呼ばれる。PR を出す前（またはレビュー指摘を反映し終えた最後）に実行し、**コードと同じ PR** に入れる | マージ前。PR 番号は分かれば記録 |
| 引数なし（単独・マージ後） | 締めを通らずにマージされた spec を後から閉じるとき（従来の動き） | マージ済み PR を検出して記録。別のコミット / PR になる |
| `--reopen` | 締めたあとで PR がやり直しになったとき、アーカイブを元に戻す | — |

どのモードでも、**すでにアーカイブ済みなら何もせず終了する**（二重に動かない）。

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

## Command Execution

Complete specification **$ARGUMENTS** and archive it.

### 1. Parse Arguments

```bash
FEATURE_NAME=""
PR_NUMBER=""
MODE="post-merge"     # post-merge | pre-merge | reopen
ALLOW_INCOMPLETE=0
SKIP_ARCHIVE=0
DRY_RUN=0

# 添字を使わない（bash は 0 始まり、zsh は 1 始まりで食い違うため）。
# --pr は「次の引数が番号」という旗で受ける。
ARGS=($ARGUMENTS)
EXPECT_PR=0
for arg in "${ARGS[@]}"; do
  if [ "$EXPECT_PR" -eq 1 ]; then PR_NUMBER="$arg"; EXPECT_PR=0; continue; fi
  case "$arg" in
    --pr)               EXPECT_PR=1 ;;
    --pre-merge)        MODE="pre-merge" ;;
    --reopen)           MODE="reopen" ;;
    --allow-incomplete) ALLOW_INCOMPLETE=1 ;;
    --skip-archive)     SKIP_ARCHIVE=1 ;;
    --dry-run)          DRY_RUN=1 ;;
    *) [ -z "$FEATURE_NAME" ] && FEATURE_NAME="$arg" ;;
  esac
done

if [ -z "$FEATURE_NAME" ]; then
  cat << EOF
使用方法: /spec:complete <feature-name> [オプション]

仕様を完了としてマークし、アーカイブに移動します。

オプション:
  --pre-merge            マージ前に締める（実装の PR に同梱する。/spec:impl の締めが使う）
  --pr PR_NUMBER         PR番号を手動指定（自動検出をスキップ）
  --allow-incomplete     tasks.md に未完了のタスクが残っていても締める（--pre-merge 用）
  --reopen               締めたアーカイブを元の場所に戻す（PR のやり直し用）
  --skip-archive         spec.json更新のみ実行（アーカイブをスキップ）
  --dry-run              実行内容を表示するが、変更は行わない

例:
  /spec:complete 056-dashboard-html-auto-open --pre-merge
  /spec:complete 056-dashboard-html-auto-open              # マージ後に単独で閉じる
  /spec:complete 056-dashboard-html-auto-open --pr 57
  /spec:complete 056-dashboard-html-auto-open --reopen
EOF
  exit 0
fi

SPEC_DIR="${SPECS_DIR}${FEATURE_NAME}"
ARCHIVE_BASE="${SPECS_DIR}_archived"
ARCHIVED_DIR="${ARCHIVE_BASE}/${FEATURE_NAME}"
```

### 2. Validate Prerequisites（二重実行の防止を含む）

```bash
if ! git rev-parse --git-dir > /dev/null 2>&1; then
  echo "❌ エラー: Gitリポジトリではありません" >&2
  exit 1
fi

if [ "$MODE" = "reopen" ]; then
  # --reopen は「アーカイブ済み・元の場所に無い」状態でだけ動く
  if [ ! -d "$ARCHIVED_DIR" ]; then
    echo "ℹ️  アーカイブにありません: $ARCHIVED_DIR （戻すものはありません）" >&2
    exit 0
  fi
  if [ -d "$SPEC_DIR" ]; then
    echo "❌ エラー: $SPEC_DIR と $ARCHIVED_DIR の両方があります。手で確認してください。" >&2
    exit 1
  fi
else
  # 二重実行の防止: すでにアーカイブ済みなら何もしない（exit 0）
  if [ -d "$ARCHIVED_DIR" ] && [ ! -d "$SPEC_DIR" ]; then
    echo "ℹ️  $FEATURE_NAME はすでにアーカイブ済みです（${ARCHIVED_DIR}）。何もしません。"
    exit 0
  fi
  if [ -d "$ARCHIVED_DIR" ] && [ -d "$SPEC_DIR" ]; then
    echo "❌ エラー: $SPEC_DIR と $ARCHIVED_DIR の両方があります。手で確認してください。" >&2
    exit 1
  fi
  if [ ! -d "$SPEC_DIR" ]; then
    echo "❌ エラー: 仕様が見つかりません: $SPEC_DIR" >&2
    echo "利用可能な仕様を確認するには: ls $SPECS_DIR" >&2
    exit 1
  fi
  if [ ! -f "${SPEC_DIR}/spec.json" ]; then
    echo "❌ エラー: spec.jsonが見つかりません: ${SPEC_DIR}/spec.json" >&2
    exit 1
  fi
fi

if ! command -v jq > /dev/null 2>&1; then
  echo "❌ エラー: jq がインストールされていません（spec.json の更新に必要）。brew install jq" >&2
  exit 1
fi

# gh はマージ後モードでだけ必須。マージ前モードでは PR 番号の検出に使えれば使う。
HAVE_GH=0
if command -v gh > /dev/null 2>&1 && gh auth status > /dev/null 2>&1; then
  HAVE_GH=1
fi
if [ "$MODE" = "post-merge" ] && [ -z "$PR_NUMBER" ] && [ "$HAVE_GH" -eq 0 ]; then
  echo "❌ エラー: GitHub CLI が使えません（未インストールか未認証）。--pr で PR 番号を指定するか、gh auth login してください。" >&2
  exit 1
fi
```

**マージ前モードの追加チェック（tasks.md の未完了）**:

```bash
if [ "$MODE" = "pre-merge" ] && [ -f "${SPEC_DIR}/tasks.md" ]; then
  OPEN_TASKS=$(grep -cE '^[[:space:]]*- \[ \]' "${SPEC_DIR}/tasks.md" || true)
  if [ "$OPEN_TASKS" -gt 0 ] && [ "$ALLOW_INCOMPLETE" -eq 0 ]; then
    echo "❌ tasks.md に未完了のタスクが ${OPEN_TASKS} 件あります。締めません。" >&2
    echo "   残りを PR の範囲外にすると決めた場合だけ --allow-incomplete を付けて再実行してください。" >&2
    exit 1
  fi
fi
```

### 3. Detect PR Information

```bash
PR_INFO_NUMBER=""; PR_INFO_URL=""; PR_INFO_MERGED_AT=""; PR_INFO_STATE=""
PR_INFO_BRANCH=$(git branch --show-current)

if [ "$MODE" = "pre-merge" ]; then
  # マージ前: 今のブランチに PR がすでにあれば記録する（レビュー指摘の反映後に締める場合）。
  # 無ければ空のまま。PR はこのあと締めのコミットを含めて作る。
  if [ -n "$PR_NUMBER" ] && [ "$HAVE_GH" -eq 1 ]; then
    PR_DETAILS=$(gh pr view "$PR_NUMBER" --json number,url,state,headRefName 2>/dev/null)
  elif [ "$HAVE_GH" -eq 1 ]; then
    PR_DETAILS=$(gh pr view --json number,url,state,headRefName 2>/dev/null)
  fi
  if [ -n "$PR_DETAILS" ]; then
    PR_INFO_NUMBER=$(echo "$PR_DETAILS" | jq -r '.number // empty')
    PR_INFO_URL=$(echo "$PR_DETAILS" | jq -r '.url // empty')
    PR_INFO_STATE=$(echo "$PR_DETAILS" | jq -r '.state // empty')
  elif [ -n "$PR_NUMBER" ]; then
    PR_INFO_NUMBER="$PR_NUMBER"
  fi
  if [ "$PR_INFO_STATE" = "MERGED" ]; then
    echo "⚠️  この PR はすでにマージ済みです。マージ後モード（--pre-merge なし）で実行してください。" >&2
    exit 1
  fi

elif [ "$MODE" = "post-merge" ]; then
  # マージ後（従来の動き）: マージ済み PR を記録する
  if [ -n "$PR_NUMBER" ]; then
    PR_DETAILS=$(gh pr view "$PR_NUMBER" --json number,url,mergedAt,headRefName,state 2>&1) || {
      echo "❌ エラー: PR #${PR_NUMBER} の詳細取得に失敗しました" >&2; echo "$PR_DETAILS" >&2; exit 1; }
  else
    ISSUE_NUMBER=$(jq -r '.issue_number // .source.issue_number // empty' "${SPEC_DIR}/spec.json")
    if [ -z "$ISSUE_NUMBER" ]; then
      echo "❌ エラー: spec.jsonにissue_numberが設定されていません。--pr PR_NUMBER で指定してください" >&2
      exit 1
    fi
    PR_DETAILS=$(gh pr list --search "closes #${ISSUE_NUMBER}" --state merged --json number,url,mergedAt,headRefName,state --limit 1 --jq '.[0] // empty' 2>&1)
    if [ -z "$PR_DETAILS" ]; then
      echo "❌ エラー: Issue #${ISSUE_NUMBER} に関連するマージ済みPRが見つかりません。--pr PR_NUMBER で指定してください" >&2
      exit 1
    fi
  fi
  PR_INFO_NUMBER=$(echo "$PR_DETAILS" | jq -r '.number // empty')
  PR_INFO_URL=$(echo "$PR_DETAILS" | jq -r '.url // empty')
  PR_INFO_MERGED_AT=$(echo "$PR_DETAILS" | jq -r '.mergedAt // empty')
  PR_INFO_BRANCH=$(echo "$PR_DETAILS" | jq -r '.headRefName // empty')
  PR_INFO_STATE=$(echo "$PR_DETAILS" | jq -r '.state // empty')
  [ "$PR_INFO_STATE" != "MERGED" ] && echo "⚠️  警告: PR #${PR_INFO_NUMBER} はマージされていません（状態: ${PR_INFO_STATE}）" >&2
fi
```

### 4. Update spec.json Metadata

`--reopen` のときは 4〜5 を飛ばし、6 へ進む。

```bash
CURRENT_TIME=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
SPEC_JSON="${SPEC_DIR}/spec.json"

if [ "$MODE" != "reopen" ]; then
  # 空文字は null にする（マージ前は PR 番号もマージ日時も無いことがある）
  JQ_FILTER='
    def nn: if . == "" then null else . end;
    (.phase) as $prev |
    .phase = "completed" |
    .completed_at = $now |
    .updated_at = $now |
    .approvals.tasks.approved = true |
    .implementation = {
      status: "completed",
      archived_before_merge: ($mode == "pre-merge"),
      previous_phase: $prev,
      pr_number: ($pr_number | nn | if . == null then null else tonumber end),
      pr_url: ($pr_url | nn),
      merged_at: ($merged_at | nn),
      branch: ($branch | nn)
    }'

  if [ "$DRY_RUN" -eq 1 ]; then
    echo "[DRY RUN] spec.json は次のようになります:" >&2
    jq --arg now "$CURRENT_TIME" --arg mode "$MODE" --arg pr_number "$PR_INFO_NUMBER" \
       --arg pr_url "$PR_INFO_URL" --arg merged_at "$PR_INFO_MERGED_AT" --arg branch "$PR_INFO_BRANCH" \
       "$JQ_FILTER" "$SPEC_JSON" >&2
  else
    TMP_JSON=$(mktemp)
    jq --arg now "$CURRENT_TIME" --arg mode "$MODE" --arg pr_number "$PR_INFO_NUMBER" \
       --arg pr_url "$PR_INFO_URL" --arg merged_at "$PR_INFO_MERGED_AT" --arg branch "$PR_INFO_BRANCH" \
       "$JQ_FILTER" "$SPEC_JSON" > "$TMP_JSON" && mv "$TMP_JSON" "$SPEC_JSON" || {
      echo "❌ エラー: spec.jsonの書き込みに失敗しました: $SPEC_JSON" >&2; rm -f "$TMP_JSON"; exit 1; }
  fi
fi
```

### 5. Archive Specification (if not skipped)

```bash
if [ "$MODE" != "reopen" ] && [ "$SKIP_ARCHIVE" -eq 0 ]; then
  if [ "$DRY_RUN" -eq 1 ]; then
    echo "[DRY RUN] 移動: $SPEC_DIR -> $ARCHIVED_DIR" >&2
    ls -1 "$SPEC_DIR" 2>/dev/null | sed 's/^/[DRY RUN]     /' >&2
  else
    mkdir -p "$ARCHIVE_BASE" || { echo "❌ エラー: $ARCHIVE_BASE を作れません" >&2; exit 1; }
    mv "$SPEC_DIR" "$ARCHIVED_DIR" || { echo "❌ エラー: ディレクトリの移動に失敗しました" >&2; exit 1; }
    for file in spec.json requirements.md design.md tasks.md session-state.md; do
      [ -f "${ARCHIVED_DIR}/${file}" ] || echo "⚠️  警告: ${file} がありません" >&2
    done
  fi
fi
```

### 6. Reopen（`--reopen` のときだけ）

締めをやり直す。アーカイブを元の場所に戻し、spec.json の完了の印を外す。

```bash
if [ "$MODE" = "reopen" ]; then
  if [ "$DRY_RUN" -eq 1 ]; then
    echo "[DRY RUN] 移動: $ARCHIVED_DIR -> ${SPEC_DIR}、spec.json の完了の印を外す" >&2
  else
    mv "$ARCHIVED_DIR" "$SPEC_DIR" || { echo "❌ エラー: ディレクトリの移動に失敗しました" >&2; exit 1; }
    CURRENT_TIME=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
    TMP_JSON=$(mktemp)
    jq --arg now "$CURRENT_TIME" '
      .phase = (.implementation.previous_phase // "tasks-generated") |
      .updated_at = $now |
      del(.completed_at) | del(.implementation)' "${SPEC_DIR}/spec.json" > "$TMP_JSON" \
      && mv "$TMP_JSON" "${SPEC_DIR}/spec.json"
  fi
fi
```

締めのコミットのあとに spec のファイルへ手を入れていなければ、`--reopen` の代わりに `git revert <締めのコミット>` でも同じ状態に戻る（下の「やり直し・PR が閉じたとき」参照）。

### 7. Append to session-state.md（エージェントが書く）

ファイル移動が終わったら、**エージェント自身が** session-state.md に経緯を 1 行足す（bash では書かない。中身は文章なので）。場所は、ファイル末尾の経緯の箇条書き（無ければ末尾）。FrontMatter に `phase` があれば合わせて更新する。

- 対象ファイル: マージ前・マージ後モードは `$ARCHIVED_DIR/session-state.md`、`--reopen` は `$SPEC_DIR/session-state.md`（`--skip-archive` のときは `$SPEC_DIR/session-state.md`）
- 書くこと（日付は `YYYY-MM-DD`、日本語の短い文）:
  - マージ前モード: `- {日付}: 実装を終え、仕様書を完了としてアーカイブへ移した（コードと同じ PR{ #番号 があれば}に同梱。まだマージ前）。まだのこと: {本番での確認など、残っていること。無ければ「なし」}`
  - マージ後モード: `- {日付}: PR #{番号} のマージ後に、完了としてアーカイブへ移した。まだのこと: {…}`
  - `--reopen`: `- {日付}: PR {#番号} がやり直しになったため、アーカイブから戻した。理由: {…}`
- **マージ前モードでは「マージした」「本番に出た」とは書かない**（まだ起きていないため）。マージの日時は GitHub の PR が正となる。
- FrontMatter の `phase` は、マージ前・マージ後モードで `"completed"`、`--reopen` で `"implementation"` にする。

### 8. Commit

**マージ前モードと `--reopen`** は、spec の変更だけを専用の 1 コミットにする（あとで `git revert` で戻せるように、コードの変更と混ぜない）。

```bash
if [ "$DRY_RUN" -eq 0 ] && [ "$MODE" != "post-merge" ]; then
  git add -A -- "$SPEC_DIR" "$ARCHIVED_DIR" 2>/dev/null || git add -A -- "$SPECS_DIR"
  if [ "$MODE" = "pre-merge" ]; then
    MSG="docs(spec): ${FEATURE_NAME} を完了としてアーカイブへ移す"
  else
    MSG="docs(spec): ${FEATURE_NAME} をアーカイブから戻す"
  fi
  git commit -m "$MSG" -- "$SPECS_DIR"
fi
```

`git commit -- "$SPECS_DIR"` で、spec 以外にステージされた変更を巻き込まないようにする。

**マージ後モード**はコミットしない（従来どおり）。この場合は別のコミット / PR になるので、できるだけマージ前モードで締めること。

### 9. Display Completion Summary

```bash
echo ""
case "$MODE" in
  pre-merge)
    echo "✅ $FEATURE_NAME を完了としてアーカイブへ移しました（マージ前）"
    [ -n "$PR_INFO_NUMBER" ] && echo "  - PR: #${PR_INFO_NUMBER}（このコミットを push すると同じ PR に入ります）" \
                             || echo "  - PR: まだありません。このコミットを含めて PR を作ってください"
    echo "  - これ以降に spec を直すときは $ARCHIVED_DIR/ 側を編集する"
    echo "  - PR がマージされずに閉じた・やり直しになったら: /spec:complete $FEATURE_NAME --reopen"
    ;;
  post-merge)
    echo "✅ $FEATURE_NAME を完了としてマークしました（PR #$PR_INFO_NUMBER マージ済み）"
    [ "$SKIP_ARCHIVE" -eq 0 ] && echo "  - アーカイブ: $ARCHIVED_DIR/"
    echo "  - 変更を確認してコミットしてください:"
    echo "      git add -A $SPECS_DIR && git commit -m \"docs(spec): ${FEATURE_NAME} を完了としてアーカイブへ移す (#$PR_INFO_NUMBER)\""
    ;;
  reopen)
    echo "↩️  $FEATURE_NAME をアーカイブから $SPEC_DIR に戻しました"
    echo "  - 実装を続けて、終わったら再び /spec:complete $FEATURE_NAME --pre-merge で締める"
    ;;
esac
```

## やり直し・PR が閉じたとき

締めはコードと同じ PR に入るので、**PR がマージされなければ main には何も入らない**。

| 状況 | すること |
|---|---|
| PR をマージせずに閉じ、ブランチも捨てる | 何もしない。main の `$SPECS_DIR<feature>/` は締める前のまま |
| 同じブランチでやり直す（レビューで差し戻し・大きな作り直し） | 締めのコミットのあとに spec へ手を入れていなければ `git revert <締めのコミット>`。入れていれば `/spec:complete <feature> --reopen`。直し終えたら再び `--pre-merge` で締める |
| PR を閉じて新しいブランチ・新しい PR で出し直す | 新しいブランチが締めのコミットを含むなら上と同じく戻してから実装し、最後に締め直す。含まないなら何もしない |
| レビュー指摘の小さな修正だけ（締めはそのまま） | 戻さない。コードを直してコミットするだけ。tasks.md や session-state.md を直すときは `_archived/` 側を編集する |

## Usage Examples

```bash
# 実装の締め（PR を出す前）
/spec:complete 056-dashboard-html-auto-open --pre-merge

# 締めを通らずにマージ済みの spec を後から閉じる（従来の動き）
/spec:complete 056-dashboard-html-auto-open
/spec:complete 056-dashboard-html-auto-open --pr 57

# 締めたあとで PR がやり直しになった
/spec:complete 056-dashboard-html-auto-open --reopen

# プレビュー
/spec:complete 056-dashboard-html-auto-open --pre-merge --dry-run
```

## Error Handling

- **何もしない（exit 0）**: すでにアーカイブ済み（2 回目の実行）、`--reopen` でアーカイブに無い
- **Fail-fast**: spec が無い、元の場所とアーカイブの両方にある、マージ前モードで未完了タスクが残る、マージ前モードで PR がマージ済み、マージ後モードで PR が見つからない、jq が無い
- **Graceful**: アーカイブ後に想定ファイルが欠けている（警告のみ）、マージ前モードで gh が使えない（PR 番号を空のまま記録）

All errors are output to stderr with actionable guidance.
