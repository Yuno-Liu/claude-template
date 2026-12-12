# 🚀 Claude Code 代理範本：使用說明

## 📁 檔案結構

```
專案根目錄/
├── CLAUDE.md                          # 全域規則（主對話與子代理都會載入）
└── .claude/
    ├── settings.json                  # 主對話預設：Opus、effort high
    └── agents/
        ├── fast-reader.md             # Haiku：搜尋、定位、摘要（唯讀、不載入 CLAUDE.md）
        ├── code-worker.md             # Opus medium：實作、修 Bug、測試
        ├── test-verifier.md           # Haiku：Build / Test / 弱點掃描（不改碼）
        ├── project-architect.md       # Opus high：規劃、技術選型、一般資安審查
        ├── project-architect-deep.md  # Fable：規劃升級接手、設計層資安審查（高成本）
        └── deep-reviewer.md           # Fable：深度根因、完整資安稽核（唯讀、高成本）
```

## 🛠️ 套用步驟

1. 把 `CLAUDE.md` 與 `.claude/` 資料夾複製到新專案根目錄。專案若已有 `.claude/settings.json`，把範本的 `model`、`effortLevel` 兩個鍵合併進去，不要整檔覆蓋。
2. 填寫 `CLAUDE.md` 第 0 章「專案資訊」（技術棧、Build / Test 指令、禁止修改區域）。
3. 在專案根目錄執行 `claude plugin validate .claude/agents`，確認 6 個代理檔的格式都正確。
4. 重新啟動 Claude Code，輸入 `@` 後打代理名稱（例如 `@fast`），選單會列出代理，確認 6 個都在；代理執行時用 `/tasks` 可以看到它實際使用的模型與 effort。

## 📌 版本需求

- 建議 **Claude Code v2.1.293 以上**（Haiku 5.5 的最低建議版本），用 `claude update` 升級。
- 主代理重新派發時覆寫 `effort`，需要 v2.1.292 以上；`omitClaudeMd` 需要 v2.1.271 以上。
- `/agents` 在新版只會顯示提示文字，不再列出代理，所以改用上面的步驟 3、4 確認。

## ⚙️ 可調整項目

- **主對話模型**：`.claude/settings.json` 已設為 `opus`、`high`。想臨時調整，在對話中用 `/model`、`/effort` 切換；開新對話後用 `/model` 確認實際的模型與 effort。
- **模型別名**：代理檔使用 `opus`、`haiku`、`fable` 別名，未來新版模型推出時會自動跟上。若你的 Claude Code 版本不認得某個別名，改填完整 ID（`claude-opus-5-5`、`claude-haiku-5-5`、`claude-fable-5-2`）。
- **省用量**：把 `deep-reviewer`、`project-architect-deep` 改成 `model: opus`、`effort: xhigh`。
- **跨專案共用**：代理檔也可以放在 `~/.claude/agents/`，所有專案都能使用；專案內的同名檔案會優先。

## ⚠️ 已知限制

- **「唯讀」是靠提示詞約束**：`test-verifier`、`deep-reviewer`、`project-architect` 都有 `Bash`，技術上仍能透過指令改檔。要強制禁止特定指令，在 `.claude/settings.json` 的 `permissions.deny` 加入規則（例如 `Bash(git push *)`）；這類規則對主對話和所有子代理都生效。
- **子代理不會互相呼叫**：6 個代理都沒有 `Agent` 工具，升級一律回到主代理決定，這是為了控制成本。
- **環境變數會蓋過設定**：若設了 `CLAUDE_CODE_EFFORT_LEVEL` 或 `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`，代理檔裡的 `effort` 或 `model` 不會生效。
- **Haiku 5.5 的長提示加價**：提示超過 10 萬 Token 時單價較高，所以 `fast-reader`、`test-verifier` 只回傳精簡結果，不要讓它們讀整個專案。
