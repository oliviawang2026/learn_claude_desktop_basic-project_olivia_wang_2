# 第 03 课 - 用 Claude Code 规划下学期

> 第 01 课你装好了 Claude Desktop, 第 02 课你学会了在 Code tab 里开 session, 用 slash command. 这一课, 我们用 Claude Code 干一件**真有难度**的事情 — 给一个真实大学生规划下个学期的选课, 同时偷偷教会你**用 AI 处理信息工作的通用方法论**.

---

## 概述

前两课我们一直在"看 UI", "认按钮". 但你要知道, Claude Desktop 真正的价值不在 Chat tab 里那种"我们随便聊点啥", 而是在 Code tab 里**让 Claude 读你电脑上的文件, 然后写出新的文件**. 这一课, 我们就把这件事真刀真枪地用一次.

那做点什么呢? 我们故意挑了一件**对学生群体来说真实而棘手**的事情: **大学选课**.

为什么选这个? 因为它远不是"打开课程表勾几门课"那么简单. 选课需要把**学校官方要求、专业方向、你已经上过的课、你的职业目标、未来可选的课**这些信息全部拼起来, 然后做出权衡. 而且很可能你**自己的目标都是模糊的**, **你对每门课到底学什么也是误解的** (光看课名根本不准), **你的硬性要求和 GPA 之间可能还得做取舍**. 这种"信息多、变量多、决策点多、还容易自己骗自己"的事情, 恰恰是 AI 能帮上最大忙、也最能体现 Claude Code 价值的场景.

但**注意**: 这一课的标题是"规划下学期", 但**它真正的内容是"用 AI 处理信息工作的方法论"**. 选课只是一个**载体**. 你学完之后, 这套同样的思路能用在: 选研究生项目、规划求职申请、整理研究材料、做产品调研 — 任何"输入信息 → 决策 → 输出结构化报告"的事情.

## 学习目标

不管你做什么信息工作, 真正的方法论就**四步**, 这一课我们就用选课这个例子, 把这四步全部走一遍:

1. **定义信息** — 想清楚你要做的这件事, **到底需要哪几类信息**? 缺一不可的是哪几块?
2. **准备信息** — 这些信息要以**什么形式、什么质量**喂给 AI? 一句话糊弄过去 vs. 一份整理过的文档, 出来的结果天差地别.
3. **明确输出** — 你想让 AI 给你一份**什么样**的产出? 一个简单回答? 一份决策报告? 一组结构化文档?
4. **决策逻辑** — AI 怎么从输入推到输出? 中间的**判断框架是什么**? 这个框架是 AI 自己编的, 还是你 (或者一个领域专家) 事先想清楚的?

学完这一课, 你将:

1. 看懂"为什么准备好的输入比 prompt 本身还重要"
2. 学会用一个**预定义好的 skill** (`/course-advisor`) 跑完一次复杂的多轮分析
3. 亲眼看到一份**专业的、结构化的、可以拿去和学校 advisor 讨论**的选课报告是怎么从一堆原始文档生成出来的
4. 把这套四步方法论**迁移**到你自己的下一个信息工作任务上

## 前置要求

- 已经完成了**第 01、02 课**, 在 Claude Desktop 里能熟练开一个 Local Code session
- 已经在这个 repo 的 `03-Plan-Your-Semester-With-Claude-Code` branch 上开 session (切错 branch 这门课用的 skill 也加载不到)
- 推荐用 **Claude Opus** + extended thinking, 因为这是一个**复杂的多步推理任务**. 如果额度紧张, Sonnet 也能跑

## 你将完成

完整跑一遍 `/course-advisor` 这个 skill, 用一个真实的 UPenn 电子工程大一学生的案例作为输入, 得到一整套**结构化的选课规划文档** — 包括决策报告、学生 profile、候选课程池、面向 AI 时代的课程参考分析、给学校 advisor 的邮件草稿. 看完之后你会清楚地知道"原来 AI 干这件事可以干到这个程度".

---

## 动手练习

### Exercise 1: 认识 `/course-advisor` 这个 skill

**目标:** 在动手之前, 先理解我们要跑的这个 skill **不是一个普通 prompt**, 而是一个**领域专家被封装成的 AI agent**.

**这个 skill 是什么:**

在 [.claude/skills/course-advisor/SKILL.md](.claude/skills/course-advisor) 里, 我们封装了一个叫 `course-advisor` 的 skill. 它干一件事: **辅助学生做选课决策**.

