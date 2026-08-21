---
description: Extract everything worth keeping from this conversation (decisions, tasks, people, projects, ideas) and save it into the vault at the current directory, with single-source propagation and an end-of-session commit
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
4. 伝播は**正本1箇所＋ポインタ**（SKILL.md 原則3）：詳細は正本にだけ書き、
   デイリーノート（`Daily/YYYY-MM-DD.md`）と Active Context には
   `[[リンク]]`＋1行以内の要約のみ置く
5. 活動ログ：**gitで管理されているvaultならセッション末のcommitを提案**
   （メッセージ粒度=デイリーのFor future Claude要約と同等）。
   git無しのvaultのみ `log.md` にエントリ追記
6. 「何をどこに保存したか」の一覧を報告する

原則：**作る前に検索**（重複ノートはvaultの腐敗）。孤立ノートを作らない。
同じ文章を2箇所に書いたら設計ミスのサイン。
すべてのノートはAI-Firstルール（SKILL.md 原則2）に従う。
