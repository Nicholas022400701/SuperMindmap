# SuperMindmap vs Graphify 对比分析 / Comparison Analysis

## 结论 / Conclusion

**SuperMindmap 与 Graphify 是两个完全不同的项目。经过详细代码对比，两个项目之间不存在任何代码抄袭。**

**SuperMindmap and Graphify are completely different projects. After a detailed code comparison, there is no code plagiarism between the two projects.**

---

## 项目概览 / Project Overview

| 对比维度 | SuperMindmap (本仓库) | Graphify (safishamsi/graphify) |
|---|---|---|
| **项目性质** | 全栈 Web 应用 | Python CLI 工具 / AI 助手技能 |
| **目标用途** | 从关键词生成思维导图 | 分析代码库/文件，提取知识图谱 |
| **前端** | React + react-force-graph (3D 可视化) | 自动生成静态 HTML 文件 |
| **后端** | Python FastAPI REST API | Python 命令行工具 (pip 包) |
| **数据库** | MySQL 关系型数据库 | JSON 文件 + SHA256 缓存 |
| **AI 使用方式** | LLM 生成思维导图内容（关键词→树状结构） | Claude 作为 Agent 从现有文件提取关系 |
| **相似度计算** | 余弦相似度 + 词向量嵌入（节点去重） | Leiden 社区检测（图拓扑，不用嵌入） |
| **核心输入** | 用户输入关键词 | 读取已有文件（代码/文档/图片/PDF） |
| **核心输出** | 交互式 3D 思维导图（Web 界面） | graph.html + GRAPH_REPORT.md + graph.json |
| **部署方式** | Web 服务器 (uvicorn) | pip install + CLI 命令 |
| **许可协议** | CC BY-NC-SA 4.0 | MIT |
| **使用场景** | 头脑风暴、知识发散、学习笔记 | 代码库理解、架构分析、文档知识图谱 |

---

## 技术架构详细对比 / Detailed Technical Architecture Comparison

### SuperMindmap

```
用户 → React 前端 (3D 图形界面)
          ↕ REST API
      FastAPI 后端
          ├── AI Service: 调用 LLM API，输入关键词，输出 JSON 树
          ├── Similarity Service: 调用 Embedding API，计算余弦相似度，自动去重节点
          └── Database: MySQL，存储节点(Node)和边(Edge)
```

**核心功能流程：**
1. 用户输入关键词（如"人工智能"）
2. 后端调用 LLM 生成树状 JSON 思维导图
3. 对每个节点计算词嵌入向量
4. 与现有节点比较余弦相似度，相似节点自动消歧（重命名）
5. 前端用 react-force-graph 3D 渲染整个图谱

### Graphify

```
用户 → CLI 命令 (`graphify ./folder`)
          ├── AST Pass: 用 tree-sitter 解析代码文件，提取类/函数/导入/调用图
          ├── Claude Subagents: 并行处理文档/图片/PDF，用 Claude Vision 提取概念关系
          └── Graph Build: NetworkX 构建图，Leiden 社区检测聚类，导出 HTML/JSON/Markdown
```

**核心功能流程：**
1. 用户指向一个已有文件夹
2. AST 分析提取代码结构（无需 LLM）
3. Claude 子 Agent 并行分析非代码文件
4. 合并结果到 NetworkX 图，Leiden 算法检测社区
5. 输出静态文件（graph.html、GRAPH_REPORT.md、graph.json）

---

## 代码层面对比 / Code-Level Comparison

### SuperMindmap 独有的核心代码

- `backend/app/services/ai_service.py` — 用 OpenAI SDK 生成思维导图 JSON
- `backend/app/services/similarity_service.py` — 纯 Python 余弦相似度 + 词嵌入获取
- `backend/app/services/mindmap_service.py` — 递归构建节点树、节点消歧合并逻辑
- `backend/app/db/` — SQLAlchemy ORM 模型 (Node, Edge)、CRUD 操作
- `backend/app/api/endpoints.py` — FastAPI REST 端点 (add/export/graph/delete)
- `frontend/src/App.js` — React + ForceGraph3D 3D 可视化组件

### Graphify 独有的核心代码

- AST 代码解析（tree-sitter 库）
- Claude 多模态 Vision 提取（图片/PDF 内容分析）
- NetworkX 知识图谱构建
- Leiden 社区检测算法
- 多种导出格式（SVG、GraphML、Neo4j Cypher、Obsidian、Wiki）
- Git 钩子集成
- MCP 服务器
- PyPI 包分发

### 两者无任何共同代码

两个项目使用的技术栈、算法实现、数据模型、API 设计、前端代码均完全不同，不存在任何代码复用或抄袭。

---

## 相同点（仅为通用技术） / Similarities (Generic Technologies Only)

两个项目都使用了以下通用技术，但这些是行业标准，不构成抄袭依据：

- Python 编程语言
- "节点"和"边"的图数据结构概念（计算机科学基础）
- REST API 的一般模式

---

## 总结 / Summary

SuperMindmap 是一个面向**普通用户的 Web 应用**，用于**从零创造思维导图**；Graphify 是面向**开发者的 CLI 工具**，用于**从现有代码库中提取知识图谱**。两者在目的、架构、实现和代码上均完全不同，**不存在抄袭关系**。
