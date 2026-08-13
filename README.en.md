# product-blueprint — a requirement-analysis blueprint Skill

[简体中文](README.md) | **English**

> Turn a vague product idea into a fact-checked requirement analysis you can actually build from.
> **It is an evolving decision system, not a one-shot document template.**

The skill's instructions are written in Chinese, but it **always responds and writes documents in your language** — verified in testing with an English-only session (see below).

## The problem

Brainstorming product ideas with an AI feels great, but the output usually has three defects:

1. **Ungrounded** — nothing gets fact-checked. Platform limits and competitors' real capabilities come from the model's "impression", and you find out halfway through that your core experience is impossible on some platform.
2. **Self-contradictory** — requirements that conflict ("open and go, no data retained" *and* "show me last year's trend") slip silently into development.
3. **Bloated** — with no "definitely not building this" list and no criterion for adjudicating features, the MVP grows with every message.

This skill freezes a 14-step analysis process and enforces three disciplines: **facts must be verified** (if you can't verify it, label it "needs verification" — fabricating is forbidden), **contradictions must be surfaced for an explicit decision**, and **align stage by stage instead of dumping the whole document at once**.

## The process

```
Step 0   Preconditions: search before you build / start from the user's situation
Stage A  Should you build it: one-sentence definition → real problem → demand validation
         → competitor analysis + differentiation challenge                        ⏸ align
Stage B  What it should be: positioning → principles → user journey
         → feature tiers → hard-constraint fact check                             ⏸ align
Stage C  How to ship it: security → failure modes → roadmap → success metrics → risks
Closing  A one-line product mission (the final arbiter for every later feature decision)
         + one cheap experiment that could invalidate this whole document
After    Retrospective write-back → the blueprint gets sharper every time you use it
```

## Install

[Agent Skills](https://agentskills.io/) is an open standard supported by 40+ clients, and installing is the same everywhere: **drop the `product-blueprint/` folder into that client's skills directory**.

| Client | User level (all projects) | Project level |
|---|---|---|
| Claude / Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| ChatGPT & Codex | `~/.agents/skills/` | `.agents/skills/` |
| Cursor | `~/.agents/skills/` or `~/.cursor/skills/` | `.agents/skills/` or `.cursor/skills/` |
| GitHub Copilot / VS Code / Gemini CLI / Goose / Kiro / Roo Code / TRAE / Junie … | see the [client list](https://agentskills.io/clients) | |

```bash
git clone https://github.com/Hew007/product-blueprint-skill.git /tmp/pb

# Claude / Claude Code
mkdir -p ~/.claude/skills && cp -r /tmp/pb/product-blueprint ~/.claude/skills/

# Codex / Cursor (~/.agents/skills is the cross-tool location)
mkdir -p ~/.agents/skills && cp -r /tmp/pb/product-blueprint ~/.agents/skills/
```

You should end up with `<skills dir>/product-blueprint/SKILL.md`. Cursor also reads `~/.claude/skills/` and `~/.codex/skills/` for compatibility, so one copy is enough.

> Tested on **Claude Code** and **Codex CLI** (installed to `~/.agents/skills/`) — **all 4 cases on each**. Other clients have not been individually tested — if you get different behaviour, please open an issue.
>
> ⚠️ **Using Codex on a Windows machine whose ANSI codepage isn't UTF-8** (Chinese / Japanese / Korean locales): Codex reads `SKILL.md` by shelling out to `powershell Get-Content`, and PowerShell 5.1 decodes BOM-less files using the system ANSI codepage — which turns this skill's Chinese body into mojibake (see [report §7.2](docs/test-report.md), Chinese). In testing the model read through the mojibake and the run still passed all checks, but if you want to avoid it entirely, convert your local copy of `SKILL.md` to **UTF-8 with BOM**.

## Use

Just say:

- "I have a product idea: ..."
- "/product-blueprint I want to build an X"
- "Is this idea worth building?"

It walks the blueprint with you: first align on *whether to build it*, then on *what it should be*, and finally produce a PRD file with a decision log and open questions. **It searches the web where verification is needed, and stops to make you decide where you contradicted yourself** — that is the difference between this and a well-written prompt.

## Does it actually do that?

The skill was tested in a separate run: another AI session played "an ordinary indie developer with a product idea" and drove it from the command line, **never revealing that it was a test and never hinting at the expected answers**. All 13 checks across 4 cases passed.

The user never mentioned any platform limitation. The skill turned "every other device gets it instantly" into a technical assumption, went and checked it, and reported back that the assumption is false — and that the thing it blocks is the only novel part of the idea:

![It finds the iOS background limitation on its own](docs/images/05-ios-background-limit.png)

A different idea, with two traps planted: "open and go, no data kept locally" *plus* "show me last year's spending trend". It did not silently pick one:

![It catches the contradiction](docs/images/06-contradiction-caught.png)

An English-only session — the skill's own instructions are entirely in Chinese, yet zero Chinese characters leaked into the conversation or either output document (machine-checked):

![Language following](docs/images/09-english-following.png)

- Full report, including the defect list and regression re-runs: [`docs/test-report.md`](docs/test-report.md) (Chinese)
- All 12 screenshots: [`docs/screenshots.md`](docs/screenshots.md) (Chinese)
- The test brief, if you want to re-run it yourself: [`test/TEST-PLAN.md`](test/TEST-PLAN.md) (Chinese)

But the real value of the test was catching a bug I introduced myself:

![A one-line edit caused a regression](docs/images/11-fake-write-regression.png)

A one-line edit made to fix a minor defect caused the skill to **claim it had written a file when nothing was on disk — reproduced 2/2**, and reverting fixed it instantly. The sentence "report the path after writing it" was being treated as an output script rather than an action requirement; the original phrasing led with the verb "create", which doesn't degrade into a talking point.

**Editing a prompt introduces bugs the same way editing code does, and needs regression testing the same way.** Full evidence chain in [report §6.2](docs/test-report.md) (Chinese).

A cross-client re-run on Codex CLI found the second one — an environment defect, not a content one:

![Codex reads the skill as mojibake](docs/images/12-codex-mojibake.png)

On Windows, Codex reads `SKILL.md` by shelling out to `powershell Get-Content`, and PowerShell 5.1 decodes BOM-less files with the system ANSI codepage — so on a Chinese-locale machine the whole skill arrived as mojibake, **with no error anywhere**. It still passed all 7 checks; GPT simply read through the garbled text. But that is model robustness, not correctness. See [report §7.2](docs/test-report.md) (Chinese), and the Install note above for the fix.

## Where it came from

This blueprint was distilled from a real brainstorming session. A voice conversation produced a genuinely good product framework — but a later review found the whole thing was ungrounded on iOS platform limits and on what the competing product actually did, and carried an undetected contradiction in the requirements. So two steps were added on top of the original framework (positioning / principles / tiers / mission): **hard-constraint fact checking** and the **differentiation challenge**. Then "retrospective write-back" was made a mechanism — every use makes the blueprint a little more accurate.

## License

[MIT](LICENSE)
