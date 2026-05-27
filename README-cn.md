# 第 02 课 - 在 Claude Desktop 里用 Claude Code

> 用这个 repo 当练手项目, 在 Claude Desktop 的 **Code** tab 里开一个 session, 触发我们写好的 slash command `/learn-claude-code-in-claude-desktop`, 让 Claude 本人带你边读官方文档边动手.

![Code tab 主界面](./img/02-Use-Claude-Code-In-Claude-Desktop/02-Use-Claude-Code-In-Claude-Desktop-01.png)

---

## 概述

上一课我们把 Claude Desktop 装好, 认得了 Chat / Projects / Code 几个入口. 这一课我们把第三个那个看起来"很硬核"的入口 — **Code** — 打开来用一下.

不要被 "Code" 这个名字吓到. 在 Claude Desktop 里, Code 这个 tab 干的事情不是"写代码"那么狭义, 它是 **Claude Code** (Anthropic 的命令行版本 AI coding agent) 的图形界面壳子. 也就是说, 你不用打开终端, 不用敲命令, 就能让 Claude 直接读你电脑上某个**文件夹**里的内容, 帮你改文件, 帮你跑流程, 帮你梳理项目.

这一课我们用 hands-on 的方式走一遍流程: 把这个仓库 clone 到你电脑上, 在 Code tab 里指着这个文件夹开一个 session, 然后用我们提前写好的一个 slash command 让 Claude 当你的"私人教练", 带你一步步搞懂 Claude Code in Claude Desktop 怎么用.

## 学习目标

很多人对 Code tab 望而却步, 主要不是因为它真有多复杂, 而是因为**初次打开时要做几个选择**: 选哪种 session? 选哪个文件夹? 选哪个 branch? 要不要开 worktree? Accept edits 怎么设? 这些选项每个都长得像"高级配置", 但其实 90% 的场景默认就够用. 我们这一课就把这些选项一次性讲清楚, 让你以后开 session 时不再卡顿.

学完这一课, 你将能够:

1. 从零开始, 在 Code tab 里**开出一个本地 session**, 指向你电脑上任意一个文件夹
2. 看懂 session 配置栏的每一个选项 (Local / Remote, folder, branch, worktree, accept edits, model), 知道默认该怎么选
3. 学会用 **slash command** 触发预定义的 skill, 不用每次都自己手写一长串 prompt
4. 看懂右下角的 **token 用量仪表盘**, 知道自己的额度还剩多少, 不会"莫名其妙就被限速"

## 前置要求

