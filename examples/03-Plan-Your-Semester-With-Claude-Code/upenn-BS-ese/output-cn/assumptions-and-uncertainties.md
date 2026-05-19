# 假设与不确定性清单

> 生成时间：2026-05-19 19:22
> 本文件列出 AI 在制定方案时使用的每一个假设，以及尚未验证的不确定性。**所有 ⚠ 标记的假设都应该在导师那里确认**。

---

## A. 学分映射类假设

### A1 ⚠ MEAM 1010 可以替代 ESE 1110
- **依据：** Catalog 脚注 "If [ESE 1110] not taken freshman year, it must be replaced by another department-approved engineering course." MEAM 1010 是 Penn Engineering 内 1000-level 工程课。
- **不确定来源：** 没有明文清单说哪些课算 "department-approved"。
- **如果错了：** John 需要补一门额外的工程入门课，约 1 CU。
- **建议：** 在 advisor 邮件第 1 个问题里确认。

### A2 ⚠ MEAM 2010 可以做 Professional Elective（Math/Sci/Eng Elective 子项）
- **依据：** MEAM 2010 是 2000-level engineering 课，catalog 的 Professional Electives 说 "At most, two freshman-level (1000-level) engineering courses may be used as a Professional Elective"，因此 2000-level 没问题。
- **不确定来源：** 是否会和 ESE Intermediate Elective 要求冲突。
- **如果错了：** 需要再修 1 CU 工程选修。

### A3 ⚠ MATH 2400 满足 ESE 2030（Linear Algebra）要求
- **依据：** Catalog 明确写 "ESE 2030 Mutually Exclusive: MATH 2400"，意味着只需修其一。
- **不确定来源：** Mutually exclusive 不等于 "MATH 2400 满足 ESE 2030 要求"——可能学校期望 EE 学生修 ESE 2030（专为工程设计的线代）。
- **如果错了：** John 还要再修一门线代（ESE 2030 或 MATH 3120），约 1 CU。

### A4 ⚠ MATH 1400 已通过 placement / 高中 AP
- **依据：** John 修过 MATH 1410，而 1410 的先修是 1400。
- **学生回复确认：** John 表示**没有 AP 学分**。所以最可能是 Penn placement test 通过。
- **不确定来源：** Placement 是否给"课程学分"还是仅给"先修资格"。如果只给资格，**MATH 1400 的 1 CU 学分要在某处补**。
- **如果错了：** John 需要补 MATH 1400（1 CU），整个数学链可能要重审。
- **建议：** Advisor 邮件第 2 个问题确认。

### A5 ⚠ WRIT 0280 满足"4 门 Social Sci/Humanities 中的 Writing Seminar 子要求"
- **依据：** Catalog "Must include a Writing Seminar (a list of approved Writing Seminars can be found in the SEAS Undergraduate Handbook)." WRIT 0280 是 Penn 的标准 Writing Seminar 课。
- **如果错了：** John 要再修一门指定的 Writing Seminar。

---

## B. 先修链与课程开课假设

### B1 ⚠ ESE 3060 的 prereq "ESE 2000 OR CIS 4210" 实际指代线性代数 / 同等
- **依据：** Catalog 没有 "ESE 2000" 这门课。猜测是 ESE 2030 的笔误，或者代指任何 ESE 2000-level 数学/编程基础课。
- **不确定来源：** 不知道这个 prereq 的真实指代。
- **如果错了：** John 可能不能在 Fall 2027 修 ESE 3060，整个 DS Concentration 进度受阻。
- **建议：** Advisor 邮件第 3 个问题确认。

### B2 ⚠ ESE 4020 在 Spring 学期开课
- **依据：** Catalog 没列学期。常见 Statistics for DS 类课程多在 Spring 开。
- **如果错了：** 如果只 Fall 开，Plan A 的 Spring 2028 需要重排。
- **建议：** Advisor 或 PennCourse 处确认。

### B3 ⚠ ESE 3050 学期不明（catalog 未列）
- **依据：** Catalog 只写了 prereq，没列学期。
- **如果错了：** Spring 2028 候选需替换。

### B4 ⚠ ESE 5140 GNN 的 prereq 推断
- **依据：** catalog 没明列先修。推断需 ESE 3060（DL 基础）+ 线代扎实。
- **如果错了：** John 可能需要更多 DL 先修课，影响 Fall 2028 排课。

### B5 ⚠ Concentration 课程与 Advanced Electives **是否允许双重计算**
- **依据：** Catalog 的 Advanced Electives 列表里包含 ESE 3060、ESE 5140 等 Concentration 课，常见学校允许"Concentration 课同时计入 Advanced Electives"。
- **不确定来源：** 没有官方明文。如果不允许双重计算，需要再修 2 门 Advanced Electives。
- **影响：** **巨大**——决定 2 CU 还是 4 CU 的额外课。
- **建议：** Advisor 邮件第 4 个问题确认，**优先级最高**。

### B6 ⚠ ESE 4020 是否算 Advanced Elective
- **依据：** Catalog 的 Advanced Electives 列表里 **没有 ESE 4020**。但它是 Concentration 必修。
- **不确定来源：** 这门课是否被允许同时算 Advanced Elective。
- **如果错了：** 需多修 1 门 Advanced Elective。

---

## C. Design 与 Project 要求

### C1 ⚠ Senior Design（ESE 4500 + 4510）是 Design and Project Courses 类别下的全部要求
- **依据：** Catalog 的表格里 ESE 4500/4510 是仅有的明确 1 CU 单位的项目课，其他（ESE 2900/2910、ESE 3190、3360、3500、4210、BE 4700）多为"—"单位。可能它们是可选项目课，而非必修。
- **不确定来源：** "Design and Project Courses" 类别要求不清楚（多少 CU、是否必修一门项目课额外项目）。
- **如果错了：** John 可能要在 Senior Design 之外再修一门项目课（ESE 2900/2910 等）。
- **建议：** Advisor 邮件第 5 个问题确认。

---

## D. 时间表 / 操作类不确定

### D1 ⚠ Fall 2026 / Spring 2027 具体上课时间未知
- **影响：** 无法做时间冲突检测。
- **缓解：** John 在 Path@Penn 注册前自行确认。

### D2 ⚠ Plan B 的 CIS 5450（Big Data Analytics）学期未知
- **影响：** Plan B 的可行性取决于该课的开课学期。
- **缓解：** PennCourse 网站可查最新。

### D3 ESE 3060 与 CIS 5200 同 Fall 2027 修 — workload 风险
- **依据：** 两门都是 ML 课，叠加可能让 Fall 2027 GPA 风险升高。
- **不是错误假设**，但**是 workload trade-off**，已在 Plan A vs Plan B 中给出选择。

---

## E. 学生信息不完整带来的小不确定

### E1 GPA 当前值未知
- **影响：** AI 无法判断 John 是否已"GPA 受伤"需要修复，还是稳健。Plan B（GPA-safe）作为兜底已经存在。

### E2 是否有奖学金 / 签证最低学分要求
- **影响：** 我假设 5 门 / 学期是上限，且无下限约束。如果有奖学金最低 5 CU，部分 Spring 学期 5.5 CU 已满足。

### E3 暑期实习目标行业未明确
- **影响：** 假设 John 想找软件/ML/嵌入式实习。Plan A 已往这方向倾斜。
