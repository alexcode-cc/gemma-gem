# 系統架構深入分析

## 總覽

Gemma Gem 採用 Chrome Extension Manifest V3 的三層架構，各層在獨立的執行環境中運行，透過 Chrome Extension Messaging API 通訊。

```
┌────────────────────┐    ┌──────────────────┐    ┌───────────────────────┐
│   Content Script   │◄──►│  Service Worker  │◄──►│  Offscreen Document   │
│                    │    │  (Background)     │    │                       │
│  • 聊天 UI         │    │  • 訊息路由       │    │  • Gemma 4 模型       │
│  • DOM 工具執行     │    │  • 截圖擷取       │    │  • Agent 迴圈         │
│  • 頁面快照         │    │  • JS 執行        │    │  • WebGPU 推論        │
│  • 使用者互動       │    │  • Offscreen 管理 │    │  • Token 串流         │
└────────────────────┘    └──────────────────┘    └───────────────────────┘
```

## 三層詳解

### 1. Content Script（前端互動層）

**執行環境**：每個匹配 `<all_urls>` 的頁面中注入

**職責**：
- 注入浮動寶石圖示（`gem-icon.ts`）至頁面右下角
- 建立 Shadow DOM 聊天覆蓋層（`chat-overlay.ts`），隔離樣式避免與頁面衝突
- 擷取頁面快照（標題 + URL + body 內文，最大 8000 字元）作為 context 隨訊息傳送
- 執行 DOM 操作工具：`read_page_content`、`click_element`、`type_text`、`scroll_page`
- 管理每站停用狀態（`gemma_disabled_sites` in `chrome.storage.local`）
- 接收並顯示 Agent 回應（串流 chunk、思考區塊、工具呼叫、最終回應）

**關鍵設計**：
- 使用 `closed` Shadow DOM 完全隔離 UI 樣式
- 所有鍵盤事件在 input 上 `stopPropagation`，防止與頁面快捷鍵衝突
- Markdown 渲染使用 `marked` 函式庫，在每個換行觸發增量渲染
- 思考區塊預設摺疊，帶漸層遮罩，點擊展開

### 2. Service Worker（中間路由層）

**執行環境**：Chrome 的 Background Service Worker

**職責**：
- 啟動時立即建立 Offscreen Document（讓模型提前開始載入）
- 統一的訊息路由器（`setupMessageRouter()`）：接收所有訊息並分派到正確目標
- 執行需要特權 API 的工具：
  - `take_screenshot`：使用 `chrome.tabs.captureVisibleTab()` 擷取頁面截圖
  - `run_javascript`：使用 `chrome.scripting.executeScript()` 在 MAIN world 執行 JS
- 持久化模型選擇：收到 `model:switch` 時寫入 `chrome.storage.local`
- 將 `model:status` 和 `gpu:warning` 轉發給當前活躍分頁

**關鍵設計**：
- 所有 `sendMessage` 呼叫都包裹 `.catch(() => {})` 防止接收端不存在時的錯誤
- `run_javascript` 使用 `new Function(code)()` 執行，最後一個表達式作為回傳值
- 路由器使用 `return true` 表示非同步回應，所有 handler 都是 async

### 3. Offscreen Document（AI 推論層）

**執行環境**：獨立的 Offscreen Document（`offscreen.html`），具備完整 DOM 與 WebGPU 存取能力

**職責**：
- 託管 Gemma 4 模型（`GemmaModelHost`）
- 管理模型載入、卸載、切換（含 GPU 資源正確釋放）
- 執行 Agent 迴圈（`AgentLoop`）：生成 → 解析 → 工具呼叫 → 迭代
- 建立工具執行器（`createToolExecutor`）：將工具呼叫透過訊息傳送並等待結果
- 串流 token 回傳給 Content Script 即時顯示
- 檢查 WebGPU 相容性（`shader-f16` 支援）