但它**不只是**让 AI"帮你看看选什么课". 它是**导师把自己多年来的选课经验** — 哪些信息必须先搞清楚、什么情况下该跟 advisor 沟通、怎么判断一门课在 AI 时代是不是还值得花时间、目标不清楚时怎么用对话引导学生 — 全部**蒸馏并封装**进了一个 AI agent. 你打一个 `/course-advisor`, 这套经验就接管这次对话, 按一套严谨的流程往下推.

**它的核心理念: 把输入信息分成四大块**

这是整个 skill 的骨架. 它要求学生提供 (或者帮学生从对话里挖出) 这四类信息:

1. **背景信息 (Profile)** — 学校、专业、入学和毕业时间、目前所在的阶段、职业目标、其他目标 (冲 GPA 优先? 学真东西优先?)、地理位置
2. **专业选课要求 (Degree Requirements)** — 学校官方的专业选课指南和硬性要求
3. **已经选过的课 (Completed Courses)** — 之前每一学期上过的课
4. **可选的课程 (Course Pool)** — 未来 (或者当下可选) 的所有课程列表 + 简介

> **关键点:** 这套划分不是凭空来的. 它对应了**任何"基于现状做规划"类决策的通用结构**: 你是谁 + 规则是什么 + 你已经走到哪 + 你接下来可以走的路有什么. 选课只是这个结构的一个具体实例.

**Skill 接下来做什么:**

拿到这四类信息之后, AI 会:

- 用导师的**分析与决策框架**, 围绕学生的**职业目标**反推每一门课的价值
- 考虑 AI 时代特殊的判断维度 — 比如**一门课是否可以靠 AI 自学搞定** (不依赖昂贵实验设备), 那它的"必须去课堂"权重就会下降
- 在限制条件下做组合优化
- 把**自己也拿不准的信息**标记出来, 甚至帮学生**起草一封给学校 advisor 的邮件**去确认
- 主动指出学生**可能误解的地方** — 比如某门课的名字听上去和它实际教的内容差很多
- 最后生成一整套**结构化的选课建议报告 + 辅助材料**

> **关键点:** 这就是为什么我们说 "选课只是载体". 这套"封装领域专家 → AI 走流程 → 输出结构化产出"的模式, 你以后做任何复杂决策任务都可以套.

---

### Exercise 2: 看一遍真实案例的输入信息 (四份文档)

**目标:** 在动手跑之前, 你先看看一个**像样的输入**长什么样. 这非常重要 — 输入的质量直接决定输出的质量.

**案例介绍 (匿名化):**

我们准备好了一个真实学生的案例, 姓名情况都做了脱敏, 但不影响结论. 简短版本: 他是 **UPenn (宾夕法尼亚大学) 工程学院、电子工程 (EE) 专业、刚从大一升大二**. 由于纯 EE 就业方向偏窄 (集中在半导体硬件), 他希望往 EE + 软件 / AI 的方向走. 而且因为大一选课时对自己兴趣理解还不准, 选了一些 Mechanical 方向的课, 现在要做一些调整切回 EE 主线.

下面这四份文档就是按"四大块"准备好的输入:

#### 输入 1: 背景信息 (Profile)

[examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/01-John-Doe-UPenn-EE-Professional-Development-Plan.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/01-John-Doe-UPenn-EE-Professional-Development-Plan.md)

简介 (建议你点进去亲自读一遍): 学生基本资料 + 他的"职业定位文档" — 把目标说成"EE 基本盘 + 软件 + AI/ML 三层结构", 给出了目标公司画像、目标岗位类型、不感兴趣的方向, 以及一段对"大一选错方向需要补救"的自我反思.

> **关键点:** 这份文档**不是一开始就存在的**. 它是学生先和一个 AI 长聊几轮自己的情况, 让 AI 把对话**整理成一篇正式文档**. 也就是说, **写一份好的 Profile 本身就是一个 AI 辅助的任务**.

#### 输入 2: 专业选课要求 (Degree Requirements)

[examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/02-Degree-Concentrations.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/02-Degree-Concentrations.md)

简介: UPenn EE 专业的官方 Degree Concentrations 文档, 列出几个方向 (比如 nanodevices、power & energy、signal processing 等) 各自要求的核心课和选修课组合.

