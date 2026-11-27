# Ai-skills · Codex 入口

本仓库是一组 Markdown 规则包。支持 Skill 规范的宿主（Claude Code 等）直接加载各包的 `SKILL.md`；Codex 按下表匹配任务后读取对应文件。

| 任务 | 读取 |
|---|---|
| 行业周期模型建档/更新/比较、个股基本面、财报复盘、持仓与仓位、止损止盈 | [inverse-fundamental-tracker](inverse-fundamental-tracker-v2/AGENTS.md) |
| 精读一份具体源码、吃透一个开源项目 | `code-reader-v1/skills/code-reader/SKILL.md` |
| 解释术语、原理、技术之间的区别 | `concept-explainer-v1/skills/concept-explainer/SKILL.md` |
| 回答代码问题的表达规则 | `code-answer-style-v1/skills/code-answer-style/SKILL.md` |
| 按 Google 规范写、改、审 C++ | `Google cpp code style-v1/skills/google-cpp-code-style/SKILL.md` |
| 问题排查结束后写复盘文档 | `Issue postmortem-v1/skills/issue-postmortem/SKILL.md` |

约定：

- 匹配后先读该包的入口文件，再按其中的相对路径读取细则。
- 需要持久化的技能数据默认放在仓库根目录的 `data/<skill-name>/`。子目录使用技能名，例如 `data/inverse-fundamental-tracker/`。
- `SKILL.md` 首部的 YAML frontmatter 是给 Skill 宿主的元数据，Codex 可忽略，从一级标题开始读。
- 财务类输出为方法论研究判断，不构成投资建议。
- 新建或整理技能包时，按 [skill_tpl.md](skill_tpl.md) 中的目录与交付约定组织文件。
