# Changelog

All notable changes to the Spec-Driven Development System will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.0] - 2026-12-03

### Changed
- **仕様書の締めをコードと同じ PR に入れる**。これまでは実装の PR をマージしたあとに `/spec:complete` を実行していたため、仕様書のアーカイブ・spec.json の完了・session-state.md の追記だけの 2 本目の PR ができていた（`/spec:complete` がマージ済み PR を前提にしていたため）。PR が 2 本に分かれると「PR が閉じたらセッションを自動アーカイブ」が使えず、マージも 2 回要る。
  - `/spec:impl`: 「Finalize（PR を出す前の締め）」を追加。tasks.md が全部 `[x]` でテストが通ったら `/spec:complete <feature> --pre-merge` を実行し、締めを専用の 1 コミットにする。PR はこのコミットの後に出す。すでに締め済みの spec に対して実行されたら、実装せずにレビュー修正ややり直しの方法を案内する
  - `impl-parallel` ワークフロー: 最後に `Finalize` phase を追加。全タスク green かつ Layer 1 が無いときだけ自動で締める。Layer 1 がある回（worktree のコミットが未統合）や green でないタスクがある回は締めず、`next` に実行すべきコマンドを返す。`args.finalize: false` で止められる
  - `/spec:resume`: アーカイブ済みの spec は `_archived/` から状態を読み、締め済みであることと戻し方を案内する

### Added
- **`/spec:complete --pre-merge`**: マージ前に締めるモード。gh と issue 番号を必須にせず、今のブランチに PR があれば番号を記録する。`merged_at` は空にし、`implementation.archived_before_merge: true` と `previous_phase` を記録する。tasks.md に未完了タスクが残っていれば止まる（`--allow-incomplete` で範囲外と決めたときだけ通す）。spec の変更だけを専用コミットにする（`git commit -- $SPECS_DIR` で他のステージ済み変更を巻き込まない）
- **`/spec:complete --reopen`**: PR がやり直しになったとき、アーカイブを元の場所に戻し、spec.json の完了の印を外して `previous_phase` に戻す（`approvals.tasks.approved` は true のまま残る）
- session-state.md への経緯の追記を `/spec:complete` の手順に入れた（マージ前は「マージした」と書かない）
- PR がマージされずに閉じた・やり直しになったときの戻し方を `commands/complete.md` と README に記載

### Fixed
- **`/spec:complete` の二重実行防止**: 「アーカイブ済みか」の判定が `SPEC_DIR` 文字列に `_archived` を含むかを見ていたため一度も効かず、2 回目は「仕様が見つかりません」で失敗していた。`_archived/<feature>/` があり元の場所に無ければ、何もせず exit 0 にした
- `--pr` の引数解析が `for` ループ内の `shift` と未定義の添字で壊れていたのを修正（添字を使わず、bash と zsh のどちらでも同じに動く形にした）
- PR 番号が空のときに jq の `tonumber` で落ちる問題を修正（空は null にする）。spec.json の書き込みを一時ファイル経由にした
- issue 番号と PR 情報の読み取りを grep から jq に替え、`.source.issue_number`（`/spec:init-issue` が作る形）も確実に読むようにした。PR の検索条件（`closes #N` のマージ済み PR）は変えていない

## [1.2.0] - 2026-08-25

### Removed
- **CLAUDE.md 連携を全面的に廃止**。`/spec:init` / `/spec:init-issue` / `/spec:complete` / `/spec:status` から、CLAUDE.md への「進行中の仕様一覧」の追記・削除、および 1.1.3 で入れた保護判定（`CLAUDE_MANAGED` の検出ロジック）とその報告メッセージをすべて削除した。
  - `/spec:init`: 「6. Update CLAUDE.md Reference」節を削除
  - `/spec:init-issue`: 「8. Update CLAUDE.md Reference」節を削除（以降の節番号を繰り上げ）
  - `/spec:complete`: 保護判定・エントリ削除処理・dry-run 表示・完了サマリーの変更ファイル一覧・推奨コミットメッセージ・Error Handling から CLAUDE.md の記述を削除
  - `/spec:status`: 説明文から CLAUDE.md への言及を削除（`$SPECS_DIR` 外へ書き出さないという方針自体は維持）
  - README.md / docs/migration-guide.md の該当記述も削除。README.md の `/spec:steering-custom` にあった「CLAUDE.md に登録する」という記述は、コマンド側に実体が無い古い記述だったため併せて削除
  - 代替機能は追加していない。進行中の仕様一覧は従来どおり `/spec:status`（引数なし）に一本化する
  - 背景: 1.1.3 の保護判定は「書き込みをスキップした」旨の報告が実行のたびに出るため、外部ツールが CLAUDE.md を管理しているリポジトリでは毎回ノイズになっていた。判定を賢くするのではなく連携自体を外す方針とした