**關鍵設計**：
- 使用 `chrome.offscreen.Reason.WORKERS` 建立，因為需要 WebGPU 存取
- 每個 tab 維護一個 Agent 實例（`currentAgent` / `currentTabId`）
- 工具執行使用 Promise + requestId 模式，超時設定 120 秒
- 支援使用者中止（`AbortController` 傳遞到模型的 `generate` 方法）

## 為什麼是三層架構？

Chrome Extension MV3 的設計限制決定了這個架構：

| 限制 | 影響 | 解決方案 |
|------|------|----------|
| Service Worker 無 DOM | 無法執行 WebGPU（需要 GPU adapter） | 使用 Offscreen Document |
| Service Worker 無 WebGPU | 無法直接載入模型 | Offscreen Document 提供完整 Web API |
| Content Script 受 CSP 限制 | 無法載入 WASM 模組 | 推論放在 Offscreen Document |
| Offscreen Document 無 tab API | 無法截圖或執行 tab script | Service Worker 處理特權操作 |
| Content Script 可存取 DOM | 需要操作頁面元素 | DOM 工具在 Content Script 執行 |

## 資料儲存

專案不使用任何伺服器端資料庫，僅使用 `chrome.storage.local`：

| 鍵名 | 型別 | 用途 |
|------|------|------|
| `gemma_selected_model` | `ModelId`（`'gemma-4-e2b'` \| `'gemma-4-e4b'`） | 使用者選擇的模型，跨 session 持久化 |
| `gemma_disabled_sites` | `string[]`（hostname 陣列） | 使用者停用擴充功能的網站清單 |

對話歷史僅存在於 Offscreen Document 的記憶體中（`AgentLoop.history`），頁面重新載入或擴充功能重啟後即清除。

## 模型資源管理

```
首次載入                           後續載入
───────                           ────────
HuggingFace Hub                   瀏覽器快取（Cache Storage）
     │                                 │
     ▼                                 ▼
ONNX 模型檔案下載（q4f16）        直接從快取讀取
     │                                 │
     ▼                                 ▼
@huggingface/transformers 載入     @huggingface/transformers 載入
     │                                 │
     ▼                                 ▼
WebGPU 裝置初始化                  WebGPU 裝置初始化
     │                                 │
     ▼                                 ▼
    就緒                              就緒
```

模型切換時的資源管理流程：
1. `AgentLoop` 清除對話歷史
2. 呼叫 `model.dispose()` 釋放 GPU 資源
3. 重設所有狀態（`model = null`, `processor = null`）
4. 載入新模型

## Manifest 權限

```typescript
permissions: ['activeTab', 'scripting', 'offscreen', 'storage']
host_permissions: ['<all_urls>']
```

| 權限 | 用途 |
|------|------|
| `activeTab` | 擷取當前分頁截圖 |
| `scripting` | 在頁面 MAIN world 執行 JavaScript |
| `offscreen` | 建立 Offscreen Document 來執行 WebGPU 推論 |
| `storage` | 持久化模型選擇與網站停用清單 |
| `<all_urls>` | Content Script 注入所有頁面 + 截圖所有頁面 |

## CSP 設定

```
script-src 'self' 'wasm-unsafe-eval'; object-src 'self'
```

`wasm-unsafe-eval` 是 ONNX Runtime Web 執行 WASM 模組所必需的。ONNX Runtime 的 WASM 檔案在建置時由 `wxt.config.ts` 的 `copyOrtFiles()` 從 `node_modules` 複製到 `public/ort/`，確保從擴充功能自身載入而非 CDN。

## 模型設定

```typescript
// shared/models.ts
'gemma-4-e2b': {
  hfModelId: 'onnx-community/gemma-4-E2B-it-ONNX',  // HuggingFace repo
  downloadSize: '~500MB',
  contextLimit: 128_000,  // 128K token
}
'gemma-4-e4b': {
  hfModelId: 'onnx-community/gemma-4-E4B-it-ONNX',
  downloadSize: '~1.5GB',
  contextLimit: 128_000,
}
```

兩個模型都使用 `q4f16` 量化（4-bit 權重、16-bit 計算），在 WebGPU 上推論。預設使用較小的 E2B 模型。