> **关键点:** 这份是从**学校官网下载下来的**, 然后丢给 AI 整理成结构化 markdown. 文档里有原始链接, 但**链接随时会失效** — 重点是**信息本身已经被你"接到"本地了**, 之后 AI 不需要再去网上 fetch.

#### 输入 3: 已经上过的课 (Completed Courses)

[examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/03-Penn-Engineering-Freshman-Year-Completed-Courses.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/03-Penn-Engineering-Freshman-Year-Completed-Courses.md)

简介: 学生大一上下两个学期已经修完的所有课, 课号 + 课名 + 分类 + 学分.

> **关键点:** 这份同样是从学校的 Path@Penn / 成绩单截图整理出来的. 整理得**整齐**, AI 才能准确地知道"哪些先修要求已经满足、哪些方向已经走偏".

#### 输入 4: 未来可选的课程池 (Course Pool)

[examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/04-Course-Catalog-Electrical-Engineering-BSE.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/04-Course-Catalog-Electrical-Engineering-BSE.md)

简介: UPenn EE BSE 项目的完整 Course Catalog — 所有可选课程的课号、课名、学分、简短描述. 一两百门, 很长.

> **关键点:** 这种"大表"才是 AI 真正能帮你筛选的素材. 你**别让 AI 上网现抓** — 它会消耗大量 token 而且不稳定. **先把它整理到本地**, AI 一次性吃进去, 推理过程才稳.

**这一节最该记住的一句话:**

这四份文档**没有一份是天上掉下来的**. 学生自己 (在 AI 辅助下) 把每一份都整理出来, 才能进到下一步. **准备输入是这整件事一半的工作**. 想偷懒跳过这一步、直接打开 Claude 说"帮我选下学期的课", 你拿到的就是水分极大的废话.

---

### Exercise 3: 跑一次 `/course-advisor`

**目标:** 用上面这四份输入, 真的跑一遍 skill, 看 AI 是怎么和你 back-and-forth 走完整套流程的.

**步骤:**

#### 3.1 进入 session

按第 02 课学到的流程: Code tab → New session → 选这个 repo → branch 切到 `03-Plan-Your-Semester-With-Claude-Code` → Local 模式 → 不勾 worktree → Accept edits 用默认的 Ask → 模型**建议 Opus** (复杂多步推理).

#### 3.2 打命令

在输入框打:

```
/course-advisor
```

按回车. 不需要带任何参数.

#### 3.3 看 AI 的开场白

AI 第一次回复会包含: 这个 skill 是干什么的, 推荐用 Opus + extended thinking, 怎么递交信息 (推荐丢文件 + 给路径), 一份 7 项的 intake checklist, 以及"准备好了就告诉我".

**你这时**还**不要急着回复信息**, 先把它说的话读一遍. 这是 skill 在做"对齐预期" — 它告诉你"接下来我会问你这些, 你心里先有个数".

#### 3.4 回复信息源

把那四份文档以**路径**的形式喂给它. 直接回复 (中文回复也可以, AI 会自动用中文继续):

```
我的信息都在这里, 麻烦你读一下:

- 背景信息 (Profile): examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/01-John-Doe-UPenn-EE-Professional-Development-Plan.md
- 专业选课要求 (Degree Requirements): examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/02-Degree-Concentrations.md
- 已经选过的课 (Completed Courses): examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/03-Penn-Engineering-Freshman-Year-Completed-Courses.md
- 可选课程池 (Course Pool): examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/04-Course-Catalog-Electrical-Engineering-BSE.md

请用中文继续.
```

#### 3.5 经历"消除歧义"阶段

接下来 AI 不会立刻给你结论. 它会:

- **读完这几份文档** (你会看到 Read 工具调用)
- 把**它觉得不清楚的事情**一次性列给你, 让你确认或补充 — 比如 "学生说目标是 EE+ 软件 + AI, 那他对学硬件本身有多少长期兴趣?", "Path@Penn 上显示的某门课, 这学期还开不开?"
- 在你回复后, 它可能还会再问一两轮

**这是这一课最重要的一段体验** — 看看 AI 是怎么**主动消除歧义**的, 而不是上来就猜.

#### 3.6 看 AI 跑分析框架

确认完信息之后, AI 会按 skill 里预定义的**多阶段分析框架**往下推 — 拆分硬性要求、对照已修课、围绕职业目标筛选课程池、做组合优化、标出 uncertainty、起草给 advisor 的邮件...

