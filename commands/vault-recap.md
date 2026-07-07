---
description: Recap where work in this vault left off — read log.md, recent daily notes, and active project notes, then summarize current state and suggested next actions. For returning to a vault after time away
---

vault-liteスキルを使用。CWDのvaultに対して実行する。多プロジェクト切り替え運用の
「このvault、前回どこまでやったっけ」に答えるコマンド。

1. vault rootの `_CLAUDE.md`（特にActive Context）を読む
2. `log.md` の直近エントリと、`Daily/` の直近3ノートを読む
3. `_CLAUDE.md` のProjects表にあるアクティブプロジェクトのノートを読む
   （`## Key Decisions` と最近の更新に注目）
4. `Boards/` があれば `🔨 In Progress` と `⏳ Waiting On` を確認、期限切れをフラグ
5. 以下の形式で報告する（**読むだけ。書き込みはしない**）：
   - **前回まで**: 最後の作業とその日付
   - **現在の状態**: アクティブプロジェクトと進行中タスク
   - **放置されているもの**: 期限切れ・Waiting Onの滞留・長期間更新なし
   - **次の一手**: 文脈から見た推奨アクション（2〜3個）
6. Active Contextが実態とズレていたら指摘し、更新を提案する（承認後に更新）

引数でプロジェクト名が指定されたら、そのプロジェクトに絞って深掘りする。
