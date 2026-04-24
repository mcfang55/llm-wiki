# LLM Wiki 系統 — 快速啟動指南

## 📦 包含內容

```
llm-wiki/
├── mkdocs.yml                    ← MkDocs 設定檔
├── docs/                         ← Wiki 文章
│   ├── index.md                  ← 首頁
│   ├── models/comparison.md      ← 模型比較
│   ├── rag/overview.md           ← RAG 架構總覽
│   └── agent/overview.md         ← Agent 概論
├── obsidian-templates/           ← Obsidian 模板
│   ├── Client-Template.md        ← 客戶專案模板
│   └── LLM-Entry-Template.md     ← 知識條目模板
└── prompts/
    └── Claude-Prompt-Toolkit.md  ← 6個常用 Prompt
```

---

## 🚀 MkDocs 架設步驟

### Step 1：安裝

```bash
pip install mkdocs-material
```

### Step 2：本機預覽

```bash
cd llm-wiki
mkdocs serve
# 開啟 http://127.0.0.1:8000
```

### Step 3：部署到 GitHub Pages（免費）

```bash
# 初始化 git
git init
git add .
git commit -m "init llm wiki"

# 推到 GitHub（先在 GitHub 建立 repo）
git remote add origin https://github.com/你的帳號/llm-wiki.git
git push -u origin main

# 部署
mkdocs gh-deploy
# 完成後網址：https://你的帳號.github.io/llm-wiki
```

---

## 📝 Obsidian 模板設定

### Step 1：安裝 Templater 插件
Obsidian → Settings → Community Plugins → 搜尋 Templater → 安裝並啟用

### Step 2：設定模板資料夾
Templater Settings → Template folder location → 填入 `Templates`

### Step 3：複製模板檔案
將 `obsidian-templates/` 內的兩個 `.md` 檔案複製到你的 Obsidian Vault 的 `Templates/` 資料夾

### Step 4：使用方式
- `Cmd/Ctrl + P` → 搜尋 Templater → Insert Template
- 選擇 `Client-Template` 或 `LLM-Entry-Template`

---

## 🔄 建議工作流程

```
1. 收到新客戶
   → Obsidian 新建筆記，套用 Client-Template

2. Research 階段
   → 收集資料 → Claude Prompt 1 整理 → 貼入 Obsidian

3. 架構規劃
   → Claude Prompt 3 生成架構方案 → 貼入 Obsidian
   → Excalidraw 繪製架構圖

4. 新增 Wiki 知識
   → Claude Prompt 2 生成條目 → 貼入 docs/ → mkdocs serve 預覽

5. 發布公開 Wiki
   → Claude Prompt 4 去識別化 → 加入 docs/ → mkdocs gh-deploy
```

---

## 📚 推薦 Obsidian 插件清單

| 插件 | 用途 |
|------|------|
| **Templater** | 使用本模板必備 |
| **Excalidraw** | 畫 AI 架構圖 |
| **Dataview** | 查詢客戶狀態總覽 |
| **Kanban** | 客戶進度看板 |
| **Tag Wrangler** | 管理標籤 |
| **Advanced Tables** | 更好的 Markdown 表格編輯 |
