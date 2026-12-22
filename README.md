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

1. 把 `CLAUDE.md` 與 `.claude/` 資料夾複製到專案根目錄。**既有檔案不要整檔覆蓋**：
   - 已有 `.claude/settings.json`：只合併 `model`、`effortLevel` 兩個鍵。
   - 已有 `CLAUDE.md`：保留原內容，把指令與限制整理進第 0 章，再附上範本其餘章節；規則衝突時以專案原有規則為準，並刪除重複或矛盾的條文。章節編號不要改，代理檔會引用。
   - 只有 `AGENTS.md`：在 `CLAUDE.md` 開頭加一行 `@AGENTS.md`，否則新增 `CLAUDE.md` 後，`AGENTS.md` 預設不再載入。
   - `.claude/agents/` 已有同名代理：先比對再決定保留哪一份。
2. 填寫 `CLAUDE.md` 第 0 章「專案資訊」（技術棧、Build / Test 指令、禁止修改區域），不適用的欄位填「無」。Monorepo 的各子專案指令寫在該子目錄的 `CLAUDE.md`，第 0 章只留共用項目。
3. 在專案根目錄執行 `claude plugin validate .claude/agents`，確認 6 個代理檔的 frontmatter 都能正確解析（不會檢查工具名稱或模型是否可用）。
4. 重新啟動 Claude Code，輸入 `@` 後打代理名稱（例如 `@fast`），選單會列出代理，確認 6 個都在；代理執行時用 `/tasks` 可以看到它實際使用的模型與 effort。

## 📌 版本需求

- 需要 **Claude Code v2.1.354 以上**（`opus` 別名從此版起對應 Opus 5.6；Fable 5.2 需要 v2.1.321 以上），用 `claude update` 升級。
- 主代理重新派發時覆寫 `effort`，需要 v2.1.292 以上；`omitClaudeMd` 需要 v2.1.271 以上。
- `/agents` 在新版只會顯示提示文字，不再列出代理，所以改用上面的步驟 3、4 確認。

## ⚙️ 可調整項目

- **主對話模型**：`.claude/settings.json` 已設為 `opus`、`high`。想臨時調整，在對話中用 `/model`、`/effort` 切換；開新對話後用 `/model` 確認實際的模型與 effort。
- **模型別名**：代理檔使用 `opus`、`haiku`、`fable` 別名，新版模型推出後，更新 Claude Code 就會跟上（文件中的版本號仍需手動更新）。若你的 Claude Code 版本不認得某個別名，改填完整 ID（`claude-opus-5-6`、`claude-haiku-5-5`、`claude-fable-5-2`）。
- **第三方平台**：上述對應以 Anthropic API 為準。在 Amazon Bedrock、Google Cloud、Microsoft Foundry 等平台，`haiku` 目前對應 Haiku 4.5，它不在支援 `effort` 的模型清單中；可用 `ANTHROPIC_DEFAULT_HAIKU_MODEL` 指定模型。
- **省用量**：把 `deep-reviewer`、`project-architect-deep` 改成 `model: opus`、`effort: xhigh`，並同步更新 `CLAUDE.md` 第 2 章表格、4.2 升級路徑，以及這兩個代理檔中「仍無法形成結論時」「仍無法解決時」的升級建議（此時「Opus xhigh 交叉驗證」已無意義，改為直接回報使用者）。若實作多為範圍明確的小修改，也可把 `code-worker` 改成 `model: sonnet`（Sonnet 5.6，單價約為 Opus 5.6 的一半）。
- **跨專案共用**：代理檔也可以放在 `~/.claude/agents/`，所有專案都能使用；專案內的同名檔案會優先。代理會引用 `CLAUDE.md` 的章節，沒有套用本範本 `CLAUDE.md` 的專案會缺少這些規則。

## ⚠️ 已知限制

- **「唯讀」與「僅規劃文件」是靠提示詞約束**：`test-verifier`、`deep-reviewer`、`project-architect`、`project-architect-deep` 都有 `Bash` / `PowerShell`，兩個 architect 另有 `Write`，技術上仍能改檔；只有 `fast-reader` 由工具清單強制唯讀。要禁止特定指令，在 `.claude/settings.json` 的 `permissions.deny` 加入規則（例如 `Bash(git push *)`）；這類規則對主對話和所有子代理都生效，但只比對指令文字，不是完整的安全邊界。Windows 要同時加上 `PowerShell(git push *)`，因為 `Bash` 規則不會限制 PowerShell 工具。
- **子代理不會互相呼叫**：6 個代理都沒有 `Agent` 工具，升級一律回到主代理決定，這是為了控制成本。
- **環境變數會蓋過設定**：若設了 `CLAUDE_CODE_EFFORT_LEVEL`，代理檔的 `effort` 不會生效；若設了 `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`，代理檔的 `model` 不會生效（改用 `CLAUDE_CODE_SUBAGENT_MODEL`，未設定時用主對話的模型）。
- **Haiku 5.5 的長提示加價**：提示超過 10 萬 Token 時，整個請求的單價約為 5 倍，所以 `fast-reader`、`test-verifier` 只回傳精簡結果，不要讓它們讀整個專案。
