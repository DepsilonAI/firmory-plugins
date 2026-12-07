<p align="center"><img src="plugins/firmory/assets/logo-blue.png" alt="Firmory" width="88" height="88"></p>

# Firmory

**儲存 AI Skills，與團隊分享有效的方法**

在 Codex 或 Claude Code 連接 Firmory，將對話中調整好的方法保存為 Skill，保留步驟、檔案與經驗，供下一個任務或團隊成員使用。ChatGPT 與 Claude 請參考[平台接入指南](https://firmory.ai/integrations/)。

[English](README.md) · 繁體中文

[官網](https://firmory.ai/) · [安裝指南（英文）](docs/installation.md) · [版本紀錄（英文）](CHANGELOG.md) · [回報問題](https://github.com/DepsilonAI/firmory-plugins/issues/new/choose)

**[目前版本 1.1.5 與下載](README.md#zip-downloads)** · [MCP 端點](https://firmory.ai/mcp)。套件由 Firmory 自有的 marketplace 提供。

## Codex

```sh
codex plugin marketplace add DepsilonAI/firmory-plugins
codex plugin add firmory@firmory-plugins
codex -c 'mcp_servers.firmory_cloud.url="https://firmory.ai/mcp"' mcp login firmory_cloud --scopes user:org:read --oauth-client-registration cimd
```

在瀏覽器完成登入與授權，詢問 Firmory 可存取的團隊與工作空間。桌面版安裝方式見[安裝指南](docs/installation.md)。

## Claude Code

```sh
claude plugin marketplace add DepsilonAI/firmory-plugins
claude plugin install firmory@firmory-plugins
```

開新對話，在 `/mcp` 選擇 Firmory 雲端連線並完成授權，再詢問可存取的團隊與工作空間，不需要獨立的 setup 指令。需要有團隊存取權限的 Firmory 帳號，不需要安裝本機 Firmory CLI。

## 保存並重用第一個 Skill

1. 在 AI 對話中完成一個實際任務，保留讓結果符合需求的調整。
2. 在同一段對話要求：「用 Firmory 將剛才的步驟保存為可重用的 Skill。」檢查工作空間、可見範圍、步驟與附件，並核對返回的 Skill 連結和修訂版本。
3. 開新對話，連接同一團隊，要求：「使用 Firmory 的『Skill 名稱』完成這個任務。」提供新的輸入，確認讀取的 Skill 和版本。
4. 私密團隊分享需要付費方案。選擇接收者以及檔案、經驗和記憶的分享範圍。編輯會建立 revision；發佈更新後才替換共用 release。Pull 副本與 pin 版本有各自的更新控制。

Skill 會沿用工作空間的可見範圍，公開工作空間中的初始版本可能已公開。Markdown 匯入、目錄 Skill 重用及 GitHub 專案檔案同步是不同流程；手動匯入時請保留原始授權與署名。

## 資料如何使用

客戶端會將本次工具呼叫需要的查詢文字、檔案或版本識別碼等參數傳送至 Firmory。可用工具與資料由服務端依帳號權限決定；查詢流程不會為了回答問題而修改檔案。不要把帳號憑證貼到聊天或 GitHub issue。詳見[隱私政策](https://firmory.ai/privacy)與[服務條款](https://firmory.ai/terms)。

## 協助與維護

兩個平台的 catalog 指向同一份插件資料夾；後端程式與客戶資料不在此倉庫。套件與文件問題可透過 [GitHub issues](https://github.com/DepsilonAI/firmory-plugins/issues/new/choose) 回報；安全問題請使用 [SECURITY.md](SECURITY.md) 的私人聯絡方式。

維護規則見 [CONTRIBUTING.md](CONTRIBUTING.md) 與[發布指南](docs/maintaining.md)。

## 授權

插件程式碼與文件採用 [MIT 授權](LICENSE)。此授權不授予 Firmory 名稱或 Logo 的商標權，也不授予 Firmory 線上服務的使用權限。
