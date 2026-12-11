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

以下为社区高星技能包与目录，仅做索引链接与点评，内容版权归原作者。星数为 2026-12-07 采集时点值，随每次更新刷新。

### 技能包

| 仓库 | 星标 | 许可 | 点评 |
| --- | --- | --- | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 341.5k | MIT | 40 件工程方法技能，按 engineering/productivity 等目录组织：规格先行、TDD、复盘、代码评审等，规格→测试→复盘成链 |
| [obra/superpowers](https://github.com/obra/superpowers) | 334.1k | MIT | 元技能框架：排障、测试先行、计划成文、子代理调度，方法论成体系 |
| [anthropics/skills](https://github.com/anthropics/skills) | 205.3k | 各技能目录 Apache-2.0 | 官方技能仓，SKILL.md 格式的参照系，学写技能先看它 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 126.5k | MIT | 反模板前端品味技能：一屏一事、真实截图，带真实浏览器 finish gate 门禁 |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 123.1k | MIT | 26 件生产级工程技能：上下文工程、约束驱动、安全加固，工程化配套完整 |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | 82.9k | MIT | 六阶段安全审计：只认真实信任边界，每条发现附证据与最小修复，附沙箱执行规范 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 81.6k | MIT | 跨 Reddit/X/YouTube/HN 等 15+ 源的近 30 天舆情调研技能 |
| [blader/humanizer](https://github.com/blader/humanizer) | 77.8k | MIT | 去 AI 腔写作技能：六类文风习惯分级处置，每句必须给读者新增信息 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 64.8k | MIT | 53 件营销技能集：CRO、文案、SEO、launch，配评测与内容检查器 |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 63.4k | MIT | 面向设计师与工程师的 21 件 UI／动效技能集：审查、性能、修复成系列，附两份速查表 |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | 28.4k | MIT | 文件化计划工作流，跨会话保上下文，长任务防跑偏 |
| [microsoft/SkillOpt](https://github.com/microsoft/SkillOpt) | 19.7k | MIT | 微软出品的文本空间优化器，把经验训练成可复用自然语言技能 |
| [trailofbits/skills](https://github.com/trailofbits/skills) | 8.7k | CC-BY-SA-4.0 | 安全公司技能集：漏洞检测、审计流程；注意 CC-BY-SA 传染性 |

### 目录与合集

| 仓库 | 星标 | 许可 | 点评 |
| --- | --- | --- | --- |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81.2k | 见仓库 | 精选清单，资源与工具分类清晰 |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59.5k | 未标注标准许可 | Claude Code 生态资源总集，手工精选 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51.0k | MIT | 3,300+ 技能合集，覆盖 Claude Code/Codex/Cursor/Gemini CLI，批量找技能的主入口 |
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

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope 作品页</a></p>
<!-- PORTAL:END -->


## Contact / 联系

- Email: [195162494@qq.com](mailto:195162494@qq.com)
- Website / 官网: [huodouai.com](https://www.huodouai.com)
