<p align="center"><img src="plugins/firmory/assets/logo-blue.png" alt="Firmory" width="88" height="88"></p>

# Firmory

**你和 AI 聊出來的好做法，@firmory 一句話存成 skill。私下給團隊用，或者開源給全世界。不用下載安裝，@firmory 就能用。**

- **一句話存下來** — @firmory save this。步驟、工具、檔案和記憶都存在一起。
- **裝一次，所有 skill 都能用** — 只要連接 Firmory 一次，每個 skill 在每個 agent 裡都能直接用。
- **永遠是最新版** — skill 改好了，大家下次用的就是新版。
- **給團隊，或給所有人** — 留在團隊內部用，或者開源出去。

Firmory 可以在 Codex、ChatGPT 和 Claude Code 使用。skill 不必在每個 agent 裡一個個安裝：連接 Firmory 一次，團隊存下的每個 skill 和每個開源 skill 就都能用，永遠是最新版，檔案和記憶也一起帶著。別人傳來的 Firmory 連結、分享給你的內容，都可以直接打開來用。開源 skill 也可以下載到其他 AI 工具使用；團隊私有的 skill 只透過 Firmory 使用。

[English](README.md) · 繁體中文

[官網](https://firmory.ai/) · [安裝指南（英文）](docs/installation.md) · [版本紀錄（英文）](CHANGELOG.md) · [回報問題](https://github.com/DepsilonAI/firmory-plugins/issues/new/choose)

**版本 1.1.4** · [MCP 端點](https://firmory.ai/mcp)。套件由 Firmory 自有的 marketplace 提供。

## 取得 Firmory

[下載 Codex 版](https://github.com/DepsilonAI/firmory-plugins/releases/download/v1.1.4/firmory-1.1.4-codex.zip) · [在 Codex 或 ChatGPT 開啟 Firmory](https://chatgpt.com/plugins/plugin_asdk_app_6ae80f414a488191a582e24283b42d9b) · [下載 Claude Code 版](https://github.com/DepsilonAI/firmory-plugins/releases/download/v1.1.4/firmory-1.1.4-claude-code.zip) · [圖解安裝指南](https://firmory.ai/download#plugins)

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

Firmory 只會傳回團隊有權查看的內容。想追問某個 skill、檔案或版本，可在同一個 Codex 或 Claude Code 對話繼續。

agent 如何存下、使用和分享 skill，以及引用團隊 Resources 裡的檔案，請見 [Firmory skill 指南（英文）](plugins/firmory/skills/firmory/references/production-library.md)。

## 資料如何使用

客戶端會把每次工具呼叫需要的參數傳送至 Firmory，例如查詢文字、skill 或檔案的識別碼，或是你要求存下的內容。可用工具與資料由服務端依帳號權限決定。Firmory 只在你要求時才存，存完會告訴你存了什麼、誰看得到，也可以復原。使用 skill 時會記錄這次使用，讓團隊看到哪些 skill 常被重複使用。不要把帳號憑證貼到聊天或 GitHub issue。詳見[插件說明（英文）](plugins/firmory/README.md)、[隱私政策](https://firmory.ai/privacy)與[服務條款](https://firmory.ai/terms)。

## 協助與維護

兩個平台的 catalog 指向同一份插件資料夾；後端程式與客戶資料不在此倉庫。套件與文件問題可透過 [GitHub issues](https://github.com/DepsilonAI/firmory-plugins/issues/new/choose) 回報；安全問題請使用 [SECURITY.md](SECURITY.md) 的私人聯絡方式。

維護規則見 [CONTRIBUTING.md](CONTRIBUTING.md) 與[發布指南](docs/maintaining.md)。

## 授權

插件程式碼與文件採用 [MIT 授權](LICENSE)。此授權不授予 Firmory 名稱或 Logo 的商標權，也不授予 Firmory 線上服務的使用權限。
