---
description: Set up or refresh this vault — regenerate _CLAUDE.md, index.md, and log.md from the actual current state of the vault in the current directory
---

vault-liteスキルを使用。CWDのvaultに対して実行する（CWDがvaultでなければ確認して中断）。

1. vault全体のファイル構成をスキャンする（`.obsidian/` は除外）
2. 主要フォルダごとに既存ノートを1つずつ読み、命名規則とフロントマターの実態を把握する
3. `_CLAUDE.md` を生成/更新する。テンプレは `references/claude-md-template.md`：
   - **Folder Mapには実在するフォルダだけを載せる**（存在しない「予定フォルダ」を書かない）
   - 既存の `_CLAUDE.md` がある場合：**固有セクション（Active Context・独自スキーマ・独自プロトコル）は必ず保全**し、変更差分を提示して承認を得てから上書きする
   - 共通規約（AI-First・かんばん・伝播）は本文に複製せず「vault-liteスキルの規約に従う」と1行で参照する
4. `index.md` を再生成する（常に現状の全ノートカタログ。フォルダ別、各ノート1行説明つき）
5. `log.md` — なければヘッダつきで新規作成、あれば**先頭にinitエントリを追記のみ**（上書き禁止）
6. 書いた内容を報告し、`_CLAUDE.md` を変えた場合はセッション再起動を案内する

古い情報の掃除もこのコマンドの責務：Active Contextの「(not yet set)」放置、
実態と乖離したProjects表、存在しないノートへの参照を見つけたら、修正案を提示する。
