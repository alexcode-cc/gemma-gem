# 開發指南與後續方向

## 環境設定

### 前置條件

- **Node.js** 18+
- **pnpm**（專案強制要求，禁用 npm / yarn）
- **Chrome** 支援 WebGPU 的版本（Chrome 113+）
- **GPU** 支援 WebGPU 與 `shader-f16`

### 首次設定

```bash
pnpm install        # 安裝依賴，postinstall 自動執行 wxt prepare
pnpm build          # 開發建置
```

載入擴充功能：
1. 開啟 `chrome://extensions`
2. 啟用「開發人員模式」
3. 點選「載入未封裝項目」
4. 選擇 `.output/chrome-mv3-dev/` 目錄

### 建置指令

| 指令 | 說明 | 輸出 |
|------|------|------|
| `pnpm dev` | 開發模式（HMR 熱重載） | 即時更新 |
| `pnpm dev:firefox` | Firefox 開發模式 | 即時更新 |
| `pnpm build` | 開發建置（`--mode development`） | `.output/chrome-mv3-dev/` |
| `pnpm build:prod` | 正式建置 | `.output/chrome-mv3/` |
| `pnpm build:firefox` | Firefox 建置 | `.output/firefox-mv3/` |
| `pnpm compile` | 型別檢查（`tsc --noEmit`） | 無輸出檔 |
| `pnpm zip` | 打包 Chrome 擴充 zip | `.output/` |

### 開發 vs 正式建置差異

| 特性 | 開發建置 | 正式建置 |
|------|---------|---------|
| 擴充名稱 | "Gemma Gem [dev]" | "Gemma Gem" |
| 日誌等級 | info / warn / debug / error | 僅 error |
| Source map | 有 | 有（`wxt.config.ts` 設定） |
| Minify | 無（`minify: false`） | 無（設定覆蓋） |

注意：`wxt.config.ts` 目前 `minify: false` 是硬編碼的，正式建置也不會壓縮。如需正式壓縮，需修改此設定。

---

## 除錯技巧

所有日誌帶 `[Gemma Gem]` 前綴，可在 Console 中過濾。

### 查看日誌的位置

| 元件 | 查看方式 |
|------|---------|
| Service Worker | `chrome://extensions` → Gemma Gem → 「檢視 service worker」 |
| Offscreen Document | `chrome://extensions` → Gemma Gem → 「檢視 offscreen.html」 |
| Content Script | 在任何頁面開啟 DevTools → Console |
| 所有擴充頁面 | `chrome://inspect#other` 列出所有可檢視的擴充環境 |

### 最有用的日誌

**Offscreen Document**（推薦優先查看）：
- 模型載入進度與錯誤
- Prompt 建構內容（`log.debug('Prompt tail:', ...)`）
- 原始模型輸出（`log.debug('Raw model output:', ...)`）
- Token 計數
- 工具執行時序

**Service Worker**：
- 訊息路由軌跡
- 截圖與 JS 執行結果

### WebGPU 診斷

在 Offscreen Document 的 Console 中手動觸發：
```javascript
chrome.runtime.sendMessage({ type: 'webgpu:diagnose' })
```

這會檢查 `navigator.gpu` 是否存在、adapter 資訊、device 建立是否成功。

---

## 程式碼慣例

### 路徑別名

`@/` 指向專案根目錄（WXT 慣例），例如：
```typescript
import { log } from '@/shared/logger'
import type { Message } from '@/shared/messages'
```

### 型別優先

- 所有訊息型別使用 discriminated union（`shared/messages.ts`）
- 核心介面定義在 `agent/types.ts`
- `satisfies Message` 用於發送訊息時進行型別檢查

### Shadow DOM

Content Script 的 UI 使用 `closed` Shadow DOM 隔離：
- 樣式不會洩漏到頁面
- 頁面樣式不會影響 UI
- 所有 CSS 以字串形式內嵌在 `chat-overlay.ts`

### 事件處理

- 所有 `sendMessage` 包裹 `.catch(() => {})` 避免未連接錯誤
- Content Script 中的輸入框阻止鍵盤事件冒泡（`stopPropagation`）
- 錯誤時顯示「Extension reloaded — refresh the page」提示

### 日誌

- `log.info/warn/debug` 僅在開發模式輸出
- `log.error` 永遠輸出
- 前綴 `[Gemma Gem]`