### Fixed
- `.claude-plugin/marketplace.json` の version が 1.1.4 のまま plugin.json（1.1.5）と乖離していたのを解消し、両者を 1.2.0 に揃えた

## [1.1.4] - 2026-07-01

### Added
- **`/spec:impl`**: design.md/tasks.md がe2eを「必須」と判定したspecで、Layer 2統合タスクに限り自動でe2eを実行するようにした。
  - Task Execution にステップ4b「e2eランナーの解決」を追加（`playwright.config.*`等のmarkerが無ければ何もしない。ここでフレームワークを新規導入しない）
  - TDD Implementation にステップ5b「E2E Verify」を追加。**Layer0/Layer1のRED/GREENループでは絶対に実行しない**（コスト制御）。Layer2統合タスクでのみ、design.mdが名指ししたRequirement IDのシナリオを書いて実行する
  - e2e失敗時の扱いを既存ランナーと同じ扱いに統一（タスク未完了・ドキュメント更新なし）
  - 背景: PR #13 が2コミット構成のところ、mainへのマージが1コミット目の時点で行われ、このimpl.md分が取り残されていた。cherry-pickで回収。

## [1.1.3] - 2026-07-01

### Added
- **`/spec:status`**: 引数無しで実行すると、`$SPECS_DIR` 配下の全specの状態（phase・承認状況・タスク進捗・更新日時・Issue番号）を一覧表示するモードを追加。spec.json/session-state.mdの読み取りのみで、ファイル書き込みは一切行わない（陳腐化しない・他ツールと競合しない）。

### Fixed
- **`/spec:init` / `/spec:init-issue` / `/spec:complete`**: CLAUDE.md への「進行中の仕様一覧」の追記・削除が、外部ツールが自動生成・管理するCLAUDE.mdや、CLAUDE.mdの変更を検知してPRを failさせるCIチェックと衝突する問題を修正。CLAUDE.mdが保護/管理下にあるかを検出（バナー文言 or ワークフローでの参照）し、該当する場合は書き込みをスキップして代わりに `/spec:status`（引数無し）を案内する。管理下でないリポジトリでは従来通りCLAUDE.mdへ追記する。

## [1.1.2] - 2026-07-01

### Added
- **`/spec:design`**: Testing Strategy の `E2E/UI Tests` 行を、暗黙のエージェント判断ではなく明示的な二軸判定に変更。
  - 新設ステップ「G. E2E Test Harness Detection」で (a) UI向け要件の有無 (b) e2eハーネスの有無 を検出
  - (a)Yes/(b)Yes → 対象Requirement IDを明記して必須化。(a)Yes/(b)No → 黙って preview 扱いにせず `⚠️` フラグを明記（人間が design.md を編集して bootstrap を選べる）。(a)No → 対象外
- **`/spec:tasks`**: 上記フラグが「必須」側の場合、harness が無ければ Layer 0 に "e2eテストハーネスをbootstrapする" タスクを自動生成。harness が既にあれば Layer 2 統合タスクに具体的な e2e シナリオの作成・実行を義務化。
  - 背景: nah-ai-wine-inventory #307 で e2e トライアルを実施した結果、design フェーズで「harnessが無いから preview 検証」に黙って倒れる問題が判明。判定基準を明文化し、初回だけコストを払えば以降のspecは自動的にe2eへ倒れるようにした。

## [1.1.1] - 2026-06-23

