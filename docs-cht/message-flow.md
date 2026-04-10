# 訊息流與通訊協定

本文件詳細描述 Gemma Gem 三層架構之間的訊息流動路徑與完整時序。

## 通訊基礎

所有層間通訊使用 **Chrome Extension Messaging API**：
- `chrome.runtime.sendMessage()` — 傳送到 Service Worker / Offscreen Document
- `chrome.tabs.sendMessage(tabId, ...)` — 從 SW 傳送到特定 tab 的 Content Script
- `chrome.runtime.onMessage.addListener()` — 接收訊息

所有訊息共用 `Message` 聯集型別（`shared/messages.ts`），以 `type` 欄位作為判別。

---

## 場景一：使用者送出訊息（完整對話流程）

```
Content Script           Service Worker           Offscreen Document
     │                        │                        │
     │  chat:send             │                        │
     │  {text, settings,      │                        │
     │   pageContext}          │                        │
     ├───────────────────────►│                        │
     │                        │  agent:run             │
     │                        │  {tabId, userMessage,  │
     │                        │   settings, pageContext}│
     │                        ├───────────────────────►│
     │                        │                        │
     │                        │                        │  ┌─── AgentLoop.run() ───┐
     │                        │                        │  │                       │
     │                        │  agent:chunk           │  │  模型生成（串流）      │
     │  agent:chunk           │  {tabId, text}         │  │                       │
     │◄───────────────────────┤◄───────────────────────┤  │  (onChunk callback)   │
     │  （即時顯示串流文字）    │                        │  │                       │
     │                        │                        │  │                       │
     │                        │  agent:chunk           │  │  (onThinkingChunk)    │
     │  agent:chunk           │  {tabId,               │  │                       │
     │  "[Thinking] ..."      │   "[Thinking] ..."}    │  │                       │
     │◄───────────────────────┤◄───────────────────────┤  │                       │
     │  （顯示思考區塊）       │                        │  │                       │
     │                        │                        │  │                       │
     │                        │  agent:response        │  │  迴圈結束             │
     │  agent:response        │  {tabId, text}         │  │                       │
     │◄───────────────────────┤◄───────────────────────┤  └───────────────────────┘
     │  （最終回應，重新渲染）  │                        │
```

## 場景二：工具呼叫（DOM 工具 — Content Script 執行）

以 `read_page_content` 為例：

```
Content Script           Service Worker           Offscreen Document
     │                        │                        │
     │                        │                        │  AgentLoop 偵測工具呼叫
     │                        │  tool:execute          │
     │                        │  {tabId, requestId,    │
     │                        │   call: {name:         │
     │                        │   "read_page_content", │
     │                        │    arguments: {...}}}   │
     │                        │◄───────────────────────┤
     │                        │                        │
     │                        │  （非截圖、非 JS）     │
     │  agent:tool_call       │                        │
     │  {requestId, call}     │                        │
     │◄───────────────────────┤                        │
     │                        │                        │
     │  executeContentTool()  │                        │
     │  （DOM 操作）           │                        │
     │                        │                        │
     │  tool:result           │                        │
     │  {requestId, result}   │                        │
     ├───────────────────────►│  tool:result           │
     │                        │  {requestId, result}   │
     │                        ├───────────────────────►│
     │                        │                        │
     │                        │                        │  resolve(result)
     │                        │                        │  → AgentLoop 繼續迭代
```

## 場景三：截圖工具（Service Worker 執行）

```
Content Script           Service Worker           Offscreen Document
     │                        │                        │
     │                        │  tool:execute          │
     │                        │  {call: {name:         │
     │                        │   "take_screenshot"}}  │
     │                        │◄───────────────────────┤
     │                        │                        │
     │                        │  chrome.tabs           │
     │                        │  .captureVisibleTab()  │
     │                        │         │              │
     │                        │         ▼              │
     │                        │  PNG data URL          │
     │                        │                        │
     │                        │  tool:result           │
     │                        │  {requestId,           │
     │                        │   result: {screenshot: │
     │                        │    "data:image/png..." │
     │                        │   }}                   │
     │                        ├───────────────────────►│
     │                        │                        │
     │                        │                        │  AgentLoop:
     │                        │                        │  1. 暫存 imageDataUrl
     │                        │                        │  2. 替換為 {screenshot: 'captured'}
     │                        │                        │  3. 下次 generate() 傳入圖片
```

## 場景四：JavaScript 執行（Service Worker 代理）

```
Content Script           Service Worker           Offscreen Document
     │                        │                        │
     │                        │  tool:execute          │
     │                        │  {call: {name:         │
     │                        │   "run_javascript",    │
     │                        │   arguments: {code}}}  │
     │                        │◄───────────────────────┤
     │                        │                        │
     │  chrome.scripting      │                        │
     │  .executeScript()      │                        │
     │  (MAIN world)          │                        │
     │◄─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┤                        │
     │  new Function(code)()  │                        │
     │─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─►│                        │
     │                        │                        │
     │                        │  tool:result           │
     │                        │  {result: {value: ...}}│
     │                        ├───────────────────────►│
```

注意：`run_javascript` 不是在 Content Script 內部執行，而是 Service Worker 透過 `chrome.scripting.executeScript` API，在頁面的 **MAIN world** 中執行。這意味著程式碼可存取頁面的完整 DOM 與全域變數。

## 場景五：模型載入

