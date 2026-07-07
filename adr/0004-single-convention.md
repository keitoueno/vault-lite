# ADR-0004: 規約の一本化（フォルダ1系統・フロントマター1定義）

- **日付:** 2026-07-07
- **状態:** accepted

## 背景

上流スキルの監査で見つかった最大の構造欠陥は「規約の多重定義」だった：

1. フォルダ規約が2系統併存 — `Daily/`・`Projects/`（大文字系）と
   `wiki/daily/`・`raw/`（wiki系）がコマンドごとにバラバラで、
   **書き込み先と読み込み先が食い違う**（daily↔recap、adr↔learn 等）
2. フロントマター必須項目が3箇所で別定義（2項目 vs 4項目 vs 実例は別内容）
3. 各vaultの `_CLAUDE.md` にテンプレ全文（AI-Firstルール・Kanban規約等）が
   複製され、13ファイルに同文が散在。テンプレを直しても既存vaultに波及しない

## 判断

**すべての規約は SKILL.md にのみ定義し、他の場所には複製しない。**

- フォルダ規約は**大文字系1系統のみ**（`Daily/` `Projects/` `People/`
  `Boards/` `Ideas/` `Knowledge/` `Dev Logs/`）。
  実際に運用中の全vaultがこの系統だったため
- フロントマター必須項目は **`date` / `type` / `tags` / `ai-first: true` の4つ**
  で一本化（上流のValidator基準を採用）
- 各vaultの `_CLAUDE.md` には**そのvault固有の情報だけ**を書く
  （Identity / Active Context / 実在フォルダのマップ / 固有スキーマ）。
  共通規約は「vault-liteスキルに従う」の1行で参照する

## 影響

- `_CLAUDE.md` は従来の約6KB → 約2〜3KB に薄くなる
- 規約変更はSKILL.mdの1箇所を直せば全vaultに即時波及する
- Folder Map には**実在するフォルダしか載せない**。
  「将来作るかもしれないフォルダ」を載せると死んだ記述になる（実測: 6 vault が形骸化）
