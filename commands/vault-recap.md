---
description: Recap where work in this vault left off — read recent activity (git log or log.md), recent daily notes, and active project notes, then summarize current state and suggested next actions. For returning to a vault after time away
---

vault-liteスキルを使用。CWDのvaultに対して実行する。多プロジェクト切り替え運用の
「このvault、前回どこまでやったっけ」に答えるコマンド。

1. vault rootの `_CLAUDE.md`（特にActive Context）を読む
2. 直近の活動を読む：**git併用vaultなら `git log` の直近＋未コミット差分**、
   git無しなら `log.md` の直近エントリ。あわせて `Daily/` の直近3ノート
3. `_CLAUDE.md` のProjects表にあるアクティブプロジェクトのノートを読む。
   **全読みしない**：`## For future Claude`＋`## Key Decisions`＋末尾（現在地）だけ
4. `Boards/` があれば `🔨 In Progress` と `⏳ Waiting On` を確認、期限切れをフラグ
5. 以下の形式で報告する（**読むだけ。書き込みはしない**）：
   - **前回まで**: 最後の作業とその日付
   - **現在の状態**: アクティブプロジェクトと進行中タスク
   - **放置されているもの**: 期限切れ・Waiting Onの滞留・長期間更新なし
   - **次の一手**: 文脈から見た推奨アクション（2〜3個）
6. 衛生チェック2点を報告に含める：①Active Contextが実態とズレていたら指摘し
   更新を提案（承認後に更新）②`_CLAUDE.md` が目安2〜3KBを大きく超えていたら
   痩身（正本へ逃がしてポインタ化）を提案する

引数でプロジェクト名が指定されたら、そのプロジェクトに絞って深掘りする。