- 已经完成了**第 01 课**, 在你的电脑上装好了 Claude Desktop, 并能正常登录
- 一个 GitHub 账号 (用来 clone 或者 import 这个仓库)
- 本地装好了 **Git** (macOS 系统通常自带, Windows 可以装 [Git for Windows](https://git-scm.com/download/win))
- 知道怎么在终端里跑一句 `git clone` (或者用 GitHub Desktop 之类的图形客户端也行)

## 你将完成

把这个仓库拉到本地之后, 在 Claude Desktop 的 Code tab 里指着它开一个 session, 输入 `/learn-claude-code-in-claude-desktop`, Claude 会自动加载三篇官方文档, 给你列一份"学习清单", 然后问你想从哪一项开始学. 至此你就掌握了 Claude Code in Claude Desktop 最核心的操作链路.

---

## 动手练习

### Exercise 1: 把这个 repo 拉到本地

**目标:** 让你电脑上有一份这个仓库的副本, 后面 Code tab 才能指着它干活.

**步骤:**

你有两种选择, 推荐**第二种**:

**方案 A — 直接 clone (适合你不打算自己改东西保存的情况):**

1. 打开终端 (Terminal / iTerm / PowerShell)
2. `cd` 到你想存放项目的目录, 比如 `cd ~/Documents/GitHub`
3. 跑: `git clone https://github.com/MacHu-GWU/learn_claude_desktop_basic-project.git`
4. 跑: `cd learn_claude_desktop_basic-project`

**方案 B — 先 import 到你自己 GitHub, 再 clone (推荐):**

1. 在浏览器打开原仓库, 点右上角的 **Fork** (或者 GitHub 的 **Import repository**) 把仓库复制一份到你自己账号下
2. 在你自己仓库页面点 **Code** 按钮, 拿到你的 git URL
3. 在终端里 clone 你自己那一份: `git clone https://github.com/<你的用户名>/learn_claude_desktop_basic-project.git`

**为什么推荐方案 B:** 后面你跟 Claude 互动时, 难免会想做点笔记, 改点小东西. 改完想 commit 一下保留下来, 这时候有一个**属于你自己的仓库**就方便多了, 不用担心权限问题.

**你会注意到:**

clone 下来之后, 仓库里有一个 `.claude/` 文件夹, 这就是 Claude Code 识别"这个仓库里有自定义 skill"的关键. 你打 `/` 时弹出的命令, 很多就来自这里.

> **关键点:** 一定要 clone 到一个**你记得住的路径**. 一会儿在 Claude Desktop 里要指着这个文件夹, 找不到就尴尬了.

---

### Exercise 2: 进入 Code tab, 准备开新 session

**目标:** 熟悉 Code tab 的主界面, 打开"选择文件夹"的弹窗.

![Code tab 主界面](./img/02-Use-Claude-Code-In-Claude-Desktop/02-Use-Claude-Code-In-Claude-Desktop-01.png)

**先看截图认识界面:**

- **右上角的 `</> Code` tab** (红框) — 这是我们这一课的主战场. 顶部还有 `Chat` 和 `Cowork` 两个 tab, 不要点错.
- **左上角的 `+ New session`** (红框) — 每开一次新会话, 都从这里点.
- 左边栏下方依次是 **Routines** (定时任务, 第 03 课主题), **Customize** (个性化设置), **More** (更多选项). 这一课不展开, 知道位置就行.
- **中间偏下的 `Open folder...` 弹窗** (红框) — 点 `+ New session` 之后会出现, 让你选一个**本地文件夹**. 旁边有个 **Recent** 列表, 列你最近用过的文件夹.
- **左下角的 `Local`** (红框) — 当前 session 跑在哪里的开关. 这一节先认一下位置, 下一节 Exercise 3 会重点讲.
- **`Select folder...` 按钮** (红框) — 点它会弹出系统的"选择文件夹"窗口.

**关于 Code tab 是什么:**

Claude Code 原本是 Anthropic 推出的**命令行 (CLI) AI coding agent**. Claude Desktop 把它做成了图形界面, 集成在这个 Code tab 里, 让不熟悉命令行的用户也能用. 它和 Chat tab 最大的区别是: **Code tab 指向你电脑上的一个具体文件夹**, AI 可以读这个文件夹里的文件, 也可以写 / 改 / 创建文件. 这就是为什么开 Code session 时, 你必须**先选一个文件夹**.

**步骤:**

1. 打开 Claude Desktop, 点顶部中间的 **Code** tab.
2. 在左边栏点 **+ New session**.
3. 这时输入框附近会出现一个**最近用过的文件夹列表** (Recent), 以及一个 **Select folder...** 按钮.
4. 因为你是第一次用这个仓库, Recent 里大概率没有它. 点 **Select folder...**, 弹出系统的文件选择窗口.
5. 在弹窗里浏览到你刚才 clone 下来的 `learn_claude_desktop_basic-project` 文件夹, 选中它.

> **关键点:** Code tab 里**每个 session 都绑定一个文件夹**. 你想换一个项目? 那就再 New session 一次, 选另一个文件夹. 同一个 session 里改文件夹是不行的.

---

### Exercise 3: 配置好 session, 按下回车

**目标:** 把 session 的各项参数调到推荐值, 然后启动它.

![Session 配置栏](./img/02-Use-Claude-Code-In-Claude-Desktop/02-Use-Claude-Code-In-Claude-Desktop-02.png)

选完文件夹后, 输入框下方会出现一整排配置项, 每一个都是一颗"按下去会影响 session 行为的按钮". 我们一项一项看截图里的红框, 边看边讲, 边讲边配.

#### 3.1 `Local` (左下角红框) — Local session vs Remote session

Code tab 开 session 时, 左下角有一个 **Local** 按钮 (你也可以切到 Remote). 对新手来说, 永远先用 **Local**:

- **Local session** — 在**你自己电脑**上跑, 可以读写你本地的文件. 这是我们这一课要用的模式.
- **Remote session** — 在 Anthropic 的**云端机器**上跑, 它**摸不到你本地文件**, 适合做"和当前文件无关的纯思考任务"或者基于 GitHub 仓库的远程作业. 是进阶用法, 这一课不展开.

> **关键点:** Remote 不是 Local 的升级版, 是另一种用途. 想让 Claude 改你本地的代码或文档, 必须用 Local.

**操作:** 确认这里显示的是 `Local`.

#### 3.2 文件夹按钮 (红框, 显示 `learn_claude_desktop_...`)

这就是你刚才在 Exercise 2 里选好的文件夹. 在这里再核对一遍, 没选对就再点一次重选.

#### 3.3 Branch 按钮 (红框, 显示 `02-Use-Claude-Code-In-Clau...`)

Claude Desktop 会自动识别你选的文件夹是个 git 仓库, 在这里让你**选一个 branch**. 默认是当前 checkout 的 branch.

**操作:** 点开下拉, **选 `02-Use-Claude-Code-In-Claude-Desktop`** 这个 branch (我们这一课的官方课程 branch). 如果你 clone 下来默认是 `main`, 一定要切到这个 branch, 否则后面 `/learn-claude-code-in-claude-desktop` 这个 skill 是找不到的 (它只存在于这个 branch 里).

> **关键点:** 不同 branch 在我们这个课程项目里代表**不同的课**, 课的素材、skill、ticket 全在对应的 branch 里. 走错 branch 就是走错教室.

#### 3.4 `worktree` 开关 (红框)

旁边还有一个 **worktree** 开关. 这个概念要单独说一下:

- **Git worktree** 是 git 的一个高级功能, 简单理解就是: 在不切换当前 branch 的情况下, 把另一个 branch checkout 到另一个文件夹里, 形成一个"平行世界". 你的主目录还是 branch A, 但 worktree 里是 branch B, 两边互不打架.
- Claude Desktop 的 worktree 开关, 是为了**同时开多个 session, 而且这些 session 还可能同时改同一个文件**这种情况下用的. 每个 session 一个 worktree, 谁也不会覆盖谁的改动.

**操作:** **作为新手, 一律不要勾 worktree.** 你目前一次只会开一个 session, 用不到平行世界. 等你以后真要并行操作了再回来打开.

#### 3.5 `Accept edits` (左下角红框) — 三种 edit 模式

输入框左下角有个 **Accept edits** 切换. 这是 Claude Code 一个核心安全机制 — 它决定 Claude 修改你文件的时候**要不要先经你同意**. 几种常见模式:

- **Ask (问一下, 默认)** — Claude 每次想改文件都先弹个确认, 你点同意它才改. **新手强烈推荐**, 不会出意外. 我们这门课就一直用这个.
- **Accept edits (自动接受)** — Claude 改完直接就改了, 不问你. 适合你已经非常信任它在做什么, 不想被频繁打断的时候.
- **Plan mode (只规划, 不动手)** — Claude 只会写计划告诉你"我打算这么干", 完全不会修改文件. 适合你想先看清楚它的思路再决定要不要让它动手.

**操作:** 保持默认的 **Ask 模式**. 别去切到 "Auto accept" 之类的, 我们要的就是"每改一次问我一次"的体验.

> **关键点:** 这是你最重要的安全网, 别关. 每次你看到 Claude 提议改文件, 都会有个 `Approve / Reject` 弹窗, 你点 Approve 它才动手.

#### 3.6 模型选择器 (右下角红框, 显示 `Sonnet 4.6 · Medium`)

这是当前 session 用的模型. 默认是 Sonnet, 我们就用 Sonnet — 这是日常推荐的默认值, 既能干活又不费额度. 如果你点开下拉会看到 Opus / Sonnet / Haiku 几档可选, 但这一课先不切, 用默认.

#### 3.7 输入框 + 回车按钮 (红框)

- **输入框** (`Describe a task or ask a question`) — **暂时别打任何东西**, 下一节 Exercise 4 会在这里输入 slash command.
- **回车按钮** (输入框最右边那个箭头) — 等会儿打完命令再按.

**整体提醒:**

这一整排参数是**每开一个新 session 都要设一次**的. 但 Claude Desktop 会记住你最近一次的选择, 下次开 session 默认值通常已经对了, 不用一个一个再调.

---

### Exercise 4: 触发 slash command

**目标:** 用 `/` 唤起命令面板, 找到并选中我们这门课的专属 skill.

![输入 / 触发命令面板](./img/02-Use-Claude-Code-In-Claude-Desktop/02-Use-Claude-Code-In-Claude-Desktop-03.png)

**先看截图认识界面:**

- **左下角的命令弹窗** (红框, 显示 `learn-claude-code-in-claude-desktop`) — 你在输入框打 `/` 时就会立刻弹出来, 这是**命令面板**. 你打的字越多, 它越能精确匹配出对应的 skill.
- **输入框里的 `/learn-claude-code`** (红框) — 注意这里**只打了一半**, 故意不打完. 命令面板会用**模糊匹配**继续筛选.
- **右边的命令描述气泡** (大红框) — 鼠标悬停或键盘选中某个命令时, 右边会弹出这个命令的**详细描述**: "Interactive guided tour for learning Claude Code inside Claude Desktop..." 这告诉你这个 skill 是干嘛的, 该不该用.
- **回车按钮** (右下角红框) — 选好命令、补全完整之后, 点这里把命令发出去.

**关于 slash command 是什么:**

输入框里打一个 `/`, 会弹出一个**命令面板**, 列出当前可用的所有 skill / command. 这些 skill 可能是 Claude Desktop 自带的 (比如 `/help`, `/loop`), 也可能是仓库里**预定义**的 (放在 `.claude/skills/` 目录下).

我们这个仓库就预定义了一个: `learn-claude-code-in-claude-desktop`. 你只要在 session 里打这个命令, Claude 就会**自动**加载我们写好的指导脚本, 当你的私人教练 — 你不用每次都打一大段 "请你扮演一个老师带我学 xxx" 的 prompt.

> **⚠️ 第一条消息的小坑 — 按回车前一定要看!**
>
> 🐣 每开一个**全新**的 Code session, Claude Desktop 需要先**扫描你的文件夹**, 才能识别出仓库里自定义的 skill (也就是 `.claude/skills/` 目录下的那些东西). 这个扫描发生在**你发出第一条消息的那一刻**, 不是你点开 session 的那一刻.
>
> 🥚 于是就出现了一个鸡生蛋蛋生鸡的问题: 如果你的**第一条**消息就是斜杠命令, 那命令面板里可能根本不会显示我们的 `/learn-claude-code-in-claude-desktop` — 因为文件夹还没被读进来, Claude 也就还没看到 `.claude/skills/` 里写了什么. 很多学生第一次用都卡在这里, 以为是 skill 坏了, 其实只是 session 还没"开机"完毕.
>
> 🪄 **解决办法:** 把第一条消息换成一句"热身话", 让 Claude 先把文件夹扫一遍. 直接发这一句就行:
>
> ```
> who are you? answer me in one sentence.
> ```
>
> 它就一句话回复你, 几乎不费 token, 但能强制触发那次"读取". 从**第二条**消息开始, `.claude/skills/` 下所有 skill 都会老老实实出现在 `/` 命令面板里, 包括我们一会儿要用的那个. ✅

**步骤:**

1. 把光标放进输入框 (`Describe a task or ask a question`).
2. 打一个英文斜杠 `/`. 你会发现**立刻弹出一个命令面板**, 列出当前 session 可以用的所有 skill / command.
3. 继续打字: `/learn-claude-code` (**故意不打完整**). 命令面板会做**模糊匹配**, 把名字里包含 `learn-claude-code` 的命令都筛出来. 这里你会看到 `learn-claude-code-in-claude-desktop` 这一项.
4. 鼠标悬停或键盘上下键选中这一项时, 右边会弹一个**描述气泡**, 告诉你这个 skill 是干什么的.
5. 按 **Tab** 键 (或者鼠标点这条命令), 它会自动补全成完整的 `/learn-claude-code-in-claude-desktop`.
6. **现在按回车**把命令发出去.

**你会注意到:**

- `/` 命令面板是**模糊匹配**的, 不是前缀匹配. 你打 `learn-claude` 也能找到, 不一定非要从头敲.
- 每个命令都有**描述气泡**, 这是你判断"该不该用这个命令"的关键依据.
- 命令支持**带参数**. 你可以打完 `/learn-claude-code-in-claude-desktop` 后面再加自然语言, 比如 `/learn-claude-code-in-claude-desktop talk to me in english`, 命令和参数会一起发给 Claude.

> **关键点:** Slash command 是 Claude Desktop 让"重复 prompt"变得可复用的核心机制. 一个 `/` 就召出整套指令.

---

### Exercise 5: 完成命令, 进入互动学习, 顺便看懂用量仪表盘

**目标:** 让 `/learn-claude-code-in-claude-desktop` 真正跑起来, 同时学会看右下角那个**小圈圈仪表盘**.

![命令执行后的学习清单](./img/02-Use-Claude-Code-In-Claude-Desktop/02-Use-Claude-Code-In-Claude-Desktop-04.png)

**先看截图认识界面:**

- **顶部的命令气泡** (红框, 显示 `/learn-claude-code-in-claude-desktop talk to me in english`) — 你刚才发出去的完整命令. Claude Desktop 把 slash command 部分做成了一个"胶囊", 后面跟的是你顺手加的自然语言参数.
- **中间的 Claude 回复区** (大红框) — Claude 加载了三篇文档 (`Read 3 files`), 提示了文档 01 和 02 内容重复, 然后**自动生成了一份学习清单**, 分成 Stage 1 (Getting Started)、Stage 2 (Core Workflow Features)、Stage 3 (Advanced).
- **右下角的用量面板** (大红框) — Context window、Plan usage (5-hour limit、Weekly · all models、Weekly · Claude Design、Sonnet only) 等几个槽位.
- **最右下角的小圈圈图标** (红框, `Sonnet 4.6 · Medium` 旁边那个旋转的圆) — 这就是**用量仪表盘的入口**. 平时它显示成一个简单的圈, 颜色和填充比例会随着用量变化, 你**点一下**它, 上面那个详细面板就会展开.

**步骤:**

1. 命令发出去之后, Claude 会先告诉你 "Let me load the three reference docs now.", 然后你会看到一行 `Read 3 files`. 这表示 Claude 正在加载 `.claude/skills/learn-claude-code-in-claude-desktop/reference/` 下面的三篇官方文档.
2. 接着它会输出一份**学习清单**, 像截图里那样分成几个 Stage:
   - Stage 1 — Getting Started (Desktop app 是什么, 三个 tab 区别, 安装与登录, 第一次 session)
   - Stage 2 — Core Workflow Features (Permission modes, diff view, 添加 context, parallel sessions, side chat...)
   - Stage 3 — Advanced (Routines / scheduled tasks, local vs cloud, worktree, permissions, missed runs)
3. Claude 会问你: 想从哪一项开始? 想循序渐进, 还是直接跳到某个主题?
4. **你想怎么学就怎么聊**. 你可以说 "从 1.1 开始, 一项一项讲", 也可以说 "跳到 2.5 parallel sessions, 重点讲这个", 还可以说 "你直接讲讲 worktree 是怎么回事", 完全自由.
5. 聊完一项, Claude 会问你 "继续下一项, 还是先停下来动手试一下?" — **如果你想动手, 就真的去动手**. 比如它讲到 "你可以拖拽文件到输入框", 你就去拖一个试试; 讲到 "Plan mode 是什么", 你就切到 Plan 模式发一个任务看看 Claude 是不是真的不动手只规划.

**重点解读: 右下角的 token 用量仪表盘**

截图右下角那个大红框, 是**这一课最容易被忽视、但你一定要学会看**的东西. 点最右下角那个小圈圈, 弹出来的面板里有几个槽:

- **Context window** `30.7k / 200.0k (15%)` — 当前对话占用上下文窗口的比例. 这个 session 里你已经聊了 30.7k tokens, 总共可以聊 200k. 到了 90% 以上时 Claude 会自动 compact (把历史压缩), 你不用手动管.
- **5-hour limit** `2% · resets 4h` — 滚动 5 小时内的用量, 用到 100% 就会暂时被限速, 还有 4 小时重置.
- **Weekly · all models** `16% · resets 2d` — 一周内所有模型加起来的总用量, 2 天后重置.
- **Weekly · Claude Design** `0%` — 这是 Anthropic 给某些"高端模型"单独设的周度配额 (具体显示什么取决于你的订阅级别).
- **Sonnet only** `0% · resets 2d` — 单独针对 Sonnet 模型的额度槽.

看的方式很简单: **哪个槽接近 100%, 你就知道你接下来要被限速在哪一档**.

**你会注意到:**

- 这个仪表盘是**所有 Code session 都共享**的. 你今天在仓库 A 用了一上午, 切到仓库 B 开 session, 用量还是同一个池子.
- 不同订阅级别 (Pro / Max / Team / Enterprise) 这几个槽的额度天差地别. 学着看自己实际的槽, 比看别人秀的数字更有用.
- **不要焦虑 Context window 那个槽** — 它指的是"当前对话"用了多少, 不影响你的订阅额度. 真正影响订阅的是下面那几个 Weekly / 5-hour 槽.

> **关键点:** 养成一个习惯: 每开新 session 之前, 瞄一眼右下角的圈圈, 心里有数. 这比聊到一半被弹窗"你的额度已用完"要从容得多.

**右上角那几个小图标:**

截图右上角还有几个未标注的小按钮 (比如笔记本图标, 侧栏切换). 这些是**我们故意没展开讲**的, 留给你自己探索. 你可以挨个点点看, 都没破坏性. 探索新工具最有效的方式就是"乱点", 反正坏不了.

---

## 回顾总结

这一课我们做了几件事:

- 把课程仓库 clone (或 fork + clone) 到本地, 让 Claude Desktop 有了"可以指着干活的文件夹"
- 在 Code tab 里完整开了一个 session, 学会了选 **Local mode**, 选文件夹, 选 **branch**, **跳过 worktree**, 用默认的 **Ask** accept edits, 用默认的 **Sonnet** 模型
- 学会了用 **slash command** 触发预定义 skill, 利用模糊匹配快速找到目标命令
- 读懂了右下角的**用量仪表盘**, 知道 context window 和 plan usage 各几个槽都代表什么

到这里, 你已经掌握了 **Claude Code in Claude Desktop 80% 的日常操作**. 剩下的高级功能 (parallel sessions, worktree, routines, plan mode...) 都可以通过 `/learn-claude-code-in-claude-desktop` 这个 skill 边学边练.

---

## 导师寄语

**为什么这一课很重要:**

第 01 课你已经学会装 Claude Desktop, 也认识了主界面. 但说实话, 真正让 Claude Desktop 比"网页版"高一个段位的, 不是 Chat tab, 也不是 Projects, 而是**这个 Code tab**. 它把 Claude 从"一个会聊天的 AI"变成"一个能动你电脑上文件的 AI 助理". 这个跃迁, 比你想象的大很多.

很多人卡在 Code tab 不敢用, 不是因为它真的难, 而是初次打开时**那一堆配置选项**让人犯怵: Local 还是 Remote? Branch 选哪个? Worktree 是什么鬼? 这一课的核心目的就是把这些"看起来很高级其实新手都该用默认"的选项一次性讲明白, 让你以后能"闭着眼"快速开 session.

**我希望你记住的:**

- **Code tab 不是给程序员用的** — 它给任何想让 AI 操作本地文件夹的人用. 整理资料, 维护笔记, 批量改文件, 都是它的用武之地, 不一定非要写代码.
- **slash command 是 Claude Desktop 真正的生产力** — 与其每次都打长 prompt, 不如把你常用的 prompt 写成 skill 放在仓库里, 一个斜杠就召唤出来. 你可以自己写, 也可以用别人写好的 (像今天这个).
- **用量仪表盘一定要会看** — 多看几次你就有"额度直觉", 知道什么任务该用哪个模型, 什么时候该停下来等重置, 不会再被"突然用不了"打懵.
- **永远先用 Ask accept-edits** — 自动接受看着省事, 但你失去对 AI 的"刹车". 信任是慢慢建立的, 不是一开始就全交出去.

**下一步:**

完成这一课的所有 exercise 之后, 在 `/learn-claude-code-in-claude-desktop` 这个 skill 里**至少深聊 3-4 个主题** — 不需要全部聊完, 但至少要聊到你**亲手在 Claude Desktop 里完成过一次**它讲到的某个操作 (比如手动拖拽一个文件进输入框, 切一次 Plan 模式, 看一次 diff). 真正掌握一个工具不是看会的, 是用会的.

第 03 课我们会讲 **Routines / scheduled tasks**, 让 Claude 像"闹钟"一样定时帮你跑任务. 在那之前, 把今天这套基本功练熟.

---

## 速查

**仓库地址:**

```
https://github.com/MacHu-GWU/learn_claude_desktop_basic-project
```

**本课对应 branch:**

```
02-Use-Claude-Code-In-Claude-Desktop
```

**本课对应 slash command:**

```
/learn-claude-code-in-claude-desktop
```

**Session 默认推荐配置:**

- Mode: **Local**
- Branch: 当前课程对应的 branch
- Worktree: **不勾选**
- Accept edits: **Ask** (默认)
- Model: **Sonnet** (Medium)

**用量仪表盘入口:**

- 输入框右下角, 模型名旁边的**小圈圈图标**, 点开看 Context window + Plan usage 几个槽

**关键文件 / 目录:**

- `.claude/skills/learn-claude-code-in-claude-desktop/SKILL.md` - 本课对应的 skill 定义
- `.claude/skills/learn-claude-code-in-claude-desktop/reference/` - skill 调用的三篇官方文档
