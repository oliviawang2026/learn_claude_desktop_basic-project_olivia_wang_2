# 可选课程池 — UPenn EE BSE

> 生成时间：2026-05-19 19:22
> 来源：`examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/course-catalog-electrical-engineering-bse.md`（来源 URL：https://catalog.upenn.edu/undergraduate/programs/electrical-engineering-bse/）
> 本文件按 EE BSE 毕业要求重新整理课程池，便于 Phase 4 的方案生成。

---

## 摘要

- **规划学期：** Fall 2026 起的 6 个学期（直至 Spring 2029）
- **课程池规模：** catalog 列出约 70+ 门课
- **覆盖院系：** ESE, CIS, MATH, PHYS, CHEM, BIOL, MEAM, BE, EAS, MGMT, OIDD, LAWM
- **来源质量：** ✅ 高（官方 catalog）；⚠️ 但**没有 Fall 2026 / Spring 2027 具体时间表与教授**

## 按类别分组的关键课程

### A. Engineering Courses（必修核心，已修打 ✓）

| Course ID | 名称 | CU | 学期 | 先修 | 备注 |
|-----------|------|-----|------|------|------|
| CIS 1100 ✓ | Intro to Computer Programming | 1 | Fall/Spring | — | 已修 |
| ESE 1110 | Atoms, Bits, Circuits and Systems | 1 | Fall | — | **John 用 MEAM 1010 替代**（需导师确认） |
| CIS 1200 | Programming Languages I | 1 | Fall/Spring | — | CIS 2400 先修 |
| CIS 2400 | Intro to Computer Systems | 1 | Fall/Spring | CIS 1200 | |
| ESE 2150 | Electrical Circuits and Systems | 1.5 | Fall | ESE 1120 | |
| ESE 2180 | Electronic, Photonic, and Electromechanical Devices | 1.5 | Fall | ESE 1120 | |
| ESE 2240 | Signal and Information Processing | 1.5 | Spring | MATH 1400 | |
| — | Intermediate/Advanced ESE Elective | 1 | — | — | 候选：ESE 3050、ESE 3500 等 |

### B. Mathematics and Natural Science（已修打 ✓）

| Course ID | 名称 | CU | 学期 | 先修 | 备注 |
|-----------|------|-----|------|------|------|
| MATH 1400 | Calculus, Part I | 1 | Fall/Spring | — | **假设已通过 placement**（因为修过 MATH 1410） |
| MATH 1410 ✓ | Calculus, Part II | 1 | Fall/Spring | MATH 1400 | 已修 |
| MATH 2400 ✓ | Calculus, Part III + Linear Algebra | 1 | Fall/Spring | MATH 1410 | 已修；**也满足 ESE 2030 要求** |
| ESE 3010 | Engineering Probability | 1 | Spring | MATH 1410 | STAT 4300 不能替代 |
| MEAM 1100 | Intro to Mechanics | 1 | Fall | MATH 1400, MEAM 1470 coreq | 配套实验 MEAM 1470 (0.5 CU) |
| MEAM 1470 | Intro to Mechanics Lab | 0.5 | Fall | — | **同时满足 Natural Science Lab 要求** |
| PHYS 0150 | Physics I: Mechanics and Wave Motion | 1.5 | Fall/Spring | — | |
| PHYS 0140 | Physics I (no lab) | 1 | Fall/Spring | MATH 1400 | 备选 |
| ESE 1120 | Engineering Electromagnetics | 1.5 | Spring | MATH 1400 + (PHYS 0150/0140/0170/MEAM 1100) | EE 关键先修课 |
| CHEM 1012 | General Chemistry I | 1 | Fall/Spring | — | |
| — | Math Elective | 1 | — | — | |
| — | Math or Natural Science Elective | 1 | — | — | |

### C. Advanced Electives（要选 4 门，DS Concentration 优先）

**Information and Decision Systems**（与 Data Science 最对齐）：

| Course ID | 名称 | CU | 学期 | 先修 | DS Concentration 角色 |
|-----------|------|-----|------|------|------------------------|
| **ESE 3060** | Deep Learning: A Hands-on Introduction | 1 | Fall | ESE 2000 或 CIS 4210（**假设 MATH 2400 满足**） | ⭐ Concentration 必修 |
| **ESE 4020** | Statistics for Data Science | 1 | （catalog 未列学期，**假设 Spring 提供**） | — | ⭐ Concentration 必修 |
| **ESE 5140** | Graph Neural Networks | 1 | Fall | — | ⭐ Concentration 选修 |
| ESE 3050 | Foundations of Data Science | 1 | （未列学期） | ESE 3010 | DS 相关，可做 Intermediate ESE |
| ESE 3040 | Intro to Optimization | 1 | Fall | — | |
| ESE 3030 | Stochastic Systems Analysis | 1 | Fall | ESE 3010 | |
| ESE 3250 | Fourier Analysis | 1 | Fall | — | |
| ESE 4070 | Networks and Protocols | 1 | Fall | ESE 3010 | |
| ESE 4380 | ML for Time-Series Data | 1 | Fall | ESE 2240 + ESE 4020 | DS 相关，时序专项 |
| ESE 5000 | Linear Systems Theory | 1 | Fall | — | 研究生级 |
| ESE 5460 | Principles of Deep Learning | 1 | Fall | — | DS 相关，理论深 |
| ESE 5310 | Digital Signal Processing | 1 | Fall | — | |
| **CIS 5200** | Machine Learning | 1 | Fall | — | ⭐ DS Concentration 选修（catalog 允许 1 门 Advanced Elective） |
| CIS 5450 | Big Data Analytics | 1 | （未列学期） | — | DS Concentration 选修 |
| NETS 3120 | Theory of Networks | 1 | — | — | DS Concentration 选修 |
| ESE 6500 | Learning in Robotics | 1 | Spring | — | DS Concentration 选修（侧重机器人） |

