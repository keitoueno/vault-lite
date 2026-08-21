---
description: Set up or refresh this vault — regenerate _CLAUDE.md and index.md (plus log.md for non-git vaults) from the actual current state of the vault in the current directory
---

vault-liteスキルを使用。CWDのvaultに対して実行する（CWDがvaultでなければ確認して中断）。

1. vault全体のファイル構成をスキャンする（`.obsidian/` は除外）。
   gitで管理されているvaultかどうかをここで判定する
2. 主要フォルダごとに既存ノートを1つずつ読み、命名規則とフロントマターの実態を把握する
3. `_CLAUDE.md` を生成/更新する。テンプレは `references/claude-md-template.md`：
   - **Folder Mapには実在するフォルダだけを載せる**（存在しない「予定フォルダ」を書かない）
   - 既存の `_CLAUDE.md` がある場合：**固有セクション（Active Context・独自スキーマ・独自プロトコル）は必ず保全**し、変更差分を提示して承認を得てから上書きする
   - 共通規約（AI-First・かんばん・伝播）は本文に複製せず「vault-liteスキルの規約に従う」と1行で参照する
   - Active Contextは**1プロジェクト=1行＋正本リンク**の粒度（SKILL.md「台帳の規律」）
4. `index.md` を再生成する（**カタログ専用**：フォルダ別のノート目録＋各1行説明。
   **Daily節は作らない** — デイリーはファイル名とFor future Claudeが自己記述）
5. 活動ログ：**git併用vaultでは `log.md` を作らない**（コミットメッセージが正。
   既存log.mdがあれば `_archived_` 凍結を提案）。git無しのvaultのみ、
   なければヘッダつきで新規作成、あれば追記のみ（上書き禁止）
6. **起動時の自動recap（オプトイン）を確認する**。ただし以下のどちらかなら聞かずにスキップ：
   `.claude/settings.json` に該当のSessionStart hookが既にある／`_CLAUDE.md` の固有ルールに
   「自動recap: 不要」の記録がある。どちらでもなければ
   「セッション起動時に自動で `/vault-recap` を実行するようにしますか？」と質問する。
   - **有効化する場合**: `.claude/settings.json` に以下を書く。既存の settings.json が
     あれば内容を保全してマージする（上書き禁止）：

     ```json
     {
       "hooks": {
         "SessionStart": [
           {
             "matcher": "startup",
             "hooks": [
               {
                 "type": "command",
                 "command": "echo 'このディレクトリはvault-lite vaultです。他の作業より先に /vault-recap を実行してください。'"
               }
             ]
           }
         ]
       }
     }
     ```

     仕組み: hookは起動時にこの指示文をコンテキストへ注入するだけで、実行するのは
     それを読んだClaude自身（hookからスラッシュコマンドは直接起動できない）。
     その旨をユーザーに一言伝える。
   - **見送られた場合**: `_CLAUDE.md` の「このvault固有のルール」に「自動recap: 不要」と
     記録し、以後のinitでは再度聞かない
7. 書いた内容を報告し、`_CLAUDE.md` を変えた場合はセッション再起動を案内する

古い情報の掃除もこのコマンドの責務：Active Contextの「(not yet set)」放置や
肥大（目安2〜3KB超）、実態と乖離したProjects表、旧様式の台帳
（index.mdのDaily節・git併用vaultの現役log.md）、存在しないノートへの参照を
見つけたら、修正案を提示する。