你这时候**不需要干预**, 让它跑就行. 这是 skill 的"自动驾驶"段.

#### 3.7 接收结构化输出

跑完之后, AI 会**写一组文件**到磁盘上, 然后告诉你各自的路径 + 简短摘要. 你会看到一连串 Write 工具调用 — 这才是 Claude Code 和 Chat tab 最大的区别: **它真的会在你的硬盘上落下文件**.

---

### Exercise 4: 阅读案例输出, 理解"一份合格的产出长什么样"

**目标:** 看一遍我们已经跑出来的成品, 重点不是看选课结论, 而是看**输出的结构、密度和取舍**.

跑完之后 AI 会输出**六份**结构化文档. 我们这里已经把跑好的版本放进 repo 里供你阅读:

[examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output-cn/](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output-cn/)

每一份扮演的角色不一样, 我们一份一份过:

#### [01-decision-report.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output-cn/01-decision-report.md) — 决策报告 (主菜)

简介: 给学生看的**主报告**. 包含推荐的下学期课表 (主方案 + 备选方案)、每门课的推荐理由、风险点、和职业目标的对应关系. **这是你看完一定要读的那份**.

#### [02-student-profile.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output-cn/02-student-profile.md) — 学生画像

简介: AI 在读完输入之后, 把它对这个学生的理解**重新结构化**写出来. 用途是**让学生确认 "你眼中的我是不是真的我"** — 如果画像跑偏了, 后面所有决策都不可信.

#### [03-course-pool.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output-cn/03-course-pool.md) — 候选课程池摘要

简介: 把原始的一两百门 catalog **筛选+分类**到几十门候选课, 每门附带"为什么入围"的一句话理由. 让你看到 AI 的"候选名单", 而不是只看到最终的"录取名单".

#### [04-course-reference.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output-cn/04-course-reference.md) — 课程参考分析 (AI 时代视角)

简介: 针对候选课里关键的几门, 给出**AI 时代特有的判断** — 这门课在 2026 年的真实价值是什么? 多少能靠 AI 自学? 多少必须靠课堂 + 实验室? 该不该交学费上这门?

#### [05-advisor-message-draft.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output-cn/05-advisor-message-draft.md) — 给 advisor 的邮件草稿

简介: 一封**直接可以发**的英文邮件, 列出 AI 在这次规划里**搞不清楚、需要学校官方确认**的问题. 学生只要复制粘贴改个抬头就能发出去.

#### [assumptions-and-uncertainties.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output-cn/assumptions-and-uncertainties.md) — 假设与不确定性清单

简介: AI **诚实地标出来**: 这次推荐用到的假设有哪些? 哪些信息它其实在猜? 这是**对自己输出的元注释**, 让学生知道结论的"置信度地图".

> **建议:** 至少把 `01-decision-report.md` 和 `assumptions-and-uncertainties.md` 完整读一遍. 前者让你看到"成品长啥样", 后者让你看到"AI 自己怎么标注自己的不确定性" — 这是判断一个 AI 输出是否可信的核心信号.

---

## 回顾总结

我们这一课**表面上**做了一件事: 跑了一次 `/course-advisor`, 帮一个 UPenn EE 大二学生规划下学期选课.

但**真正发生**的事情有四件:

- 我们看到了一个"封装领域专家"的 skill 是什么样子的 — 不是"一个 prompt", 而是一整套**带流程、带阶段、带框架、带产出格式**的 agent.
- 我们看到了"准备输入"本身就是一个**单独的工作量**. 那四份输入文档, 没有一份是天生存在的, 都是学生 (在 AI 辅助下) 一份一份整理出来的. 输入的质量决定输出的质量.
- 我们看到 AI **不会立刻给答案**, 而是先**消除歧义**、再**按框架推理**、最后**落地成多份结构化文档**. 这套节奏才是处理复杂信息工作的正确节奏.
- 我们看到了 Claude Code 和 Chat tab 的根本区别: 它**真的在你硬盘上写文件**. 输出不是聊天气泡里的一段文字, 而是你可以转发、可以打印、可以下次直接复用的结构化产物.

---

## 导师寄语

**为什么这一课比前两课重要得多:**

01、02 课我教你**怎么用工具**. 这一课我教你**怎么用 AI 工作**. 这是两个截然不同的能力, 后者比前者价值大十倍.

