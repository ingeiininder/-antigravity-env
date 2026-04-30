# Antigravity Environment Backup

此儲存庫包含了 Antigravity (Gemini) 的環境設置、自訂技能 (Skills)、全域規則 (Rules) 與知識庫 (Knowledge) 的備份。
你可以透過 clone 此儲存庫，在另一台電腦上快速還原你的工作環境與 AI 技能。

## 資料夾結構
- `rules/`：自訂的全域規範與提示詞設定 (例如 `global.md`)。
- `skills/`：所有已安裝與自訂的技能 (Skills)，包含 SEO、內容開發、簡報與其他所有工具。
- `knowledge/`：本地累積的知識庫與暫存資訊。
- `mcp_config.json`：MCP (Model Context Protocol) 伺服器配置。
- `user_settings.pb`：使用者的基本環境設定檔。

## 如何在另一台電腦還原？

1. **安裝 Git** (若尚未安裝)。
2. **Clone 此儲存庫**：
   在命令提示字元 (或 PowerShell) 中執行以下指令：
   ```bash
   git clone <你的_Git_網址> antigravity-env
   ```
3. **還原檔案**：
   將下載下來的 `antigravity-env` 資料夾內的內容，覆蓋到新電腦的 Antigravity App Data 目錄下：
   預設路徑通常為：`C:\Users\你的使用者名稱\.gemini\antigravity\`

   你可以使用 PowerShell 快速覆蓋：
   ```powershell
   # 進入 clone 下來的資料夾
   cd antigravity-env
   $target = "C:\Users\$env:USERNAME\.gemini\antigravity"
   
   # 若目標資料夾不存在則建立
   if (!(Test-Path $target)) { New-Item -ItemType Directory -Force -Path $target }
   
   # 複製所有環境設定
   Copy-Item -Path "rules" -Destination $target -Recurse -Force
   Copy-Item -Path "skills" -Destination $target -Recurse -Force
   Copy-Item -Path "knowledge" -Destination $target -Recurse -Force
   Copy-Item -Path "mcp_config.json" -Destination $target -Force
   Copy-Item -Path "user_settings.pb" -Destination $target -Force
   
   echo "還原完成！請重啟 Antigravity。"
   ```

4. **重啟 Antigravity**，你的新環境便會擁有目前所有的設定與技能。
