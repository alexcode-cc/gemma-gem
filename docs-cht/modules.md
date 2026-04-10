# 模組詳細解析

本文件逐一解析專案中每個目錄與檔案的職責、公開介面、核心邏輯與設計考量。

---

## `agent/` — AI Agent 核心

> 此目錄設計為零 Chrome 依賴（除了 `@/shared/logger`），可獨立抽取為函式庫。

### `agent/types.ts` — 型別定義

定義 Agent 系統的所有核心介面：

```typescript
// 工具系統
ToolParameterDef     // 工具參數定義（type, description, enum）
ToolDefinition       // 工具完整定義（name, description, parameters）
ToolCall             // 模型發出的工具呼叫（name, arguments）
ToolResponse         // 工具執行結果（name, result）
ToolExecutor         // 工具執行器介面（execute 方法）

// 模型抽象
GenerateOptions      // 生成選項（maxTokens, onChunk, onThinkingChunk, imageDataUrl）
ModelBackend         // 模型後端介面（generate, countTokens, contextLimit, isLoaded）

// 對話管理
ConversationMessage  // 對話訊息（role, content, toolCalls, toolResponses）
AgentLoopOptions     // Agent 迴圈設定（model, tools, executor, callbacks...）
AgentRunResult       // 執行結果（response, toolCallCount, iterations）
```

**設計重點**：`ModelBackend` 是模型的抽象介面，使 Agent 核心不依賴具體的推論實作。任何實作此介面的後端（WebGPU、WebLLM、遠端 API）都可接入。

### `agent/agent-loop.ts` — Agent 迭代迴圈

**類別**：`AgentLoop`

**核心方法**：`run(userMessage: string): Promise<AgentRunResult>`

**迭代流程**：

```
使用者訊息 → 建構 prompt
              ↓
         模型生成回應 ──→ 無工具呼叫 → 回傳最終回應
              ↓
         偵測工具呼叫
              ↓
         執行工具（透過 executor）
              ↓
         處理截圖（多模態）
              ↓
         記錄到歷史
              ↓
         重建 prompt（附加工具結果）
              ↓
         下一次迭代 ← ─ ─ ─ ─ ┘
```

**截斷工具呼叫恢復**（重要機制）：

當模型輸出包含 `<|tool_call>` 但缺少結尾 `<tool_call|>` 時，表示輸出被 `maxTokens` 截斷：

1. **Case 1 — 還有空間**：計算剩餘 token 預算，用 `fullPrompt + output` 繼續生成
2. **Case 2 — Context 已滿**：剝離思考區塊（`<|channel>thought...`）釋放空間後重試
3. **Case 3 — 完全無法恢復**：記錄警告並放棄

**多模態截圖處理**：

工具回傳含 `screenshot` data URL 時：
1. 將 data URL 暫存為 `pendingImageDataUrl`
2. 將工具結果替換為 `{ screenshot: 'captured' }`（避免在 prompt 中塞入完整 base64）
3. 下一次迭代時，在 prompt 末尾附加圖片 user turn：
   ```
   <turn|>\n<|turn>user\nHere is the screenshot:\n<|image|><turn|>\n<|turn>model
   ```
4. 圖片透過 `@huggingface/transformers` 的多模態處理器傳入

**其他方法**：
- `abort()` — 設定中止旗標，迴圈下一次迭代會提前結束
- `updateOptions()` — 動態更新 `enableThinking` 和 `maxIterations`
- `clearHistory()` — 清除對話歷史
- `getHistory()` — 回傳歷史副本

**常數**：
- `DEFAULT_MAX_ITERATIONS = 10`
- `DEFAULT_MAX_TOKENS = 1024`（每次生成）
- `MIN_OUTPUT_BUDGET = 256`（截斷恢復最低預算）

### `agent/prompt-builder.ts` — Prompt 建構

使用 Gemma 4 的專屬 token 格式建構 prompt。

**格式說明**：

