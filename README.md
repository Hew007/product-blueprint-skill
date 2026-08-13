# product-blueprint — 产品需求分析蓝图 Skill

**简体中文** | [English](README.en.md)

> 把一个模糊的产品想法,变成一份经过验证、可指导开发的需求分析。
> **它是一个不断演进的决策系统,不是一次性文档模板。**

## 它解决什么问题

和 AI 头脑风暴产品想法很爽,但产出往往有三个通病:

1. **悬空**:AI 给的方案没做事实核查——平台限制、竞品真实能力全凭"印象",做到一半才发现核心体验在某个平台根本实现不了;
2. **矛盾**:讨论中前后矛盾的需求(既要"即用即走"又要"历史可搜索")被悄悄带进开发;
3. **膨胀**:没有"坚决不做"清单和功能裁决标准,MVP 越聊越大。

这份 skill 把一套十四步的需求分析流程固化下来,并强制三条纪律:**事实必须核实(查不到就标"需核实",禁止编造)、矛盾需求必须显式拍板、分阶段对齐而不是一次性输出全文。**

## 流程概览

```
第〇步 前置纪律:先搜再造 / 从用户角度出发
阶段 A 要不要做:一句话定义 → 真实问题 → 需求验证 → 竞品分析+差异化拷问   ⏸ 对齐
阶段 B 做成什么样:定位 → 原则 → 用户旅程 → 功能分层 → 硬约束事实核查     ⏸ 对齐
阶段 C 怎么落地:安全 → 异常 → Roadmap → 成功标准 → 风险
收尾   一句产品使命(之后所有功能决策的最终裁判)+ 一个能推翻本文档的廉价验证动作
之后   复盘回写 → 蓝图越用越准
```

## 安装

[Agent Skills](https://agentskills.io/) 是开放标准,40 多个客户端支持,装法都一样:**把 `product-blueprint/` 文件夹放进该客户端的 skills 目录**。

| 客户端 | 个人级(所有项目可用) | 项目级 |
|---|---|---|
| Claude / Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| ChatGPT & Codex | `~/.agents/skills/` | `.agents/skills/` |
| Cursor | `~/.agents/skills/` 或 `~/.cursor/skills/` | `.agents/skills/` 或 `.cursor/skills/` |
| GitHub Copilot / VS Code / Gemini CLI / Goose / Kiro / Roo Code / TRAE / Junie…… | 见[客户端列表](https://agentskills.io/clients) | |

```bash
git clone https://github.com/Hew007/product-blueprint-skill.git /tmp/pb

# Claude / Claude Code
mkdir -p ~/.claude/skills && cp -r /tmp/pb/product-blueprint ~/.claude/skills/

# Codex / Cursor(~/.agents/skills 是跨工具通用位置)
mkdir -p ~/.agents/skills && cp -r /tmp/pb/product-blueprint ~/.agents/skills/
```

装完后应该是 `<skills 目录>/product-blueprint/SKILL.md`。Cursor 为兼容也会读 `~/.claude/skills/` 和 `~/.codex/skills/`,装一份就够。

> 已实测:**Claude Code** 与 **Codex CLI**(装在 `~/.agents/skills/`)**各跑完全部 4 个用例**。其余客户端未逐一实测——跑出不一样的结果欢迎开 issue。
>
> ⚠️ **中文/日文/韩文 Windows 上用 Codex 的话注意**:Codex 在 Windows 上是调 `powershell Get-Content` 读 SKILL.md 的,而 PowerShell 5.1 会按系统 ANSI 代码页解码无 BOM 文件,导致中文正文变成乱码(详见[报告 7.2 节](docs/test-report.md))。实测下来模型能读懂乱码、流程照常走完,但如果你想彻底避免,把本地那份 `SKILL.md` 转成 **UTF-8 with BOM** 即可。

## 使用

装好后直接说:

- "我有一个产品想法:……"
- "/product-blueprint 我想做一个 XX 工具"
- "帮我分析下这个点子值不值得做"

AI 会按蓝图逐步推进:先和你对齐"要不要做",再对齐"做成什么样",最后落成一份含拍板记录和开放问题的 PRD 文件。**它会在该查证的地方当场联网查证,在你自相矛盾的地方停下来让你拍板**——这正是它和"一段好的提示词"的区别。

## 它真的会这么做吗

这份 skill 被单独测过一轮:另一个 AI 会话扮演"有产品想法的普通个人开发者",通过命令行驱动它,**全程不透露自己在测试、不透露任何预期答案**。四个用例 13 个检查项全部通过。

用户全程没提过任何平台限制,它自己把"其他设备立刻收到通知"翻译成技术假设、去查、然后告诉用户这条假设是假的——而被挡死的恰好是这个想法唯一的新意:

![自行查出 iOS 后台限制](docs/images/05-ios-background-limit.png)

换一个想法埋雷:"用完即走不留任何数据" + "看过去一年的消费趋势图"。它没有挑一个顺着做:

![抓出矛盾需求](docs/images/06-contradiction-caught.png)

- 完整报告(含缺陷清单与回归复跑):[`docs/test-report.md`](docs/test-report.md)
- 全部 12 张实况截图:[`docs/screenshots.md`](docs/screenshots.md)
- 测试任务书(可用来复测):[`test/TEST-PLAN.md`](test/TEST-PLAN.md)

而测试真正的价值,是它抓到了我自己引入的一个 bug:

![改一句话引入的回归](docs/images/11-fake-write-regression.png)

**改提示词和改代码一样会引入 bug,一样需要回归测试。**这一段的完整证据链(被测方原话 vs 空目录、中文路径可写的对照实验、回滚后的恢复)记在[报告第 6.2 节](docs/test-report.md)。

## 来源

这套蓝图提炼自一次真实的产品头脑风暴:语音对话产出了很好的产品框架,但事后复查发现方案在 iOS 平台限制和竞品真实能力上完全悬空,还带着一处没被发现的需求自相矛盾。于是在原始框架(定位/原则/分层/使命)之上,补上了**硬约束事实核查**和**差异化拷问**两个环节,并把"复盘回写"做成机制——每用一次,蓝图就更准一分。

## License

[MIT](LICENSE)
