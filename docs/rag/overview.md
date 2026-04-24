---
tags:
  - RAG
  - LLM
  - 架構
---

# RAG 系統架構總覽

> **一句話定義**：RAG（Retrieval-Augmented Generation）是將外部知識檢索與 LLM 生成結合的架構，讓模型能回答訓練資料以外的問題。

---

## 核心概念

- **問題**：LLM 的知識有截止日期，且無法存取私有資料
- **解法**：查詢時先從知識庫檢索相關文件，再把文件塞進 Prompt 讓 LLM 回答
- **效果**：準確性提升、幻覺減少、知識可即時更新

---

## 標準 RAG 架構

```mermaid
flowchart LR
    A[使用者問題] --> B[Embedding 模型]
    B --> C[向量搜尋]
    C --> D[(向量資料庫)]
    D --> E[取回相關文件]
    E --> F[組合 Prompt]
    A --> F
    F --> G[LLM]
    G --> H[最終回答]
```

---

## 建置流程

### Phase 1：索引（離線）

```
原始文件（PDF/Word/網頁）
    ↓ 文件解析
    ↓ Chunking（切段）
    ↓ Embedding（向量化）
    ↓ 存入向量資料庫
```

### Phase 2：查詢（即時）

```
使用者問題
    ↓ Embedding
    ↓ 向量相似度搜尋
    ↓ 取回 Top-K 文件
    ↓ 組合 Prompt
    ↓ LLM 生成回答
```

---

## 進階變體

| 類型 | 說明 | 適用場景 |
|------|------|----------|
| **Naive RAG** | 基本版，直接搜尋 + 生成 | 快速 POC |
| **Advanced RAG** | 加入 Query Rewriting、Re-ranking | 準確度要求高 |
| **Modular RAG** | 模組化，可替換各組件 | 生產環境 |
| **Graph RAG** | 知識圖譜 + 向量搜尋 | 複雜關係推理 |
| **Agentic RAG** | Agent 控制多輪搜尋策略 | 複雜問答 |

---

## 關鍵決策點

!!! tip "選型建議"
    - **Chunking 策略** → 見 [Chunking 策略](chunking.md)
    - **Embedding 模型** → 見 [Embedding 選型](embedding.md)
    - **向量資料庫** → 見 [向量資料庫比較](vectordb.md)

---

## 常見問題與解法

| 問題 | 原因 | 解法 |
|------|------|------|
| 回答不準確 | Chunk 太大或太小 | 調整 Chunk Size |
| 找不到相關文件 | Embedding 品質差 | 換更好的 Embedding 模型 |
| 回答過時 | 知識庫未更新 | 建立自動更新 Pipeline |
| 延遲太高 | 向量搜尋慢 | 加 Cache、換向量DB |

---

## 參考資源

- [LangChain RAG 文件](https://python.langchain.com/docs/use_cases/question_answering/)
- [LlamaIndex 官方教學](https://docs.llamaindex.ai/)
- 論文：[RAG for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
