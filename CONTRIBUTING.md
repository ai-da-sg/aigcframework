# Contributing to AIGC Framework

感谢你对本项目的兴趣！  
Thank you for your interest in contributing.

## 贡献原则 / Principles

1. **保持结构清晰**：新增内容必须符合现有目录与命名规范  
2. **元数据优先**：提示词、SOP、工作流文件请尽量补充标准元数据  
3. **原始与提炼分离**：原始提取放 `01_Creators`，验证后的可复用内容放 `02_Prompt_Library` 或 `04_Techniques`  
4. **小步提交**：一次 PR 尽量只做一件清晰的事情  
5. **中文优先**：文档默认使用中文，关键说明可补充英文

## 如何贡献 / How to Contribute

### 1. 报告问题 / Issues
- 使用 GitHub Issues 描述问题或建议
- 尽量提供复现步骤或具体文件路径

### 2. 提交内容 / Pull Requests

推荐流程：

```bash
# 1. Fork 本仓库
# 2. 创建分支
git checkout -b feature/your-feature-name

# 3. 进行修改并提交
git add .
git commit -m "简要说明本次改动"

# 4. 推送并创建 Pull Request
git push origin feature/your-feature-name
```

### 3. 内容类型建议

| 类型 | 推荐位置 | 要求 |
|------|----------|------|
| 创作者原始提取 | `01_Creators/@用户名/` | 保留来源链接与提取时间 |
| 可复用提示词 | `02_Prompt_Library/对应场景/` | 必须含元数据头部 |
| 技术 SOP | `04_Techniques/` | 建议包含适用场景、步骤、边界 |
| 工作流优化 | `03_Workflows/` | 说明输入输出与依赖 |
| 脚本 / 工具 | `05_Tools_Scripts/` | 注明依赖与使用方式 |
| 规范调整 | `07_Meta/` | 先讨论再改 |

## 元数据要求（重要）

所有进入 `02_Prompt_Library` 和 `04_Techniques` 的文件，建议使用以下头部：

```yaml
---
title: 简短标题
source: [@创作者] 或 自研
scenario: 图像生成 / 视频与运镜 / 灰模与材质 / 角色一致性 / SEO_GEO 等
tags: [tag1, tag2]
quality: 高 / 中 / 待验证
last_verified: YYYY-MM-DD
notes: 可选说明
---
```

详细规范见 [`07_Meta/元数据与标签规范.md`](07_Meta/元数据与标签规范.md)。

## 命名规范

- 创作者目录：`@用户名`
- 文件优先使用有意义的中文或英文描述
- 日期格式统一为 `YYYY-MM-DD`
- 避免特殊字符

详见 [`07_Meta/命名与目录规范.md`](07_Meta/命名与目录规范.md)。

## Code of Conduct

- 保持尊重与建设性讨论
- 优先解决实际使用中的痛点
- 重大架构变更建议先开 Issue 讨论

---

有任何问题，欢迎直接开 Issue。  
Questions? Feel free to open an Issue.