### Fixed
- **`impl-parallel` workflow の起動時クラッシュ2点を修正** (#11)
  - `agentType` を名前空間付き解決名にする（既定 `spec:` プレフィックス、`args.agentPrefix` で上書き可）。プラグイン同梱の spec-* エージェントはハーネスに名前空間付き（例 `spec:spec-implementer`）で登録されるため、バレ名のままだと `agent type not found` で落ちていた
  - `args` を文字列 / JSON文字列 / オブジェクトのいずれでも受け付けるよう正規化。skill ランチャー経由の起動では `args` が feature 文字列で渡るため `args.feature` が undefined になり即落ちしていた

## [1.1.0] - 2026-06-02

### Added
- **Claude Code plugin packaging** — install via `/plugin marketplace add kazgoto/claude-sdd` then `/plugin install spec@claude-sdd`
  - `.claude-plugin/plugin.json` manifest (namespace `spec`, so commands remain `/spec:*`)
  - `.claude-plugin/marketplace.json` for marketplace-based distribution (`source: "./"`)
  - README install instructions (EN/JA)
  - The existing `curl | bash` installer is kept for backward compatibility

### Fixed
- Removed obsolete tool names (`MultiEdit`, `LS`, `Update`) from each command's `allowed-tools` frontmatter to match current Claude Code

## [1.0.0] - 2026-01-08

### Added
- **12 Slash Commands** for Claude Code
  - `/spec:init` - Initialize new specification from description
  - `/spec:init-issue` - Initialize specification from GitHub Issue
  - `/spec:requirements` - Generate EARS-format requirements document
  - `/spec:design` - Create comprehensive technical design
  - `/spec:tasks` - Generate implementation tasks with TDD approach
  - `/spec:impl` - Execute tasks using Test-Driven Development
  - `/spec:resume` - Resume from last session (token-efficient)
  - `/spec:status` - Check current progress and phase status
  - `/spec:steering` - Create/update steering documents
  - `/spec:steering-custom` - Create custom steering for specialized contexts
  - `/spec:validate-design` - Interactive technical design quality review
  - `/spec:validate-gap` - Analyze implementation gap between requirements and codebase

- **Configuration System**
  - `spec-config.json` for flexible directory path configuration
  - Support for custom paths (specs and steering directories)
  - Legacy path auto-detection (`.kiro/specs/` and `.kiro/steering/`)
  - Compatibility mode for existing projects

- **Installation Scripts**
  - `install.sh` - Bash-based installer for macOS/Linux/WSL2
  - `install.py` - Python-based installer as alternative
  - Support for both local and remote installation
  - Automatic legacy path detection and configuration generation

- **Dynamic Path Resolution**
  - All 12 skill files use `$SPECS_DIR` and `$STEERING_DIR` variables
  - Fallback to legacy paths if config file not found
  - Warning messages for legacy path usage

- **Documentation**
  - Comprehensive README.md with installation and usage instructions
  - README.ja.md (Japanese version)
  - Command reference with usage examples
  - Workflow diagrams (Mermaid format)
  - Migration guide for legacy projects (docs/migration-guide.md)
  - Testing guide (docs/testing.md)
  - Security best practices (docs/security.md)

- **Configuration Examples**
  - JSON Schema for validation (`config/spec-config.schema.json`)
  - Example configurations for new and legacy projects

### Features
- **Product-Agnostic Design**: Removed all product-specific names (e.g., "Kiro")
- **Project-Independent**: No hardcoded project names (e.g., "backlog-project-check")
- **Backward Compatible**: Existing `.kiro/` structure continues to work
- **GitHub Integration**: `/spec:init-issue` command for seamless GitHub Issue workflow
- **TDD-First**: Built-in Test-Driven Development methodology
- **Session Management**: Automatic session state tracking in `session-state.md`
- **Branch Management**: Automatic feature branch creation for GitHub repositories

### Technical Details
- **Platform Support**: macOS, Linux, Windows (WSL2)
- **Requirements**: Python 3.12+ (standard library only), `gh` CLI (optional, for `/spec:init-issue`)
- **Template Engine**: Jinja2 variable expansion (`$1`, `$ARGUMENTS`, `@filepath`)
- **License**: MIT License

### Verified Compatibility
- Successfully tested with existing projects using `.kiro/specs/` structure
- Zero impact on existing Python functionality (18/18 tests passed)
- Maintains full compatibility with Claude Code CLI

### Known Limitations
- CLI-only support (Claude Code CLI environment required)
- No VSCode extension support (by design)
- Manual testing only (no automated test suite for skill files)

### Migration Path
For projects currently using `.kiro/specs/` structure:
1. Run `install.sh` - automatically detects legacy paths
2. Generates `spec-config.json` with `legacyMode: true`
3. All existing specs continue to work without modification
4. See `docs/migration-guide.md` for detailed migration steps

---

## Future Releases (Planned)

### [1.1.0] - TBD
- [ ] CONTRIBUTING.md with contribution guidelines
- [ ] GitHub Actions CI/CD pipeline
- [ ] Automated tests for skill files
- [ ] Additional example projects

### [2.0.0] - TBD
- [ ] `/spec:migrate` command for legacy-to-new path migration
- [ ] Plugin system for custom analyzers
- [ ] Multi-language support (currently Japanese-focused)

---

[1.0.0]: https://github.com/kazgoto/claude-sdd/releases/tag/v1.0.0
