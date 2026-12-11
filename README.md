# AIGC Framework

> 统一管理 AIGC 知识库、提示词、工作流与自动化任务成果的结构化项目  
> A structured system for managing AIGC knowledge bases, prompts, workflows, and automation outputs

[![GitHub](https://img.shields.io/badge/GitHub-AI--DA--SG%2Faigcframework-blue?logo=github)](https://github.com/AI-DA-SG/aigcframework)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 中文

### 项目定位

本项目将分散的 AIGC 自动化任务成果（X 创作者知识提取、提示词库、灰模/运镜方法论、Agent 工作流、PDF/PPTX 输出等）统一整合为一个**可维护、可扩展、可复用**的知识与工作流系统。

**核心目标：**
- 消除成果分散问题
- 建立统一元数据与标签体系
- 支持后续自动化任务直接输出到本项目结构
- 为 Agent 调用与内容生产提供清晰、结构化的知识来源

### 目录结构

```
aigcframework/
├── 00_Overview/                  # 项目总览、架构、更新日志、迁移指南
├── 01_Creators/                  # 按创作者分类的原始提取与结构化笔记
├── 02_Prompt_Library/            # 提炼后的可复用提示词（按场景分类）
│   ├── 图像生成/
│   ├── 视频与运镜/
│   ├── 灰模与材质/
│   ├── 角色一致性/
│   ├── SEO_GEO/
│   └── 其他/
├── 03_Workflows/                 # 标准化工作流与 Agent 编排
│   ├── X线程提取与总结/
│   ├── 多模态内容生成流水线/
│   └── 自动化知识更新流程/
├── 04_Techniques/                # 方法论与 SOP（灰模、运镜、分镜等）
├── 05_Tools_Scripts/             # 自动化脚本、Agent 配置、工具链
├── 06_Outputs/                   # 历史生成的 PDF / PPTX / 报告归档
└── 07_Meta/                      # 项目规范、标签体系、命名规范
```

### 快速开始

1. 阅读 [`00_Overview/项目总览.md`](00_Overview/项目总览.md) 了解设计理念
2. 阅读 [`00_Overview/架构说明.md`](00_Overview/架构说明.md) 了解系统架构
3. 查看 [`07_Meta/元数据与标签规范.md`](07_Meta/元数据与标签规范.md) 了解标注规范
4. 参考 [`00_Overview/迁移指南.md`](00_Overview/迁移指南.md) 迁移已有成果
5. 后续自动化任务直接输出到本结构

### 核心设计原则

| 原则 | 说明 |
|------|------|
| **原始与提炼分离** | `01_Creators` 保留原始提取，`02` 与 `04` 存放验证后的可复用内容 |
| **场景优先** | 提示词按实际使用场景分类 |
| **元数据驱动** | 统一字段（来源、场景、评级、验证时间），便于 Agent 调用 |
| **自动化友好** | 目录与命名规范明确，便于脚本写入 |
| **可演进** | 结构预留扩展空间 |

### 当前状态

- [x] 项目骨架与目录结构
- [x] 核心规范文档（元数据、命名、迁移指南、架构说明）
- [x] 创作者目录预建
- [x] 提示词与技术 SOP 模板
- [ ] 历史成果迁移入库
- [ ] 自动化任务对接
- [ ] Agent 调用层

---

## English

### Project Positioning

This project consolidates scattered AIGC automation outputs (X creator knowledge extraction, prompt libraries, gray-model / camera-move methodologies, Agent workflows, PDF/PPTX deliverables, etc.) into a **maintainable, extensible, and reusable** knowledge & workflow system.

**Core Goals:**
- Eliminate fragmented results
- Establish unified metadata and tagging system
- Allow future automation tasks to output directly into this structure
- Provide clear, structured knowledge sources for Agent invocation and content production

### Directory Structure

(See Chinese section above for full tree)

### Quick Start

1. Read [`00_Overview/项目总览.md`](00_Overview/项目总览.md) for design philosophy
2. Read [`00_Overview/架构说明.md`](00_Overview/架构说明.md) for system architecture
3. Check [`07_Meta/元数据与标签规范.md`](07_Meta/元数据与标签规范.md) for metadata standards
4. Follow [`00_Overview/迁移指南.md`](00_Overview/迁移指南.md) to migrate existing assets
5. Route all future automation outputs into this structure

### Design Principles

| Principle | Description |
|-----------|-------------|
| **Raw vs Refined Separation** | Keep original extractions in `01_Creators`; put verified reusable content in `02` & `04` |
| **Scenario-First** | Organize prompts by actual usage scenarios |
| **Metadata-Driven** | Unified fields (source, scenario, quality, last verified) for easy Agent retrieval |
| **Automation-Friendly** | Clear naming and directory conventions for scripted writes |
| **Evolvable** | Structure leaves room for future expansion |

---

## Contributing

请阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 了解贡献方式。  
Please see [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

## License

MIT License — see [LICENSE](LICENSE)

---

**Maintained by AI-DA-SG**  
Last updated: 2026-12-11