```
<|turn>system
<|think|>                                    ← 啟用思考模式時加入
系統 prompt
<|tool>declaration:tool_name{...}<tool|>     ← 工具宣告
<turn|>

<|turn>user
使用者訊息
<turn|>

<|turn>model
<|tool_call>call:tool_name{key:<|"|>value<|"|>}<tool_call|>
<|tool_response>response:tool_name{key:<|"|>value<|"|>}<tool_response|>

<|turn>model                                 ← prompt 結尾，引導模型回應
```

**函式**：
- `buildPrompt(systemPrompt, tools, history, enableThinking)` — 從頭建構完整 prompt
- `appendToolCallAndResponse(currentPrompt, calls, responses)` — 追加工具呼叫與結果（增量式）

**參數序列化規則**：
- 字串值使用 `<|"|>` token 包裹：`key:<|"|>value<|"|>`
- 非字串值直接轉換：`key:123`、`key:true`

### `agent/tool-parser.ts` — 模型輸出解析

從模型的原始輸出文字中解析結構化資料。

**函式**：

| 函式 | 功能 |
|------|------|
| `parseToolCalls(text)` | 用正規表達式解析所有 `<\|tool_call>...<tool_call\|>` 區塊，回傳 `ToolCall[]` |
| `hasToolCalls(text)` | 快速檢查文字中是否包含 `<\|tool_call>` |
| `extractThinking(text)` | 提取 `<\|channel>thought\n...<channel\|>` 思考區塊 |
| `extractFinalResponse(text)` | 清理所有特殊 token，回傳乾淨的回應文字 |

**值型別轉換**（`castValue`）：字串 `"true"` → `true`、`"123"` → `123`、`"3.14"` → `3.14`

**正規表達式**：
- 工具呼叫：`/<\|tool_call>call:(\w+)\{(.*?)\}<tool_call\|>/gs`
- 參數：`/(\w+):(?:<\|"\|>(.*?)<\|"\|>|([^,}]*))/g`

### `agent/index.ts` — 模組匯出

重新匯出所有類別、函式與型別，作為 `agent/` 的統一進入點。

---

## `shared/` — 跨層共用模組

### `shared/messages.ts` — Chrome 訊息型別

定義擴充功能內所有訊息的 TypeScript 型別，以 discriminated union 模式組織：

**Content Script → Service Worker：**

| 型別 | `type` 欄位 | 資料 |
|------|------------|------|
| `ChatSendMessage` | `chat:send` | `text`, `settings?`, `pageContext?` |
| `ChatOpenMessage` | `chat:open` | （無） |
| `ChatStopMessage` | `chat:stop` | （無） |
| `SettingsUpdateMessage` | `settings:update` | `settings: ChatSettings` |
| `ContextClearMessage` | `context:clear` | （無） |
| `ToolResultMessage` | `tool:result` | `requestId`, `result` |
| `ModelSwitchMessage` | `model:switch` | `modelId: ModelId` |

**Service Worker → Content Script：**

| 型別 | `type` 欄位 | 資料 |
|------|------------|------|
| `AgentResponseMessage` | `agent:response` | `text` |
| `AgentChunkMessage` | `agent:chunk` | `text` |
| `AgentToolCallMessage` | `agent:tool_call` | `requestId`, `call: ToolCall` |
| `ModelStatusMessage` | `model:status` | `status`, `modelId?`, `progress?`, `error?` |
| `GPUWarningMessage` | `gpu:warning` | `text` |

**Service Worker ↔ Offscreen Document：**

| 型別 | `type` 欄位 | 資料 |
|------|------------|------|
| `AgentRunMessage` | `agent:run` | `tabId`, `userMessage`, `settings?`, `pageContext?` |
| `ModelLoadMessage` | `model:load` | `modelId?` |
| `OffscreenToolExecuteMessage` | `tool:execute` | `tabId`, `requestId`, `call` |
| `OffscreenAgentResponseMessage` | `agent:response` | `tabId`, `text` |
| `OffscreenAgentChunkMessage` | `agent:chunk` | `tabId`, `text` |
| `OffscreenModelStatusMessage` | `model:status` | `status`, `modelId?`, `progress?`, `error?` |

