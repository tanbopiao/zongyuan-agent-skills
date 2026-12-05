# Zongyuan Agent Skills

一套面向 AI Agent 的元技能集（SKILL.md 规范），外加一份持续维护的全网技能包收录目录。

## 自研技能

| 技能 | 用途 | 什么时候用 |
| --- | --- | --- |
| [systematic-root-cause](skills/systematic-root-cause/SKILL.md) | 系统化排障：强制先找根因，禁止表面修复 | 遇到任何故障、报错、异常行为 |
| [verify-before-delivery](skills/verify-before-delivery/SKILL.md) | 交付前核验：事实有据、数字可复算、链接可达、代码跑通 | 任何成果对外提交前 |
| [skill-writing-method](skills/skill-writing-method/SKILL.md) | 技能写作法：触发条件、步骤、陷阱、验收四要素 | 把重复做法封装成可复用技能 |

把 `skills/` 下的目录放入你的 Agent 技能目录（或按所用 Agent 的技能加载规范挂载）即可。每个技能是自带 frontmatter（name + description）的 `SKILL.md`，无外部依赖。

## 全网技能包收录

以下为社区高星技能包与目录，仅做索引链接与点评，内容版权归原作者。星数为 2026-12-05 采集时点值，随每次更新刷新。

### 技能包

| 仓库 | 星标 | 许可 | 点评 |
| --- | --- | --- | --- |
| [anthropics/skills](https://github.com/anthropics/skills) | 204.5k | 各技能目录 Apache-2.0 | 官方技能仓，SKILL.md 格式的参照系，学写技能先看它 |
| [obra/superpowers](https://github.com/obra/superpowers) | 333.0k | MIT | 元技能框架：排障、测试先行、计划成文、子代理调度，方法论成体系 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 80.9k | MIT | 跨 Reddit/X/YouTube/HN 等 15+ 源的近 30 天舆情调研技能 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28.4k | MIT | 文件化计划工作流，跨会话保上下文，长任务防跑偏 |
| [microsoft/SkillOpt](https://github.com/microsoft/SkillOpt) | 19.6k | MIT | 微软出品的文本空间优化器，把经验训练成可复用自然语言技能 |
| [trailofbits/skills](https://github.com/trailofbits/skills) | 8.7k | CC-BY-SA-4.0 | 安全公司技能集：漏洞检测、审计流程；注意 CC-BY-SA 传染性 |

### 目录与合集

| 仓库 | 星标 | 许可 | 点评 |
| --- | --- | --- | --- |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 50.9k | MIT | 3,000+ 技能合集，覆盖 Claude Code/Codex/Cursor/Gemini CLI，批量找技能的主入口 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81.0k | 见仓库 | 精选清单，资源与工具分类清晰 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59.4k | 未标注标准许可 | Claude Code 生态资源总集，手工精选 |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | 16.0k | 见仓库 | 精选清单，侧重 Claude Code 工作流 |

> 收录说明：本目录只做链接与一句话点评，不转载、不修改任何第三方内容；许可以上游仓库为准。目录每周滚动更新，收录与点评不代表推荐背书。

## 在线调用

想直接体验我们维护的工具？到 [skills.huodouai.com](https://skills.huodouai.com/market.html) 领一把免费钥匙，即可在线调用我们维护的 MCP 工具与技能服务：[领钥匙](https://skills.huodouai.com/register.html)。

## 设计原则

- **只增不覆盖**：技能改进以新版本并存，原版可回溯。
- **陌生人能照做**：技能写给未来的自己和其他 Agent，按陌生人第一次执行的标准写。
- **证据优先**：结论必须有实测或一手来源支撑，「应该没问题」不算核验。

## 来源与致谢

自研技能吸收了以下开源项目的思路，并按统一口径全部重写：

- [obra/superpowers](https://github.com/obra/superpowers)（MIT）
- [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files)（MIT）
- [anthropics/skills](https://github.com/anthropics/skills)（各技能目录 Apache-2.0）— SKILL.md 格式参照

## License

自研技能（`skills/` 目录）以 MIT 发布；收录目录仅含链接与点评，第三方内容版权归各自作者。