---

## Gemma 4 Prompt 格式

### Token 語法

此專案使用 Gemma 4 的原生 token 格式（非 ChatML），核心 token：

| Token | 用途 |
|-------|------|
| `<\|turn>role` | 開啟對話 turn（system / user / model） |
| `<turn\|>` | 關閉對話 turn |
| `<\|think\|>` | 放在 system turn 中啟用思考模式 |
| `<\|channel>thought` | 思考區塊開始 |
| `<channel\|>` | 思考區塊結束 |
| `<\|tool>declaration:name{...}<tool\|>` | 工具宣告 |
| `<\|tool_call>call:name{...}<tool_call\|>` | 工具呼叫 |
| `<\|tool_response>response:name{...}<tool_response\|>` | 工具回應 |
| `<\|"\|>` | 字串值包裹符 |
| `<\|image\|>` | 圖片佔位符（多模態） |

### Prompt 結構範例

```
<|turn>system
<|think|>
date: Friday, April 10, 2026
time: 09:30 AM
location: Taiwan

You are Gemma Gem, a browser assistant...

--- PAGE SNAPSHOT ---
url: https://example.com
title: Example
（頁面文字...）

<|tool>declaration:read_page_content{"description":"Read the text or HTML content...","parameters":{"type":"object","properties":{"selector":{"type":"string",...},...}}}<tool|>
<|tool>declaration:take_screenshot{"description":"Capture a screenshot..."}<tool|>
...
<turn|>

<|turn>user
請幫我閱讀這個頁面的標題
<turn|>

<|turn>model
<|channel>thought
使用者想知道頁面標題，我可以直接從 PAGE SNAPSHOT 中回答...
<channel|>
這個頁面的標題是「Example」。
<turn|>

<|turn>user
點擊登入按鈕
<turn|>

<|turn>model
<|tool_call>call:click_element{selector:<|"|>#login-btn<|"|>}<tool_call|>
<|tool_response>response:click_element{clicked:<|"|>button: Sign In<|"|>}<tool_response|>
我已經點擊了登入按鈕。
<turn|>

<|turn>model
```

---

## 新增工具指南

若要新增一個瀏覽器工具，需修改以下位置：

### 1. 定義工具 Schema

在 `shared/tool-definitions.ts` 新增工具定義：

```typescript
{
  name: 'my_new_tool',
  description: '工具描述（模型會看到這段）',
  parameters: {
    type: 'object',
    properties: {
      param1: { type: 'string', description: '參數說明' },
    },
    required: ['param1'],
  },
}
```

### 2. 實作工具執行

根據工具需要的執行環境：

**Content Script DOM 工具**（`content/tool-executors.ts`）：
```typescript
function myNewTool(args: Record<string, unknown>): ToolResponse {
  // DOM 操作
  return { name: 'my_new_tool', result: { /* ... */ } }
}

// 在 executeContentTool 的 switch 中新增 case
case 'my_new_tool': return myNewTool(call.arguments)
```

**Service Worker 特權工具**（`background/message-router.ts`）：
```typescript
// 在 tool:execute 的 handler 中新增判斷
if (call.name === 'my_new_tool') {
  // 使用 chrome.* API
  sendToRuntime({ type: 'tool:result', requestId, result: { /* ... */ } })
  return
}
```

### 3. 測試

1. `pnpm build` 建置
2. 在 `chrome://extensions` 重新載入擴充功能
3. 在 Offscreen Document 的 Console 觀察工具呼叫日誌
4. 確認工具結果正確回傳到 Agent

---

## 新增模型指南

在 `shared/models.ts` 新增模型設定：

```typescript
export type ModelId = 'gemma-4-e2b' | 'gemma-4-e4b' | 'new-model-id'

export const MODELS: Record<ModelId, ModelConfig> = {
  // 現有模型...
  'new-model-id': {
    id: 'new-model-id',
    hfModelId: 'onnx-community/new-model-ONNX',
    label: 'New Model',
    downloadSize: '~2GB',
    contextLimit: 128_000,
  },
}
```

注意：目前 `model-host.ts` 硬編碼使用 `Gemma4ForConditionalGeneration`。若新增非 Gemma 4 架構的模型，需要修改模型載入邏輯。

---

## 目前限制與已知問題

### 架構限制

