---
tags:
  - Agent
  - LLM
  - ReAct
---

# AI Agent 概論

> **一句話定義**：AI Agent 是能自主規劃、使用工具、執行多步驟任務的 LLM 應用，不只回答問題，還能採取行動。

---

## LLM vs Agent 的差異

| | 一般 LLM | AI Agent |
|--|---------|---------|
| 輸入/輸出 | 問題 → 回答 | 目標 → 行動序列 |
| 工具使用 | ❌ | ✅（搜尋、API、程式執行）|
| 多輪規劃 | ❌ | ✅ |
| 自我修正 | ❌ | ✅ |
| 記憶 | 僅限上下文 | 可持久化 |

---

## Agent 核心架構

```mermaid
flowchart TD
    A[使用者目標] --> B[規劃 Planning]
    B --> C{需要工具？}
    C -->|Yes| D[選擇工具 Tool Selection]
    D --> E[執行工具 Tool Execution]
    E --> F[觀察結果 Observation]
    F --> G{任務完成？}
    G -->|No| B
    G -->|Yes| H[最終回覆]
    C -->|No| H
```

---

## ReAct 框架

**Reasoning + Acting** 交互進行：

```
Thought: 我需要查詢今天的股價
Action: search("台積電 今日股價")
Observation: 台積電今日收盤 980 元
Thought: 已取得資料，可以回答了
Action: finish("台積電今日收盤價為 980 元")
```

---

## 常見 Agent 類型

| 類型 | 說明 | 工具範例 |
|------|------|----------|
| **Research Agent** | 自動搜尋、整理資料 | Web Search、PDF Reader |
| **Coding Agent** | 寫程式、Debug、執行 | Code Interpreter |
| **Customer Service Agent** | 查訂單、回問題、轉人工 | CRM API、知識庫 |
| **Data Analysis Agent** | 分析數據、產圖表 | SQL、Python |
| **Orchestrator Agent** | 協調其他 Sub-Agent | 呼叫其他 Agent |

---

## Multi-Agent 架構

```mermaid
flowchart TD
    U[使用者] --> O[Orchestrator Agent]
    O --> R[Research Agent]
    O --> C[Coding Agent]
    O --> D[Data Agent]
    R --> O
    C --> O
    D --> O
    O --> U
```

!!! info "適用場景"
    任務複雜到單一 Agent 難以處理，或需要不同專業能力分工時使用。

---

## 選型建議

| 需求 | 建議框架 |
|------|----------|
| 快速 POC | LangChain Agents |
| 生產穩定性 | LangGraph |
| 複雜 Multi-Agent | AutoGen / CrewAI |
| 完整控制 | 自建（OpenAI Function Calling）|

---

## 常見踩坑

- ⚠️ **無限迴圈**：設定最大步驟數限制
- ⚠️ **工具呼叫失敗**：加入錯誤處理與 Fallback
- ⚠️ **成本爆炸**：每個 Action 都消耗 Token，需監控
- ⚠️ **幻覺工具呼叫**：LLM 可能呼叫不存在的工具

---

## 延伸閱讀

- [ReAct 框架](react.md)
- [Multi-Agent 架構設計](multi-agent.md)
- 論文：[ReAct: Synergizing Reasoning and Acting in LLMs](https://arxiv.org/abs/2210.03629)