```
Content Script           Service Worker           Offscreen Document
     │                        │                        │
     │  chat:open             │                        │
     ├───────────────────────►│                        │
     │                        │  ensureOffscreen()     │
     │                        │         │              │
     │                        │  讀取 storage          │
     │                        │  → modelId             │
     │                        │                        │
     │                        │  model:load            │
     │                        │  {modelId}             │
     │                        ├───────────────────────►│
     │                        │                        │
     │                        │                        │  checkGPUCompatibility()
     │                        │  gpu:warning (if any)  │
     │  gpu:warning           │◄───────────────────────┤
     │◄───────────────────────┤                        │
     │                        │                        │  modelHost.load()
     │                        │                        │     │
     │                        │  model:status          │     │ 下載進度
     │  model:status          │  {status: 'loading',   │     │
     │  （更新進度環 + 狀態列）│   progress: 45}       │     │
     │◄───────────────────────┤◄───────────────────────┤     │
     │                        │                        │     │
     │                        │  ... (持續回報進度) ... │     │
     │                        │                        │     │
     │                        │  model:status          │     ▼
     │  model:status          │  {status: 'ready',     │  載入完成
     │  （隱藏進度環、啟用輸入）│   modelId: '...'}    │
     │◄───────────────────────┤◄───────────────────────┤
```

## 場景六：模型切換

```
Content Script           Service Worker           Offscreen Document
     │                        │                        │
     │  model:switch          │                        │
     │  {modelId: 'e4b'}      │                        │
     ├───────────────────────►│                        │
     │                        │  storage.set(modelId)  │
     │                        │  ensureOffscreen()     │
     │                        │                        │
     │                        │  model:switch          │
     │                        │  {modelId: 'e4b'}      │
     │                        ├───────────────────────►│
     │                        │                        │
     │                        │                        │  1. agent.clearHistory()
     │                        │                        │  2. currentAgent = null
     │                        │                        │  3. modelHost.load('e4b')
     │                        │                        │     → unload() 舊模型
     │                        │                        │     → model.dispose()
     │                        │                        │     → 載入新模型
     │                        │                        │
     │  model:status          │  model:status          │
     │  {status: 'loading'}   │  {status: 'loading'}   │
     │◄───────────────────────┤◄───────────────────────┤
     │                        │                        │
     │  ... (進度更新) ...     │                        │
     │                        │                        │
     │  model:status          │  model:status          │
     │  {status: 'ready'}     │  {status: 'ready',     │
     │                        │   modelId: 'e4b'}      │
     │◄───────────────────────┤◄───────────────────────┤
```

## 場景七：使用者中止生成

```
Content Script           Service Worker           Offscreen Document
     │                        │                        │
     │  chat:stop             │                        │
     ├───────────────────────►│  chat:stop             │
     │                        ├───────────────────────►│
     │                        │                        │
     │                        │                        │  modelHost.abort()
     │                        │                        │  → AbortController.abort()
     │                        │                        │  → model.generate() throws AbortError
     │                        │                        │
     │                        │                        │  agent.abort()
     │                        │                        │  → aborted = true
     │                        │                        │  → 迴圈下次迭代提前結束
```

Content Script 端不等待 Offscreen 的回應，直接在本地處理 UI 狀態：
- `finalizeThinkingStream()` — 結束思考串流
- `finalizeStream('')` — 清空回應串流
- `addMessage('Stopped', 'stopped')` — 顯示停止訊息
- 重新啟用輸入

## 訊息型別總覽圖

```
                    Content Script
                         │
              ┌──────────┼──────────┐
              │          │          │
        chat:send   chat:open  chat:stop
        tool:result settings:update
        model:switch context:clear
              │          │          │
              └──────────┼──────────┘
                         │
                         ▼
                  Service Worker
                    (路由器)
                         │
              ┌──────────┼──────────┐
              │          │          │
        agent:run   model:load  tool:execute
        settings:update  chat:stop
        context:clear model:switch
        tool:result
              │          │          │
              └──────────┼──────────┘
                         │
                         ▼
                Offscreen Document
                         │
              ┌──────────┼──────────┐
              │          │          │
      agent:response agent:chunk  tool:execute
      model:status   gpu:warning
              │          │          │
              └──────────┼──────────┘
                         │
                         ▼
                  Service Worker
                    (路由器)
                         │
                         ▼
                  Content Script
```

## 工具執行分派表

| 工具名稱 | 執行位置 | 執行機制 | 回傳方式 |
|----------|---------|---------|---------|
| `read_page_content` | Content Script | `executeContentTool()` 同步 DOM 查詢 | Content → SW → Offscreen |
| `click_element` | Content Script | `element.click()` 同步執行 | Content → SW → Offscreen |
| `type_text` | Content Script | 設定 `value` + 觸發事件 | Content → SW → Offscreen |
| `scroll_page` | Content Script | `window.scrollBy()` 同步執行 | Content → SW → Offscreen |
| `take_screenshot` | Service Worker | `chrome.tabs.captureVisibleTab()` | SW 直接 → Offscreen |
| `run_javascript` | 頁面 MAIN world | `chrome.scripting.executeScript()` | SW 直接 → Offscreen |

## requestId 機制

工具呼叫使用 `requestId` 進行請求-回應配對：

1. Offscreen Document 產生唯一 ID：`tool_${++requestIdCounter}`
2. 建立 Promise 並存入 `pendingToolResults` Map（附帶 120 秒超時）
3. 傳送 `tool:execute` 訊息（含 `requestId`）
4. 收到 `tool:result` 時，用 `requestId` 從 Map 中找到對應的 `resolve` 並呼叫
5. 清除超時計時器，從 Map 中移除

這個模式解決了 Chrome Extension Messaging 本身不支援請求-回應配對的問題。