**Circuits and Computer Engineering**（与 HW/SW 集成职业目标对齐）：

| Course ID | 名称 | CU | 学期 | 先修 | 备注 |
|-----------|------|-----|------|------|------|
| **ESE 3500** | Embedded Systems/Microcontroller Lab | 1.5 | Spring | ESE 2150 + CIS 1200 | HW/SW 集成核心课 |
| ESE 3600 | TinyML for Embedded Systems | 1 | — | CIS 1200 | 嵌入式 ML（HW/SW 集成相关） |
| ESE 3700 | Circuit-Level Modeling for Digital Systems | 1 | Spring | ESE 2150 | SoC Concentration 必修 |
| ESE 5320 | System-on-a-Chip Architecture | 1 | Fall | — | |
| ESE 5390 | HW/SW Co-Design for ML | 1 | Fall | — | 跟 John 目标超对齐 |
| ESE 5150 / 5160 / 5180 / 5190 | IoT 系列 | 1 each | — | various | IoT 路线 |
| CIS 4710 | Computer Organization and Design | 1 | Spring | CIS 2400 | catalog 允许做 Advanced Elective |

### D. Design and Project Courses

| Course ID | 名称 | CU | 学期 | 先修 | 备注 |
|-----------|------|-----|------|------|------|
| **ESE 4500** | Senior Design Project I | 1 | Fall | Senior standing | **必修** |
| **ESE 4510** | Senior Design Project II | 1 | Spring | ESE 4500 | **必修** |
| ESE 2900 + 2910 | ESE Research Methodology + Research | 1.5 total | — | — | 可选研究路径 |

### E. Professional Electives

| Course ID | 名称 | CU | 学期 | 备注 |
|-----------|------|-----|------|------|
| **ESE 4000** | Engineering Economics | 1 | Fall | **必修** |
| MEAM 2010 ✓ | Machine Design and Manufacturing | 1 | — | 已修，做 Math/Sci/Eng Elective |
| EAS 5450 | Engineering Entrepreneurship I | 1 | Fall/Spring | |
| EAS 5950 | Foundations of Leadership | 1 | Fall/Spring | |
| MGMT 2370 | Management of Technology | 1 | Spring | 先修 WH 1010 + MGMT 1010（推测不满足，慎选） |
| OIDD 2360 | Scaling Operations in Tech Ventures | 1 | — | |

### F. General Electives

| Course ID | 名称 | CU | 学期 | 备注 |
|-----------|------|-----|------|------|
| WRIT 0280 ✓ | Critical Writing | 1 | — | 已修，满足 Writing Seminar |
| LAWM 5060 | ML: Technology Law | 1 | Fall/Spring | 满足 Engineering Ethics |
| EAS 2030 | Engineering Ethics | 1 | Fall/Spring | 另一个 Ethics 选项 |
| — | Social Science / Humanities × 5（剩余） | 5 | — | 涵盖 4 + 2 的子要求 |
| — | Tech-in-Business × 1（可选替代） | 1 | — | |

## 已知的课程池缺口

| 缺口 | 影响 | 处理 |
|------|------|------|
| Fall 2026 / Spring 2027 具体时间表与教授信息 | 无法精确做时间冲突检测，无法做教授口碑评估 | 报告中标注；建议学生注册前用 Path@Penn 自行检查 |
| ESE 4020 的开课学期 catalog 未列 | 影响 Spring 2028 排课 | 假设 Spring 提供；建议学生在 PennCourse 或导师处确认 |
| ESE 3050 的开课学期 catalog 未列 | 影响 Spring 2028 排课 | 假设 Fall 或 Spring 都开；建议确认 |
| CIS 5450 学期未列 | 影响 GPA-safe 备选方案 | 标注为不确定 |
| ESE 3060 prereq 写 "ESE 2000 OR CIS 4210"，但 ESE 2000 不存在 | 影响 ESE 3060 是否能修 | 假设其指代线性代数（MATH 2400 或 ESE 2030 满足）；需导师确认 |
| MEAM 1010 / 2010 是否计入 EE 毕业要求 | 影响约 2 CU 的学分核算 | 假设 MEAM 1010 顶 ESE 1110，MEAM 2010 顶 Professional Elective；需导师确认 |

每条缺口在 `assumptions-and-uncertainties.md` 有对应条目。
