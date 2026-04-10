# Gemma Gem 技術文件

> 本文件目錄提供 Gemma Gem 專案的完整繁體中文技術分析，供後續開發參考。

## 專案簡介

**Gemma Gem** 是一個 Chrome 瀏覽器擴充功能，在瀏覽器內透過 WebGPU 本機執行 Google Gemma 4 模型。無需 API 金鑰、無需雲端服務、所有資料均留在使用者裝置上。它能讀取網頁內容、截圖、點擊元素、填寫表單、執行 JavaScript，並以聊天介面與使用者互動。

| 項目 | 內容 |
|------|------|
| 版本 | `0.2.0` |
| 授權 | Apache-2.0 |
| 套件管理器 | pnpm（**禁用** npm / yarn） |
| 語言 | TypeScript 5.9+ |
| 擴充功能框架 | WXT（基於 Vite） |
| AI 推論 | @huggingface/transformers（WebGPU + ONNX Runtime） |
| 支援模型 | Gemma 4 E2B（~500MB）/ E4B（~1.5GB），q4f16 量化，128K context |

## 文件目錄

| 文件 | 說明 |
|------|------|
| [architecture.md](./architecture.md) | 系統架構深入分析 — 三層架構、元件關係、資料流 |
| [modules.md](./modules.md) | 模組詳細解析 — 每個目錄與檔案的職責、介面、核心邏輯 |
| [message-flow.md](./message-flow.md) | 訊息流與通訊協定 — Chrome 訊息型別、完整時序圖、工具執行流程 |
| [development-guide.md](./development-guide.md) | 開發指南 — 環境設定、建置指令、除錯技巧、程式碼慣例、後續開發方向 |

## 快速指令參考

```bash
pnpm install          # 安裝依賴（postinstall 自動執行 wxt prepare）
pnpm dev              # 開發模式（HMR）
pnpm build            # 開發建置（含日誌與 source map）
pnpm build:prod       # 正式建置（日誌靜默）
pnpm compile          # TypeScript 型別檢查（tsc --noEmit）
pnpm zip              # 打包 Chrome 擴充 zip
```

## 專案目錄結構

```
gemma-gem/
├── package.json              # 專案中繼資料與腳本
├── wxt.config.ts             # WXT/Vite 建置設定、manifest 定義
├── tsconfig.json             # TypeScript 設定（延伸 .wxt/tsconfig.json）
├── CHANGELOG.md              # 版本變更紀錄
├── README.md                 # 英文 README
├── LICENSE                   # Apache-2.0 授權
│
├── agent/                    # 🧠 AI Agent 核心（可獨立抽取）
│   ├── types.ts              #    型別定義（ToolDefinition, ModelBackend...）
│   ├── agent-loop.ts         #    Agent 迭代迴圈
│   ├── prompt-builder.ts     #    Gemma 4 prompt 格式建構
│   ├── tool-parser.ts        #    模型輸出解析（工具呼叫、思考區塊）
│   └── index.ts              #    模組重新匯出
│
├── shared/                   # 📦 跨層共用模組
│   ├── messages.ts           #    Chrome 訊息型別聯集
│   ├── models.ts             #    模型設定（ID、HF repo、大小、context limit）
│   ├── tool-definitions.ts   #    工具定義（給模型的 JSON Schema）
│   └── logger.ts             #    條件式日誌（dev 全開 / prod 只有 error）
│
├── entrypoints/              # 🚪 WXT 進入點
│   ├── background.ts         #    Service Worker 進入點
│   ├── content.ts            #    Content Script 進入點
│   └── offscreen/            #    Offscreen Document
│       ├── index.html        #        HTML 載入頁
│       └── main.ts           #        初始化、訊息監聽、Agent 執行
│
├── background/               # ⚙️ Service Worker 邏輯
│   ├── message-router.ts     #    訊息路由與分派
│   └── offscreen-manager.ts  #    Offscreen Document 生命週期管理
│
├── content/                  # 🎨 Content Script 邏輯
│   ├── chat-overlay.ts       #    Shadow DOM 聊天 UI（完整 CSS + 互動）
│   ├── gem-icon.ts           #    寶石圖示 + 進度環
│   └── tool-executors.ts     #    DOM 工具同步執行
│
├── offscreen/                # 🤖 Offscreen Document 邏輯
│   └── model-host.ts         #    Gemma 4 模型載入、推論、串流
│
└── public/                   # 靜態資源
    └── ort/                  #    ONNX Runtime WASM 檔案（建置時複製）
```

## 技術棧一覽

```
┌─────────────────────────────────────────────────┐
│                  Gemma Gem                       │
├─────────────────────────────────────────────────┤
│  UI 層：Shadow DOM + CSS-in-JS + marked(MD)     │
│  Agent 層：AgentLoop + PromptBuilder + ToolParser│
│  推論層：@huggingface/transformers + WebGPU      │
│  通訊層：Chrome Extension Messaging API          │
│  儲存層：chrome.storage.local                    │
│  建置層：WXT (Vite) + TypeScript                 │
└─────────────────────────────────────────────────┘
```