1. **單 tab Agent**：目前同一時間只有一個 tab 可以執行 Agent（`currentAgent` / `currentTabId`）。切換 tab 會建立新的 Agent 實例，舊 tab 的對話歷史仍保留但不再活躍。

2. **對話歷史不持久化**：對話歷史僅存於記憶體中，擴充功能重啟或 Offscreen Document 被回收後即遺失。

3. **Offscreen Document 生命週期**：Chrome 可能在空閒時回收 Offscreen Document，導致模型需要重新載入。

4. **工具呼叫超時**：固定 120 秒超時，對某些長時間運行的 JS 可能不夠。

5. **Content Script 隔離**：DOM 工具在 isolated world 執行，無法存取頁面的 JS 變數（需使用 `run_javascript` 工具）。

### 效能考量

1. **模型載入時間**：首次下載 E2B ~500MB / E4B ~1.5GB，之後走快取。載入到 GPU 仍需幾秒。
2. **WebGPU 記憶體**：q4f16 量化的 E4B 模型可能佔用 ~1.5GB GPU 記憶體。
3. **Token 串流延遲**：取決於 GPU 效能，一般消費級 GPU 約 10-30 tokens/s。
4. **頁面快照大小**：限制 8000 字元，大頁面會被截斷。

---

## 後續開發方向建議

### 功能增強

1. **對話歷史持久化**
   - 使用 `chrome.storage.local` 或 IndexedDB 儲存對話
   - 每 tab/site 獨立歷史
   - 實作歷史上限與清理機制

2. **多 tab 並行 Agent**
   - 將 `currentAgent` 改為 `Map<number, AgentLoop>`
   - 每個 tab 維護獨立的 Agent 實例

3. **更多瀏覽器工具**
   - `navigate_to(url)` — 頁面導航
   - `extract_links()` — 提取頁面所有連結
   - `fill_form(selector, data)` — 批量填寫表單
   - `wait_for_element(selector, timeout)` — 等待元素出現
   - `get_element_attributes(selector)` — 讀取元素屬性

4. **多模態增強**
   - 視覺問答（截圖 + 提問）
   - 元素視覺定位（座標 + 截圖標註）

5. **Prompt 快取**
   - 快取 system prompt + tool declarations 的 token，避免每次重新編碼

### 品質改善

6. **自動化測試**
   - Agent 核心（`agent/`）的單元測試（mock `ModelBackend`）
   - 工具解析器的測試（已知 prompt 格式的邊界案例）
   - 訊息路由的整合測試

7. **錯誤處理強化**
   - Offscreen Document 被回收時自動重建
   - 模型載入失敗的重試機制
   - 網路斷線時的優雅降級

8. **UI/UX 改進**
   - 聊天視窗可調整大小
   - 對話匯出功能
   - 自訂主題（亮色/暗色）
   - 鍵盤快捷鍵（如 `Ctrl+Shift+G` 開啟聊天）
   - i18n 國際化

### 架構優化

9. **Agent 核心函式庫化**
   - 消除對 `@/shared/logger` 的依賴（改用可注入的 logger 介面）
   - 發佈為獨立 npm 套件

10. **模型後端抽象**
    - 支援遠端 API 後端（OpenAI / Gemini API fallback）
    - 支援其他本地推論框架（WebLLM / MediaPipe）

11. **建置優化**
    - 正式建置啟用 minify
    - 分析 bundle 大小，移除未使用的 ONNX Runtime 功能

---

## 檔案修改速查

| 需求 | 修改檔案 |
|------|---------|
| 新增工具 | `shared/tool-definitions.ts` + `content/tool-executors.ts` 或 `background/message-router.ts` |
| 新增模型 | `shared/models.ts` + 可能需改 `offscreen/model-host.ts` |
| 修改 prompt | `entrypoints/offscreen/main.ts`（`buildSystemPrompt`）+ `agent/prompt-builder.ts` |
| 修改 UI | `content/chat-overlay.ts`（含 CSS） |
| 修改圖示 | `content/gem-icon.ts` |
| 新增訊息型別 | `shared/messages.ts` + `background/message-router.ts` + 相關進入點 |
| 修改建置設定 | `wxt.config.ts` |
| 修改模型推論 | `offscreen/model-host.ts` |
| 修改 Agent 行為 | `agent/agent-loop.ts` |
| 修改工具解析 | `agent/tool-parser.ts` |
