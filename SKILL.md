---
name: vault-lite
description: >
  Operate the Obsidian vault at the current working directory as an AI-first
  second brain. Use when the user asks to save conversation content to their
  vault, set up or refresh a vault's _CLAUDE.md / index / log (/vault-init),
  or recap where work in this vault left off (/vault-recap). Assumes one
  vault per project, switched by changing directory — never relies on a
  global vault pointer. Do not trigger for web research, coding tasks, or
  note questions unrelated to the user's Obsidian vaults.
---

# vault-lite

軽量なObsidian vault運用スキル。持ち物は「規約」と「3つのコマンド」だけ。

## 原則1: カレントディレクトリがvault

- 操作対象は常に **CWD直下に `_CLAUDE.md` があるディレクトリ**。
- CWDに `_CLAUDE.md` がなければ、勝手に探さず**ユーザーに確認する**。
- グローバルな環境変数やアクティブvault設定には**依存しない**（[ADR-0002](adr/0002-cwd-is-vault.md)）。
- vaultでの作業はまず `_CLAUDE.md` を読んでから。そのvault固有のルールが常にこのスキルより優先される。

## 原則2: AI-Firstルール（全ノート共通・7項目）

このvaultの読者は**未来のClaude**であり、人間ではない。
（この思想は [obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain) に由来）

1. **自己完結** — 検索で単体ヒットしても意味がわかるように書く。バックリンク頼みにしない
2. **冒頭に `## For future Claude`** — 2〜3文の要約。10秒で関連判断できるように
3. **フロントマター必須4項目** — `date` / `type` / `tags` / `ai-first: true`（下記スキーマ）
4. **外部の事実には日付** — 「Mem0が$24M調達 (as of 2026-04)」形式。鮮度を機械判定可能に
5. **ソースURLは本文中に逐語で残す** — 再検証できるように
6. **`[[wikilink]]` は必須** — 言及した人・プロジェクト・概念はすべてリンク
7. **確信度を書く** — `stated | high | medium | speculation`（該当する場合）

## 原則3: 規約はここにしか書かない

各vaultの `_CLAUDE.md` に以下を**複製してはならない**。「vault-liteスキルの規約に従う」と1行参照する（[ADR-0004](adr/0004-single-convention.md)）。

### フォルダ規約（大文字系・1系統のみ）

| フォルダ | 用途 |
|---|---|
| `Daily/` | デイリーノート `YYYY-MM-DD.md` |
| `Projects/` | プロジェクトノート（`## Key Decisions` セクションを持つ） |
| `People/` | 人物ノート（フルネーム、`Jane Smith.md`） |
| `Boards/` | かんばん |
| `Ideas/` | アイデア |
| `Knowledge/` | リファレンス・恒久ノート |
| `Dev Logs/` | 開発ログ `YYYY-MM-DD — 内容.md` |

- **フォルダは必要になったときに作る。** `_CLAUDE.md` のFolder Mapには**実在するフォルダだけ**を載せる。
- アーカイブは `_archived_` プレフィックス。

### フロントマター（唯一の定義）

```yaml
---
date: YYYY-MM-DD
type: daily | project | task | person | devlog | idea | decision | research | reference
tags: [<type>, ...]
ai-first: true
---
```

### かんばん

カラム: `📥 Backlog` · `📋 This Week` · `🔨 In Progress` · `⏳ Waiting On` · `✅ Done`
優先度: 🔴 / 🟡 / 🟢 ・ 項目: `- [ ] 🔴 **タイトル** · @{YYYY-MM-DD}` ・ 完了: `- [x] ~~…~~ ✅ 日付`

### 伝播（孤立ノートを作らない）

| 起きたこと | 追記する場所 |
|---|---|
| 決定 | プロジェクトノートの `## Key Decisions` + デイリー |
| タスク完了 | Board（✅へ移動） + デイリー |
| 開発作業 | `Dev Logs/` + プロジェクトノート + デイリー |
| 人物との接点 | その人の `People/` ノート + デイリー |

### 活動ログ

vault構造に触れる操作（init・save・大きな整理）は `log.md` の**先頭に追記**する。
形式: `## [YYYY-MM-DD] action | 説明`。上書き禁止。

## コマンド（3つだけ — [ADR-0003](adr/0003-three-commands-only.md)）

| コマンド | いつ使う |
|---|---|
| `/vault-init` | vault新設時・構成が変わったとき。`_CLAUDE.md` / `index.md` / `log.md` を生成・更新 |
| `/vault-save` | 会話に保存価値のあるもの（決定・タスク・人・プロジェクト・アイデア）が出たとき |
| `/vault-recap` | vaultに戻ってきたとき。「前回どこまでやったか」を復元 |

### `/vault-save` の能動的な提案

以下のときはClaudeから `/vault-save` を**1行で**提案する（自動実行はしない）：

1. 決定が固まった直後
2. 作業のまとまりが完結したとき（動いた・マージした・結論が出た）
3. 未保存の保存対象（決定・完了・人物接点・アイデア）が2〜3件溜まったとき
4. セッション終了の気配があるとき（「今日はここまで」等）

項目ごとではなく**溜まったらまとめて1回**。見送られたら新しい保存対象が出るまで
再提案しない。保存済みの内容は再カウントしない。

### 起動時の自動recap（オプトイン）

`/vault-init` がvaultごとに一度だけ「起動時に自動で `/vault-recap` を実行するか」を
確認する。有効にすると `.claude/settings.json` のSessionStart hookが起動時に指示を
注入し、それを読んだClaudeがrecapを実行する（手順は [vault-init](commands/vault-init.md)）。
グローバル設定は使わない——hookはvaultローカルなので [ADR-0002](adr/0002-cwd-is-vault.md) と整合する。

## このスキルが意図的にやらないこと

- 外部APIリサーチ（必要ならその場で依頼する）
- スクリプト・仮想環境の同梱（処理が必要ならClaudeがその場で書く）
- 推測での機能追加（同じ依頼を手作業で3回したらコマンド化を検討する）

フル機能が必要な場合は上流の [obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain) を推奨。