99% 的人用 Claude 的方式是: 打开聊天框 → 打一段话 → 看 AI 回复 → 不满意 → 再聊一段 → 关掉. 这种用法跟"用 Google 搜东西"在层次上是一样的. 没有什么高级的.

而**真正能让 AI 替你干活**的, 是这一课展示的范式:

1. **想清楚要解决的事情需要哪些信息**
2. **把这些信息以 AI 能消化的形式准备好** (这一步本身就该用 AI 辅助)
3. **预先想好你要 AI 输出的格式** (越具体越好, 别说"帮我看看", 要说"给我一份决策报告 + 一份候选课程池 + 一封 advisor 邮件")
4. **让 AI 按一套**事先**想清楚的框架**走完, 而不是即兴发挥**

这套四步, 你能不能用在选课上? 能. 能不能用在选研究生项目上? 能. 能不能用在求职准备上? 能. 能不能用在调研一个商业问题上? 能. **任何信息密集型的决策任务都能用**. 选课只是我们今天用来教这套思路的一个特别合适的载体 — 因为对学生群体来说它**既现实又棘手**.

**我希望你记住的几件事:**

- **AI 是导师的放大器, 不是替代品.** `/course-advisor` 这个 skill 之所以好用, 是因为有人 (我) 把多年的选课经验提前蒸馏到了 skill 里. AI 在做的事情其实是"用一个经验丰富的导师的思路, 对你的输入做处理". 你以后用别人的 skill, 实际上是在借用人家的经验.
- **输入的质量决定输出的质量.** 别糊弄输入. 与其抱怨 "AI 回答得很泛", 不如先看自己给的输入是不是也很泛.
- **AI 的"消除歧义"阶段是个礼物.** 它问你的问题, 90% 你自己之前也没认真想过. 答完这些问题, 不管 AI 给的结论是不是有用, **你对自己的事情已经比之前清楚多了**.
- **结构化输出 > 一长串文字.** 让 AI 写"五份不同用途的文档"远比让它写"一段长长的总结"有用. 因为多文档结构强迫它把不同维度的内容分开整理, 也方便你以后**复用**其中某一份.
- **Skill 是可以自己写的.** 这个 `/course-advisor` 不是 Anthropic 内置的, 是我们写的. 等你看明白了它的结构, 你自己也可以把"你的某个领域专长"封装成一个 skill 给别人用. 这才是 AI 时代真正的"知识产品化".

**下一步:**

跑完这一课之后, 找一件**你自己生活里类似难度**的信息工作 — 选研究生项目、规划求职申请、给自己做一个学习计划、调研一个你想入的行业 — 套用今天学到的**四步法**自己跑一遍. 你可以用 `/course-advisor` 当模板看, 也可以直接打开 Claude Code 用普通对话走完, 但是**这四步**不能省.

记住: **你跟 Claude 聊天聊得再多, 不会让你比别人强. 真正会用它处理信息工作的人, 才是这个时代真正的"AI 原住民"**.

---

## 速查

**本课对应 branch:**

```
03-Plan-Your-Semester-With-Claude-Code
```

**本课对应 slash command:**

```
/course-advisor
```

**推荐 session 配置:**

- Mode: **Local**
- Branch: `03-Plan-Your-Semester-With-Claude-Code`
- Accept edits: **Ask** (默认)
- Model: **Opus** + extended thinking (复杂推理任务). Sonnet 也行, 节省额度
- Worktree: 不勾

**四类输入信息 (套用任何信息工作):**

- 背景信息 (Profile)
- 规则 / 硬性要求 (Requirements)
- 已有进度 (Completed / Done)
- 可选项 (Pool / Options)

**四步方法论 (本课真正的主线):**

1. 定义信息
2. 准备信息
3. 明确输出
4. 决策逻辑

**案例输入文档:**

- [examples/.../01-John-Doe-UPenn-EE-Professional-Development-Plan.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/01-John-Doe-UPenn-EE-Professional-Development-Plan.md)
- [examples/.../02-Degree-Concentrations.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/02-Degree-Concentrations.md)
- [examples/.../03-Penn-Engineering-Freshman-Year-Completed-Courses.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/03-Penn-Engineering-Freshman-Year-Completed-Courses.md)
- [examples/.../04-Course-Catalog-Electrical-Engineering-BSE.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/04-Course-Catalog-Electrical-Engineering-BSE.md)

**案例输出 (推荐阅读):**

- [examples/.../output-cn/](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output-cn/)