### `shared/models.ts` — 模型設定

```typescript
type ModelId = 'gemma-4-e2b' | 'gemma-4-e4b'

interface ModelConfig {
  id: ModelId
  hfModelId: string      // HuggingFace 模型 repo ID
  label: string          // UI 顯示名稱
  downloadSize: string   // 估計下載大小
  contextLimit: number   // Context window 上限（token 數）
}
```

預設模型：`gemma-4-e2b`（較小、載入較快）

### `shared/tool-definitions.ts` — 工具定義

定義 6 個工具的完整 JSON Schema，供 Agent 在 prompt 中宣告給模型：

| 工具名稱 | 必要參數 | 選用參數 |
|----------|---------|---------|
| `read_page_content` | — | `selector`（CSS 選擇器）、`format`（text/html） |
| `take_screenshot` | — | — |
| `click_element` | `selector` | — |
| `type_text` | `selector`, `text` | — |
| `scroll_page` | `direction`（up/down） | `amount`（預設 500px） |
| `run_javascript` | `code` | — |

### `shared/logger.ts` — 條件式日誌

```typescript
const IS_DEV = import.meta.env.DEV  // WXT/Vite 在 build 時注入

log.info(...)   // 僅開發模式
log.warn(...)   // 僅開發模式
log.debug(...)  // 僅開發模式
log.error(...)  // 永遠輸出
```

所有日誌帶 `[Gemma Gem]` 前綴。

---

## `entrypoints/` — WXT 進入點

### `entrypoints/background.ts` — Service Worker 進入點

```typescript
export default defineBackground(() => {
  setupMessageRouter()
  ensureOffscreenDocument()  // 預先建立，讓模型馬上開始載入
})
```

使用 WXT 的 `defineBackground()` 巨集，自動處理 manifest 註冊。

### `entrypoints/content.ts` — Content Script 進入點

**匹配規則**：`<all_urls>`（注入所有頁面）

**初始化流程**：
1. 檢查當前站台是否被停用
2. 從 storage 讀取已選模型
3. 建立 `ChatOverlay` 實例（含所有回呼）
4. 建立並注入寶石圖示
5. 將聊天覆蓋層掛載到 `document.body`
6. 監聽 `browser.runtime.onMessage` 處理各類回應

**頁面快照**：每次送出訊息時擷取當前頁面的 title + URL + body text（上限 8000 字元），附加到訊息中讓模型無需額外工具呼叫即可理解頁面。

**Chunk 分類處理**：
- 前綴 `[Tool]` → 顯示為工具呼叫訊息
- 前綴 `[Thinking]` → 串流到思考區塊
- 其他非空文字 → 串流到回應氣泡

### `entrypoints/offscreen/` — Offscreen Document

**`index.html`**：最小化的 HTML，載入 `main.ts`

**`main.ts`**：核心初始化與訊息處理

**初始化**：
1. 建立 `GemmaModelHost`，傳入狀態回呼（向 SW 報告載入進度）
2. 設定 `chrome.runtime.onMessage` 監聽器

**訊息處理**：

| 訊息 | 處理 |
|------|------|
| `model:load` | 檢查 GPU 相容性 → 載入模型 |
| `model:switch` | 清除 Agent 歷史 → 卸載舊模型 → 載入新模型 |
| `agent:run` | 檢查模型就緒 → 建立/複用 Agent → 執行 `run()` |
| `settings:update` | 更新 Agent 的 `enableThinking` 和 `maxIterations` |
| `chat:stop` | 中止模型生成 + Agent 迴圈 |
| `context:clear` | 清除 Agent 對話歷史 |
| `tool:result` | 解析 requestId，resolve 對應的 Promise |
| `webgpu:diagnose` | （除錯用）執行 WebGPU 診斷 |

**系統 Prompt 建構**（`buildSystemPrompt`）：

