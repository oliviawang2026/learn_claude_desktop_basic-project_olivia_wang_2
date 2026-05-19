# 学生档案 — John Doe

> 生成时间：2026-05-19 19:22
> 本文件汇总 AI 分析使用的所有输入信息（课程池单独放在 `03-course-pool.md`）。

---

## Slot 1 — 学校与背景

- **学校：** University of Pennsylvania (UPenn) — Penn Engineering
- **学位层次：** 本科 BSE（Bachelor of Science in Engineering）
- **国家 / 地区：** 美国 / 宾夕法尼亚州 / 费城
- **学生身份：** 未提供（推测国际生或常规本科生 — 不影响选课）

## Slot 2 — 专业 / 项目

- **项目：** Electrical Engineering BSE
- **Concentration（已选定）：** Data Science
- **院系：** Penn Engineering / Electrical and Systems Engineering (ESE)

## Slot 3 — 当前学业状态

- **当前年级：** 大一升大二（freshman-to-sophomore transition）
- **当前学期：** Spring 2026（即将结束）
- **入学时间：** 2025 年 8 月
- **预计毕业：** May 2029
- **规划范围：** Fall 2026 + Spring 2027 详细规划；以及到毕业的完整 6 学期路径草图

## Slot 4 — 毕业要求

> 来源：UPenn 官方 catalog 页面 https://catalog.upenn.edu/undergraduate/programs/electrical-engineering-bse/（高质量来源）

- **总学分要求：** 37 Course Units (CU)
- **类别细分：**
  - Engineering Courses（核心工程课）— 约 9.5 CU（8 门课 + 1 门 Intermediate/Advanced ESE Elective）
  - Advanced Electives（高级选修，4 门）— 约 4 CU
  - Design and Project Courses（设计与项目，含 Senior Design）— 约 3.5 CU
  - Mathematics and Natural Science — 约 10.5 CU
  - Professional Electives — 约 4 CU
  - General Electives（含 Writing Seminar、Engineering Ethics、Social Sci/Humanities）— 约 7 CU
- **最低 GPA：** 学生未报告；按 UPenn SEAS 通常 ≥ 2.0 overall
- **非学分要求：** Senior Design 两学期序列（ESE 4500 + ESE 4510）必修；Writing Seminar（已完成）；Engineering Ethics（待选）；选 1 个 Concentration（已选 Data Science）
- **强制课程：** 如表格所列，CIS 1100、ESE 1110（或替代）、CIS 1200、CIS 2400、ESE 2150、ESE 2180、ESE 2240 等必修

## Slot 6 — 已修课程

| 学期 | Course ID | 课程名 | CU | 成绩 | 对应类别（AI 推断，需导师确认） | 备注 |
|------|-----------|--------|-----|------|---------------------------------|------|
| 大一 | CIS 1100 | Intro to Computer Programming | 1 | 未报告 | Engineering Course 必修 | 仅 Python section 才能计入 |
| 大一 | MATH 1410 | Calculus, Part II | 1 | 未报告 | Math/NS 必修 | 暗含 MATH 1400 已通过 placement |
| 大一 | MATH 2400 | Calculus, Part III | 1 | 未报告 | Math/NS 必修；同时**满足 ESE 2030 线代要求**（mutually exclusive） | |
| 大一 | MEAM 1010 | Intro to Mechanical Design | 1 | 未报告 | **ESE 1110 替代**（"系认可的工程课"） | 假设可替代，需导师确认 |
| 大一 | MEAM 2010 | Machine Design and Manufacturing | 1 | 未报告 | Professional Elective（Math/Sci/Eng） | 2000-level，符合"最多 2 门 1000-level" |
| 大一 | WRIT 0280 | Critical Writing: AI and Human Collaboration | 1 | 未报告 | General Elective（Writing Seminar 子要求） | |

**已修学分：** 6 / 37
**剩余学分：** 31 / 37（要在 6 个学期内完成）
**当前累积 GPA：** 学生未报告

## Slot 7 — 目标与约束

- **职业目标：** EE × 软件 / AI / 数据 混合型岗位（硬件软件集成、嵌入式智能系统、AI/ML 基础设施、混合型 tech 公司）
- **时间规划：** 毕业后直接就业（**不考虑研究生**）
- **GPA vs 技能权重：** 平衡（默认权重生效）
- **每学期负荷：** 5 门（硬上限）
- **特殊安排：** 2027 夏季 + 2028 夏季实习（需要在 Spring 学期保留招聘准备带宽）
- **约束：** 无特别提及

## 来源质量备注

- **Slot 4（毕业要求）：** ✅ 高 — UPenn 官方 catalog 页面，结构清晰
- **Slot 5（课程池）：** 🟡 中 — 官方 catalog 完整，但**缺少 Fall 2026 / Spring 2027 的具体时间表与教授信息**，因此无法做精确时间冲突检测
- **Slot 6（已修课程）：** 🟡 中 — 课程名、CU 清晰，但**缺少成绩（影响 GPA 推断）**，且类别映射由 AI 推断（需导师确认）
- **Slot 7（目标）：** ✅ 高 — 来自 Professional Development Plan，方向明确
