<p align="center"><img src="plugins/firmory/assets/logo-blue.png" alt="Firmory" width="88" height="88"></p>

# Firmory

在對話中使用 Firmory 的 skill，或把有效的做法存成 skill。請在你使用的每個客戶端（例如 Codex、ChatGPT 或 Claude Code）分別連接 Firmory。

- **使用 skill。** 描述任務或貼上 Firmory 連結，就能使用你有權存取的 skill，無須逐一安裝。
- **儲存 skill。** 輸入「@firmory 把這個存成 skill」，記下步驟、工具、檔案和記憶。儲存前先確認工作空間和新 skill 的可見範圍。工作空間可能預設為公開。
- **確認權限。** 免費公開的 skill 是開源的。使用團隊私有的 skill 時，請在 Firmory 選擇所屬團隊。使用付費 skill 時，請以已解鎖該 skill 的帳號登入。單憑連結無法取得使用權。
- **確認版本。** 加入工作空間的 skill 可能固定在較早的版本。切換前可先檢視可用的更新。下載到本機的開源 skill 會保留下載時的版本。

[English](README.md) · 繁體中文

[官網](https://firmory.ai/) · [安裝指南（英文）](docs/installation.md) · [版本紀錄（英文）](CHANGELOG.md) · [回報問題](https://github.com/DepsilonAI/firmory-plugins/issues/new/choose)

**版本 1.2.1** · [MCP 端點](https://firmory.ai/mcp)。套件由 Firmory 自有的 marketplace 提供。

## 取得 Firmory

[下載 Codex 版](https://github.com/DepsilonAI/firmory-plugins/releases/download/v1.2.1/firmory-1.2.1-codex.zip) · [在 Codex 或 ChatGPT 開啟 Firmory](https://chatgpt.com/plugins/plugin_asdk_app_6ae80f414a488191a582e24283b42d9b) · [下載 Claude Code 版](https://github.com/DepsilonAI/firmory-plugins/releases/download/v1.2.1/firmory-1.2.1-claude-code.zip) · [圖解安裝指南](https://firmory.ai/download#plugins)

把下載的 Codex 版（ZIP 檔）直接拖進 **Customize → Plugins**，不需解壓縮；Codex CLI 使用者可用下方的 GitHub 安裝指令。Claude Code 版請先解壓縮，再依照裡面的 README 操作。

## Codex

```sh
codex plugin marketplace add DepsilonAI/firmory-plugins
codex plugin add firmory@firmory-plugins
codex -c 'mcp_servers.firmory_cloud.url="https://firmory.ai/mcp"' mcp login firmory_cloud --scopes user:org:read --oauth-client-registration cimd
```

在瀏覽器完成登入，然後直接問「Show me the skills shared with me」。Firmory 回答時會一併確認連接的團隊，不需要另外設定。從 App 安裝的方式見[安裝指南](docs/installation.md)。

## Claude Code

```sh
claude plugin marketplace add DepsilonAI/firmory-plugins
claude plugin install firmory@firmory-plugins
```

開新對話，在 `/mcp` 選擇 Firmory 雲端連線並完成授權，然後直接問「Show me the skills shared with me」。需要有團隊存取權限的 Firmory 帳號，不需要安裝本機 Firmory CLI。

## 開始對話

- @firmory 把這個存成 skill
- 找一個寫發布說明的 skill 來用
- 顯示分享給我的 skill
- 顯示我的工作空間中可用的專案和檔案

Firmory 會依目前的帳號和團隊權限傳回內容。想追問某個 skill、檔案或版本，可在同一個 Codex 或 Claude Code 對話繼續。

agent 如何存下、使用和分享 skill，以及引用團隊 Resources 裡的檔案，請見 [Firmory skill 指南（英文）](plugins/firmory/skills/firmory/references/production-library.md)。

## 資料如何使用

客戶端會把每次工具呼叫需要的參數傳送至 Firmory，例如搜尋詞、檔案識別碼或你要求儲存的內容。可存取的資料取決於帳號和工作空間權限。儲存後請查看結果，確認儲存位置和可見範圍。若提供復原選項，可以請 Firmory 復原這次儲存。

執行 skill 時，Firmory 可能會替團隊記錄使用情形。在支援的本機客戶端，你可以明確授權自動同步指定工作空間和專案內已連結的檔案。請勿把帳號憑證貼到聊天或 GitHub issue。詳見[插件說明（英文）](plugins/firmory/README.md)、[隱私政策](https://firmory.ai/privacy)與[服務條款](https://firmory.ai/terms)。

## 協助與維護

兩個平台的 catalog 指向同一份插件資料夾；後端程式與客戶資料不在此倉庫。套件與文件問題可透過 [GitHub issues](https://github.com/DepsilonAI/firmory-plugins/issues/new/choose) 回報；安全問題請使用 [SECURITY.md](SECURITY.md) 的私人聯絡方式。

維護規則見 [CONTRIBUTING.md](CONTRIBUTING.md) 與[發布指南](docs/maintaining.md)。

## 授權

插件程式碼與文件採用 [MIT 授權](LICENSE)。此授權不授予 Firmory 名稱或 Logo 的商標權，也不授予 Firmory 線上服務的使用權限。