```
date: Thursday, April 10, 2026
time: 09:30 AM
location: Taiwan

You are Gemma Gem, a browser assistant running inside a Chrome extension.
Your tools are connected to the page the user is chatting from...

--- PAGE SNAPSHOT ---
url: https://example.com
title: Example Page
（頁面文字內容...）
```

**工具執行器**（`createToolExecutor`）：
- 為每個工具呼叫產生唯一 `requestId`（`tool_1`, `tool_2`...）
- 建立 Promise 並存入 `pendingToolResults` Map
- 傳送 `tool:execute` 訊息給 SW
- 等待對應的 `tool:result` 回傳（或 120 秒超時）

---

## `background/` — Service Worker 邏輯

### `background/message-router.ts` — 訊息路由器

單一 `chrome.runtime.onMessage` 監聽器處理所有訊息：

**路由規則**：

| 訊息 | 動作 |
|------|------|
| `chat:send` | 確保 Offscreen → 轉發為 `agent:run`（附加 `tabId`） |
| `chat:open` | 確保 Offscreen → 讀取 storage 中的模型 → 傳送 `model:load` |
| `settings:update` | 直接轉發到 Offscreen |
| `chat:stop` | 直接轉發到 Offscreen |
| `context:clear` | 直接轉發到 Offscreen |
| `model:switch` | 寫入 storage → 確保 Offscreen → 轉發 |
| `tool:result` | 直接轉發到 Offscreen |
| `tool:execute` | 根據工具名稱分派（見下方） |
| `agent:response` | 轉發到對應 tab |
| `agent:chunk` | 轉發到對應 tab |
| `model:status` | 轉發到當前活躍 tab |
| `gpu:warning` | 轉發到當前活躍 tab |

**工具分派**（`tool:execute`）：
- `take_screenshot` → `chrome.tabs.captureVisibleTab({ format: 'png' })`
- `run_javascript` → `chrome.scripting.executeScript({ world: 'MAIN' })`
- 其他工具 → `sendToTab(tabId, { type: 'agent:tool_call', ... })`

### `background/offscreen-manager.ts` — Offscreen Document 管理

```typescript
export async function ensureOffscreenDocument(): Promise<void>
```

- 先查詢是否已存在 Offscreen Document（`chrome.runtime.getContexts`）
- 使用 `creating` Promise 防止重複建立
- 建立失敗時重設旗標，允許後續重試

---

## `content/` — Content Script 邏輯

### `content/chat-overlay.ts` — 聊天覆蓋層

**類別**：`ChatOverlay`

**UI 結構**：

```
Shadow DOM (closed)
└── .chat-container (380×500px, fixed bottom-right)
    ├── .chat-header（標題 + 狀態 + 齒輪 + 最小化）
    ├── .settings-panel（可展開：模型選擇、思考開關、迭代上限、停用按鈕）
    ├── .chat-statusbar（模型標籤、思考狀態、迭代數 + 清除按鈕）
    ├── .chat-messages（訊息列表，自動捲動到底部）
    └── .chat-input-area（textarea + 送出/停止按鈕）
```

**設計亮點**：
- 使用 **closed Shadow DOM** 完全隔離樣式
- 深色主題（`#0f0f19` 背景，紫色系邊框 `#8b5cf6`）
- 5 種訊息類型各有不同樣式：user（紫色）、agent（深色）、tool（綠色半透明）、thinking（青色半透明）、stopped（紅色）
- 思考區塊預設摺疊帶漸層遮罩，hover 時提升不透明度，點擊展開
- 串流時增量 markdown 渲染（在每個 `\n` 處觸發 `marked.parse`）
- 輸入框阻止鍵盤事件冒泡，避免與頁面快捷鍵衝突

**公開方法**：

