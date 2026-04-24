---
tags:
  - 模型
  - LLM
  - 選型
---

# LLM 模型比較

> 主流模型特性比較，幫助快速選型。

---

## 主流模型一覽（2025）

| 模型 | 廠商 | 強項 | 弱項 | 適合場景 |
|------|------|------|------|----------|
| **GPT-4o** | OpenAI | 平衡、工具呼叫強 | 成本較高 | 通用、Agent |
| **Claude 3.5 Sonnet** | Anthropic | 長文、推理、安全 | 圖像稍弱 | 文件分析、RAG |
| **Gemini 1.5 Pro** | Google | 超長 Context（1M）| 中文稍弱 | 超長文件 |
| **Llama 3.1 70B** | Meta | 開源、可自部署 | 需算力 | 私有部署 |
| **Mistral Large** | Mistral | 歐洲資料合規 | 生態較小 | 歐洲客戶 |
| **Qwen 2.5** | Alibaba | 中文最強 | 英文稍弱 | 中文場景 |

---

## 選型決策樹

```mermaid
flowchart TD
    A[開始選型] --> B{資料能上雲？}
    B -->|No| C[自部署]
    B -->|Yes| D{主要語言？}
    C --> C1[Llama 3.1 / Qwen 2.5]
    D -->|中文為主| E[Qwen 2.5 / GPT-4o]
    D -->|英文為主| F{任務類型？}
    F -->|長文件分析| G[Claude 3.5 / Gemini 1.5 Pro]
    F -->|Agent/工具| H[GPT-4o / Claude 3.5]
    F -->|成本優先| I[GPT-4o mini / Claude Haiku]
```

---

## Context Window 比較

| 模型 | Context Window | 適合文件大小 |
|------|---------------|-------------|
| Gemini 1.5 Pro | 1,000,000 tokens | ~750 萬字 |
| Claude 3.5 | 200,000 tokens | ~15 萬字 |
| GPT-4o | 128,000 tokens | ~10 萬字 |
| Llama 3.1 70B | 128,000 tokens | ~10 萬字 |

---

## 成本參考（API，每 1M tokens）

| 模型 | Input | Output |
|------|-------|--------|
| GPT-4o | $2.50 | $10.00 |
| Claude 3.5 Sonnet | $3.00 | $15.00 |
| GPT-4o mini | $0.15 | $0.60 |
| Claude Haiku 3.5 | $0.80 | $4.00 |
| Gemini 1.5 Pro | $1.25 | $5.00 |

!!! warning "注意"
    以上價格僅供參考，請以各廠商官方頁面為準，定價會持續調整。

---

## 快速選型建議

- 🏆 **最均衡**：GPT-4o 或 Claude 3.5 Sonnet
- 💰 **成本最低**：GPT-4o mini 或 Claude Haiku
- 📄 **超長文件**：Gemini 1.5 Pro
- 🔒 **私有部署**：Llama 3.1 70B
- 🇨🇳 **中文優先**：Qwen 2.5 或 GPT-4o
