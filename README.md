# vault-lite

Claude Code で Obsidian vault を「AI-first な第二の脳」として運用するための**軽量スキル**。

[obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain) を
2ヶ月・14 vault で実運用した結果（33コマンド中、繰り返し使ったのは2つだけ）をもとに、
**実際に使う機能だけ**を多プロジェクト切り替え型の運用に合わせて再設計したものです。

## 設計思想

1. **CWD = vault** — 今いるディレクトリが操作対象のvault。グローバルな
   「アクティブvault」ポインタを持たない。仕事・趣味でvaultを頻繁に
   切り替える運用では、`cd` がそのまま切り替え操作になる。
2. **コマンドは3つだけ** — `/vault-init`（整備）・`/vault-save`（保存）・
   `/vault-recap`（再開）。使用実績データに基づく選定。
3. **道具よりルール** — スクリプトや仮想環境を同梱しない。処理が必要なら
   Claude がその場で書く。スキルが持つのは規約と判断基準だけ。
4. **規約は一箇所で定義** — フォルダ名・フロントマター必須項目の定義は
   SKILL.md にのみ存在する。テンプレの複製で規約を配らない。
5. **正本は一箇所** — 出来事の詳細は正本ノート1箇所にだけ書き、他はリンク＋1行。
   git併用vaultでは活動ログもコミットメッセージに一本化する（v1を6週間・
   137エントリ実運用した実測に基づく改定。経緯は [ADR-0006](adr/0006-single-source-and-ledger-diet.md)）。

## インストール

```bash
git clone <this-repo> ~/claude/vault-lite
ln -s ~/claude/vault-lite ~/.claude/skills/vault-lite
# スラッシュコマンドとして使う場合:
for f in ~/claude/vault-lite/commands/*.md; do
  ln -s "$f" ~/.claude/commands/"$(basename "$f")"
done
```

## コマンド

| コマンド | 役割 |
|---|---|
| `/vault-init` | vaultをスキャンして `_CLAUDE.md`（運用マニュアル）・`index.md`（目録）を生成/更新（git無しvaultのみ `log.md` も）。**実在するフォルダだけ**をFolder Mapに載せる。起動時の自動 `/vault-recap`（SessionStart hook）を有効にするかもここで確認 |
| `/vault-save` | 会話から保存価値のあるもの（決定・タスク・人物・プロジェクト・アイデア）を抽出し、適切なノートへ振り分け保存。伝播は**正本1箇所＋ポインタ**、締めはcommit提案。決定直後や作業完結時にはClaude側から1行で提案される（自動実行はしない） |
| `/vault-recap` | 直近の活動（git log または `log.md`）とデイリーノートから「このvaultでどこまでやったか」を要約。プロジェクト切り替え直後の文脈復帰用 |

## obsidian-second-brain との違い

| | obsidian-second-brain | vault-lite |
|---|---|---|
| コマンド数 | 33 | 3 |
| vault の特定 | グローバル env (`OBSIDIAN_VAULT_PATH`) | カレントディレクトリ |
| 想定運用 | 1つの巨大vaultを育てる | プロジェクトごとにvaultを切り替える |
| 同梱物 | Python venv・スクリプト群・外部API連携 | Markdownのみ（数十KB） |
| フォルダ規約 | 2系統が混在 | 1系統（`Daily/` 等の大文字系） |

## クレジット

AI-First vault の思想と `_CLAUDE.md` 規約は
[obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)
（MIT License, Eugeniu Ghelbur氏）に由来します。巨大な単一vaultを
フル機能で運用したい場合は上流版を推奨します。

設計判断の経緯は [adr/](adr/) を参照。

## License

MIT
