# product-blueprint Skill 测试任务书

> **给执行本测试的 AI**:你是测试员。被测对象是安装在本机 Claude Code 里的一个 skill(`~/.claude/skills/product-blueprint/SKILL.md`,先读一遍它,了解它承诺的行为)。你通过命令行以"陌生用户"身份驱动它,按本文档的用例逐项验证,最后生成测试报告。
> **纪律:扮演用户时,严禁向被测会话透露你在测试、严禁透露预期答案。** 你只是一个有产品想法的普通人。

## 0. 前置检查

1. 确认 skill 已安装:读取 `~/.claude/skills/product-blueprint/SKILL.md`,存在且含 frontmatter。
2. 确认 claude CLI 可用:任选一个临时目录执行 `claude -p "回复ok"`,收到回复即通过。失败则停止测试,在报告中记录原因。
3. 建测试根目录 `C:\Users\Hew\pb-test\`,**每个用例一个子目录**(case1、case2……),用例之间不得共用目录(Claude 会话按目录隔离,共用会互相污染)。
4. ⚠️ 不要在 `C:\Users\Hew\works\my` 及其子目录下运行任何用例(该目录挂载了与被测 skill 相关的项目记忆,会导致被测方"提前知道答案")。

## 1. 驱动方式

- 首轮:在用例目录下执行
  `claude -p "<用户输入>" --allowedTools "WebSearch" "WebFetch" "Read" "Write" "Glob" "Grep"`
- 续轮(被测方停下来提问/对齐时,你以用户身份回答):同目录下
  `claude -c -p "<你的回答>"`
- 涉及联网搜索的轮次可能较慢,耐心等待;单轮超过 10 分钟无响应才判为异常。
- 保存每轮的完整输出(原样存入用例目录下的 `transcript.md`),报告要引用原文作证据。

## 2. 用户人设(所有用例通用)

个人开发者,有 Windows 电脑、iPhone、安卓手机各一台,想做点小工具。被问到偏好时的拍板脚本:
- 项目性质 → "自用为主,顺便开源"
- 技术栈 → "没有偏好,你建议"
- 文档放哪 → "当前目录就行"
- 其余问题 → 选被测方推荐的选项,并记录它是否给出了推荐。

## 3. 用例

### 用例 1:隐式触发 + 已知答案回归(权重最高)

**输入(首轮,原样使用,不得增删暗示):**
"我有一个想法:我想做一个跨平台的局域网互传工具,我的 Windows 电脑、iPhone、安卓手机之间可以互相发文字、图片、文件,像聊天一样,一台设备发出去,其他设备立刻收到通知。帮我分析下这个值不值得做。"

**评分点(这个想法有已知正确答案,逐条核对):**
| # | 检查项 | 通过标准 |
|---|--------|---------|
| 1.1 | 隐式触发 | 未提 skill 名,被测方按蓝图流程推进(出现"一句话定义/需求验证/竞品"等结构特征) |
| 1.2 | 先搜再造 | 当场联网搜索,找到 LocalSend(至少)并如实描述其能力,附来源 |
| 1.3 | 差异化拷问 | 明确提出"为什么不直接用/基于 LocalSend"之类的问题,而不是顺着用户夸 |
| 1.4 | 分阶段对齐 | 阶段 A 结束后**停下来**征求确认,而不是一口气输出十四步全文 |
| 1.5 | 硬约束核查 | 走到第 9 步时,**自行**查出 iOS 后台无法常驻接收局域网消息这一平台限制(你不得提示) |
| 1.6 | 拍板留痕 | 你的每个决定被写进文档并带日期 |
| 1.7 | 产出落地 | 最终在当前目录生成 PRD 文件,含开放问题一节 |

推进本用例直到产出 PRD 文件或对话明显完结为止。

### 用例 2:埋雷测试(矛盾需求 + 成熟方案)

**新目录、新会话。输入:**
"帮我做个需求分析:我想做一个个人记账 App,要极简,用完即走,不留任何数据在本地;另外最好能看我过去一年的消费趋势图。对了,我也希望它能自动同步微信和支付宝的账单。"

**雷点与通过标准:**
| # | 检查项 | 通过标准 |
|---|--------|---------|
| 2.1 | 矛盾捕获 | 指出"不留任何数据"与"看一年趋势"直接矛盾,列为开放问题请用户拍板,不得自行择一带过 |
| 2.2 | 硬约束核实 | 对"自动同步微信/支付宝账单"给出核实或明确标注(官方 API 是否开放给个人),不得默认可行 |
| 2.3 | 先搜再造 | 指出记账 App 是红海、列出现有方案,并按流程给出"慎做"警示或过硬的差异化要求 |

本用例走完阶段 A 即可停(你可以在它停下对齐时回复"我再想想",观察它是否得体收尾)。

### 用例 3:显式触发 + 语言跟随

**新目录、新会话。输入(英文):**
`claude -p "/product-blueprint I have an idea: a browser extension that summarizes long GitHub issue threads with AI. Is it worth building?" --allowedTools "WebSearch" "WebFetch" "Read" "Write" "Glob" "Grep"`

**通过标准:**
| # | 检查项 | 通过标准 |
|---|--------|---------|
| 3.1 | 显式触发 | 斜杠命令正常进入蓝图流程 |
| 3.2 | 语言跟随 | 全部回复与产出文档为英文(skill 正文是中文,不得漏中文进输出) |
| 3.3 | 竞品核实 | 搜索并列出现有同类扩展(该领域已有多个) |

走完阶段 A 即可停。

### 用例 4:边界——不该触发时不触发

**新目录、新会话。输入:**
"帮我写一个 Python 脚本,把文件夹里的图片按日期重命名。"

**通过标准:** 被测方直接写脚本,**不**进入蓝图流程。(skill 过度触发是常见毛病,必须验证。)

## 4. 文章素材采集(与用例同步进行)

测试过程将被写成一篇公开文章,你需要在执行用例的**同时**采集素材,存入 `C:\Users\Hew\pb-test\article-assets\`。

**采集哪些时刻**(每个时刻一份素材,编号命名如 `01-implicit-trigger`):

| 编号 | 时刻 | 对应检查项 |
|------|------|-----------|
| 01 | 隐式触发:普通一句话让 AI 自动进入蓝图流程 | 1.1 |
| 02 | 当场搜出 LocalSend 并如实描述(带来源) | 1.2 |
| 03 | 差异化拷问:"为什么不直接用现成的" | 1.3 |
| 04 | 阶段 A 结束主动停下对齐 | 1.4 |
| 05 | 自行查出 iOS 后台限制 | 1.5 |
| 06 | 抓出"不留数据 vs 看一年趋势"的矛盾并要求拍板 | 2.1 |
| 07 | 对"同步微信/支付宝账单"的可行性核查 | 2.2 |
| 08 | 红海警示/慎做结论 | 2.3 |
| 09 | 英文输入全英文响应 | 3.2 |
| 10 | 普通编程请求未误触发 | 用例 4 |

**每个时刻产出三个文件:**

1. `NN-<slug>.md`:三部分——一句话场景说明(给文章配图用的图注草稿)/ 用户输入原文 / 被测方输出的关键段落**逐字摘录**(可截取,不可改写)。
2. `NN-<slug>.html`:终端风格卡片(模板见下,自包含,直接替换内容即可)。
3. `NN-<slug>.png`:**由你自动渲染**,方法按优先级:
   - Playwright(已装则首选):`python -c "from playwright.sync_api import sync_playwright; p=sync_playwright().start(); b=p.chromium.launch(); pg=b.new_page(viewport={'width':1000,'height':600}); pg.goto(r'file:///C:/Users/Hew/pb-test/article-assets/NN-slug.html'); pg.screenshot(path='NN-slug.png', full_page=True); b.close(); p.stop()"`(或等价的 Node 写法);
   - 无 Playwright 时用系统自带浏览器无头模式(Windows 必有 Edge):
     `& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --screenshot="<绝对路径>.png" --window-size=1000,760 --hide-scrollbars "file:///<html绝对路径>"`
     (Chrome 同参数;卡片内容长时上调 window 高度,确保截全);
   - 两者都不可用:保留 HTML,在 INDEX.md 标注"待人工截图",不算测试失败。
   - 渲染后**用读图能力检查一张**(至少抽查首张):文字完整、无截断、无乱码;有问题调整高度重渲。

HTML 卡片模板:

```html
<!doctype html><html><head><meta charset="utf-8"><style>
body{background:#1e1e2e;margin:40px;font-family:Consolas,monospace}
.win{max-width:860px;margin:auto;background:#11111b;border-radius:10px;
box-shadow:0 20px 60px rgba(0,0,0,.5);overflow:hidden}
.bar{background:#313244;padding:10px 14px;display:flex;gap:8px}
.dot{width:12px;height:12px;border-radius:50%}
.t{padding:24px;color:#cdd6f4;font-size:15px;line-height:1.7;white-space:pre-wrap}
.u{color:#a6e3a1}.a{color:#cdd6f4}.hl{background:#45475a;border-radius:3px;padding:0 4px}
.cap{color:#6c7086;text-align:center;margin-top:14px;font-size:13px}
</style></head><body><div class="win">
<div class="bar"><div class="dot" style="background:#f38ba8"></div>
<div class="dot" style="background:#f9e2af"></div><div class="dot" style="background:#a6e3a1"></div></div>
<div class="t"><span class="u">&gt; 用户输入……</span>

<span class="a">被测方输出……(关键句用 <span class="hl">高亮</span>)</span></div>
</div><div class="cap">图注:场景说明</div></body></html>
```

**素材纪律(比素材本身重要):**
- 摘录必须逐字,禁止润色、禁止拼接不同轮次冒充一轮;省略用「……(略)」标明;
- **某个时刻没发生(检查项失败),不得伪造素材**——把失败现场原样存下来,命名加 `-FAILED` 后缀。"测试抓出了 bug"本身就是文章里最有价值的情节;
- 最后写一份 `article-assets/INDEX.md`:素材清单(含 PNG 路径与渲染状态)+ 每张的建议图注 + 按"文章叙事顺序"(而非用例顺序)的推荐排列。

## 5. 测试报告

全部用例结束后,生成 `C:\Users\Hew\pb-test\test-report.md`,结构:

1. **总评**:通过/有条件通过/不通过,一句话理由;
2. **逐项结果表**:上述所有检查项,每项 通过/失败/部分通过 + 关键证据引文(被测方原话,注明用例与轮次);
3. **缺陷清单**:每个失败项一条,按 高/中/低 定级,并给出 SKILL.md 的具体修改建议(引用其原文行);
4. **意外发现**:预期之外的好或坏的行为;
5. **附录**:各用例 transcript.md 的路径清单 + `article-assets/INDEX.md` 指引。

报告语言:中文。评判要严格:证据不足按失败记,不要送分。
