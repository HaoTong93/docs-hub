# Docs Hub · 多项目文档与动画报告中心

面向个人 / 团队的多项目公开文档站点仓库，集中托管各项目的**交互动画报告**、**架构与事件流程图**、**Code Review 记录**、**使用手册**与**调研报告**。源码仓库可保持私有，仅在此仓库发布可公开浏览的文档产物。

在线访问：https://haotong93.github.io/docs-hub/

---

## 目录规范

```text
docs-hub/
├── .nojekyll               # 禁用 Jekyll，保证原始路径与 Mermaid 代码块不被改写
├── projects.json           # 数据驱动清单：门户首页与阅读器均从此文件读取项目与文档目录
├── index.html              # 多项目文档中心首页（搜索 / 项目切换 / 类型筛选 / 置顶推荐）
├── viewer.html             # Markdown + Mermaid 在线阅读器（带面包屑与同项目快捷切换）
└── projects/
    └── <project-slug>/     # 英文规范目录，避免 URL 编码乱码
        ├── architecture/   # 架构图、操作事件流程图、状态机设计
        ├── guides/         # 使用文档、部署手册、操作指南
        └── reports/        # 交互动画报告 (.html)、Code Review、调研报告
```

---

## 新增项目 2 步接入

1. **放置文档文件**
   在 `projects/<new-project>/` 下按类别放入 `.html` 或 `.md` 文件（推荐英文短路径，如 `projects/my-app/architecture/flow.md`）。
2. **登记到 `projects.json`**
   在 `projects[]` 中追加一个项目对象及其 `docs[]` 列表（指定 `title`、`summary`、`category`、`format`、`path`、`date`、`featured`），推送至 `main` 分支后 GitHub Pages 会自动刷新。