| 方法 | 功能 |
|------|------|
| `toggle()` / `hide()` | 切換/隱藏聊天視窗 |
| `addMessage(text, type)` | 新增完整訊息 |
| `appendStream(text)` | 串流追加回應文字（增量 MD 渲染） |
| `finalizeStream(fullText)` | 串流結束，以完整文字重新渲染 |
| `appendThinkingStream(text)` | 串流追加思考文字 |
| `finalizeThinkingStream()` | 思考串流結束，渲染 markdown |
| `showTyping()` / `hideTyping()` | 顯示/隱藏打字指示器（三點動畫） |
| `updateStatus(status)` | 更新標題列狀態文字 |
| `setInputEnabled(enabled)` | 啟用/停用輸入 |
| `setGenerating(generating)` | 切換送出/停止按鈕 |
| `setSelectedModel(modelId)` | 更新模型下拉選單與狀態列標籤 |
| `setModelSwitchEnabled(enabled)` | 啟用/停用模型切換下拉選單 |

### `content/gem-icon.ts` — 寶石圖示

**功能**：
- 建立右下角浮動寶石圖示（36×36px 圓形容器）
- 內含 SVG 寶石圖形（漸層紫色多面體）
- 環繞進度環（SVG `stroke-dasharray` 動畫）
- 停用狀態使用灰色圖示 + 紅色斜線
- Hover 效果：放大 1.1 倍 + 增強陰影

**匯出函式**：

| 函式 | 功能 |
|------|------|
| `createGemIcon(onClick)` | 建立並回傳圖示元素 |
| `setGemDisabled(disabled)` | 切換啟用/停用外觀 |
| `updateGemProgress(progress)` | 更新進度環（0-100 顯示，-1 或 ≥100 隱藏） |

### `content/tool-executors.ts` — DOM 工具執行

**函式**：`executeContentTool(call: ToolCall): ToolResponse | null`

在 Content Script 的 isolated world 中同步執行 DOM 操作工具：

| 工具 | 實作 |
|------|------|
| `read_page_content` | `document.querySelector(selector).innerText/innerHTML`，上限 64000 字元 |
| `click_element` | `element.click()`，回傳被點擊元素的 tag 與文字 |
| `type_text` | 設定 `element.value` + 觸發 `input` 和 `change` 事件 |
| `scroll_page` | `window.scrollBy({ behavior: 'smooth' })` |

---

## `offscreen/` — Offscreen Document 邏輯

### `offscreen/model-host.ts` — 模型推論主機

**類別**：`GemmaModelHost`（實作 `ModelBackend` 介面）

**依賴**：
- `Gemma4ForConditionalGeneration` — 模型類別
- `AutoProcessor` — Tokenizer + 多模態處理器
- `TextStreamer` — Token 串流
- `load_image` — 圖片載入（用於截圖多模態）

**ONNX Runtime 設定**：
```typescript
env.backends.onnx.wasm.wasmPaths = chrome.runtime.getURL('ort/')
```
強制從擴充功能本地載入 WASM，不走 CDN。

**模型載入**（`load(modelId)`）：
1. 若已載入相同模型 → 直接回報 ready
2. 若已載入不同模型 → 先 `unload()`（dispose + reset）
3. 防重入：`loading` 旗標
4. 並行載入模型與處理器（`Promise.all`）
5. 下載進度透過 `progress_callback` 彙總所有檔案的加權百分比

**文字生成**（`generate(prompt, options)`）：
1. **Tokenization**：純文字用 `processor.tokenizer()`，有圖片用 `processor(prompt, image, null)`
2. **建立 TextStreamer**：
   - `skip_prompt: true` — 不回傳 prompt 部分
   - `skip_special_tokens: false` — 保留特殊 token（供解析工具呼叫）
   - 串流回呼中追蹤思考區塊（`<|channel>...<channel|>`）和工具呼叫區塊（`<|tool_call>...<tool_call|>`）
   - 非特殊 token 的乾淨文字透過 `onChunk` 回傳
3. **呼叫 `model.generate()`**：
   - `do_sample: false` — 使用 greedy decoding
   - 支援 `AbortController` 中止

**Token 計數**（`countTokens(text)`）：
```typescript
const { input_ids } = this.processor.tokenizer(text, { add_special_tokens: false })
return input_ids.size
```

**特殊 Token 清理**：維護一組已知特殊 token（`<eos>`、`<|turn>`、`<|tool_call>` 等），在串流時過濾掉。
