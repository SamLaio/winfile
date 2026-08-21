# WinFile Agent Rules

本檔是 `winfile` 的 agent / Codex 專案慣例檔。修改程式、資源、文件或建置設定前，先依照這裡的規則檢查。

## 專案定位

- 本專案是 Windows File Manager 的 Win32 C/C++ 版本。
- 主要程式碼在 `src/`，工具在 `tools/`，安裝包相關檔案在 `Package/` 與 `nuget/`。
- Visual Studio 方案檔是 `Winfile.sln`。
- 預設分支是 `master`。

## 文件語言

- 與維護者溝通、開發筆記、在地化說明與 release 摘要優先使用繁體中文。
- 程式碼識別字、Win32 API、檔名、資源 ID、外部產品名稱與引用原文可保留英文。

## 在地化

- 新語系應放在 `src/lang/`，依既有命名慣例使用：
  - `res_<locale>.rc`
  - `winfile_<locale>.dlg`
  - `suggest_<locale>.db`
- 語系資源由 `src/res.rc` 統一 include，檔案應維持 UTF-8，並沿用 `#pragma code_page(65001)`。
- 新增可選 UI 語言時，同步更新 `src/wfloc.c` 的 `fmLCIDs[]`。
- 新增語系檔時，同步更新 `src/Winfile.vcxproj` 與 `src/Winfile.vcxproj.filters`。
- 正體中文使用 `zh-TW`，resource language 設為 `LANG_CHINESE, SUBLANG_CHINESE_TRADITIONAL`。
- 舊版繁中資源可參考 `src/origrc/winfile.zh-TW.rc` 與 `src/w31rc/winfile.TradChin.rc`，但它們是 Big5/CP950 來源，不要直接 include 到新版 UTF-8 resource flow。

## Build And Test

- 本機可使用 Visual Studio Build Tools，不需要完整 Visual Studio IDE。
- 建置前先初始化 VS 開發者環境，例如：

```powershell
cmd /c '"C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\Common7\Tools\VsDevCmd.bat" -arch=x64 -host_arch=x64 && msbuild src\Winfile.vcxproj /p:Configuration=Release /p:Platform=x64'
```

- 修改 resource 後，優先跑最小驗證：
  - build `src/Winfile.vcxproj`
  - 執行 `tools/VerifyResources` 檢查各語系 menu/dialog/string 是否齊全
  - 啟動程式切換 UI language，檢查選單與主要對話框是否截斷
- 只有安裝 DesktopBridge/MSIX packaging targets 時，才需要建完整 `Winfile.sln`；單純 Build Tools 可能會在 `Package/Package.wapproj` 失敗。
- 若未執行建置或驗證，回報時要明確說明。

## Git Policy

- worktree 可能有維護者或前一輪 agent 的未提交變更；不要還原不相關變更。
- 不要使用 `git reset --hard`、`git checkout --` 等破壞性命令，除非維護者明確要求。
- 提交前先檢查 `git status --short`，只 stage 本次相關檔案。
- 不要提交 build output、暫存檔、IDE 快取或本機工具輸出。

## Coding Style

- 優先沿用現有 Win32 C/C++ 與 resource 檔風格。
- 使用 `rg` 搜尋。
- 手動小改用 `apply_patch`；大量機械轉換可用腳本，但要讓輸出檔案容易 review。
- 避免在在地化變更中混入無關重構。
- 註解只補必要背景，避免描述程式碼已經明顯表達的內容。
