---
description: Extract everything worth keeping from this conversation (decisions, tasks, people, projects, ideas) and save it into the vault at the current directory, with propagation to boards, daily note, and log
---

vault-liteスキルを使用。CWDのvaultに対して実行する（CWDがvaultでなければ保存先を確認）。

1. vault rootの `_CLAUDE.md` を読む（固有ルールがスキル規約より優先）
2. 会話全体から保存価値のあるものを抽出する：
   **決定・タスク・人物・プロジェクト・アイデア・学び・リサーチ結果**
3. 種類ごとに振り分けて保存する（量が多ければ並列サブエージェント化）：
   - 人物 → `People/フルネーム.md`（既存があれば接点を追記）
   - プロジェクト → `Projects/名前.md`（新規は作成、既存は更新）
   - 決定 → 該当プロジェクトノートの `## Key Decisions` に追記
   - タスク → `Boards/` の適切なカラムへ
   - アイデア・学び → `Ideas/` または `Knowledge/`（類似ノートを検索してから）
4. 伝播：今日のデイリーノート（`Daily/YYYY-MM-DD.md`）に保存物へのリンクを記録
5. `log.md` の先頭にエントリを追記
6. 「何をどこに保存したか」の一覧を報告する

原則：**作る前に検索**（重複ノートはvaultの腐敗）。孤立ノートを作らない。
すべてのノートはAI-Firstルール（SKILL.md 原則2）に従う。
