# Zongyuan Agent Skills

一套面向 AI Agent 的元技能集（SKILL.md 规范）：把日常工程中最容易失守的几件事固化成可复用、可验收的方法。

## 收录技能

| 技能 | 用途 | 什么时候用 |
| --- | --- | --- |
| [systematic-root-cause](skills/systematic-root-cause/SKILL.md) | 系统化排障：强制先找根因，禁止表面修复 | 遇到任何故障、报错、异常行为 |
| [verify-before-delivery](skills/verify-before-delivery/SKILL.md) | 交付前核验：事实有据、数字可复算、链接可达、代码跑通 | 任何成果对外提交前 |
| [skill-writing-method](skills/skill-writing-method/SKILL.md) | 技能写作法：触发条件、步骤、陷阱、验收四要素 | 把重复做法封装成可复用技能 |

## 使用方式

把 `skills/` 下的目录放入你的 Agent 技能目录（或按所用 Agent 的技能加载规范挂载）即可。每个技能是一个自带 frontmatter（name + description）的 `SKILL.md`，无外部依赖。

## 设计原则

- **只增不覆盖**：技能改进以新版本并存，原版可回溯。
- **陌生人能照做**：技能写给未来的自己和其他 Agent，按陌生人第一次执行的标准写。
- **证据优先**：结论必须有实测或一手来源支撑，「应该没问题」不算核验。

## 来源与致谢

本技能集吸收了以下开源项目的思路，并按统一口径全部重写：

- [obra/superpowers](https://github.com/obra/superpowers)（MIT）— 元技能框架：排障、测试先行、成稿前核验、计划成文、子任务分派、技能写作
- [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files)（MIT）— 文件化计划工作流
- [anthropics/skills](https://github.com/anthropics/skills)（Apache-2.0）— SKILL.md 格式参照系

## License

MIT
