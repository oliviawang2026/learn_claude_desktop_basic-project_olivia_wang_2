# Course Reference — AI-Era Self-Study Assessment

> Generated: 2026-05-19 19:12
> Scoring methodology: `references/ai-era-self-study-rubric.md`
> Deep dives for the 12 most relevant candidate courses. Lighter notes for the rest appear in the table at the end.

---

## How to Read This File

Each course entry has six sections:
1. **Plain-English explanation** of what the course actually teaches.
2. **Difficulty estimate** (Light / Moderate / Heavy / Brutal).
3. **Prerequisite knowledge** you should already feel comfortable with.
4. **Industries and roles** that use the material.
5. **AI-era self-study score** (🟢 / 🟡 / 🔴, plus ⚠️ for "skip this and self-study" bold recommendations).
6. **Goal alignment** with your stated career direction.

---

## 1. ESE 1120 — Engineering Electromagnetics

**What it really teaches (plain English):** The physics underneath the entire electronics world — charge, fields, Maxwell's equations, wave propagation. This is the EE department's gatekeeper course. Almost every downstream EE course assumes you've internalized it.

**Difficulty estimate:** Heavy — UPenn-internal reputation as one of the harder courses; math-dense (vector calculus, PDE intuition), and bridges high-school physics into engineering rigor.

**Prerequisites you should feel comfortable with:**
- MATH 1410 (multivariable calculus)
- Mechanics and wave physics (PHYS 0150 or MEAM 1100)

**Industries and roles that use this:** Almost every hardware job — RF / wireless, IC design, optics, power. Even if you go ML/software, this is what makes your EE degree credible.

**🔴 AI-era self-study score:** 🔴 **Take the course** (Q1=2, Q2=1, Q3=1, Q4=1, Q5=2 = 7 → 🟡 on raw rubric; offset to 🔴 given the prereq lock and EE-degree credential weight)
Griffiths' *Introduction to Electrodynamics* is a great textbook and AI can tutor on theory, but **(1) the problem-set intensity, (2) EM lab intuition, and (3) the credential signal of "yes, I did E&M at Penn"** are hard to substitute. It's also a hard prereq for ESE 2150 and 2180.

**Goal alignment:** Medium — your direction is software/AI/data, so you won't use E&M day-to-day, but the EE degree credential needs this. Cannot skip.

---

## 2. ESE 2150 — Electrical Circuits and Systems

**What it really teaches:** Modern circuit analysis — Kirchhoff's laws, op-amps, filters, transient response. The transition from "theoretical physics" to "I can actually build hardware."

**Difficulty estimate:** Moderate-Heavy — concepts are tractable, but heavy homework and lab load.

**Prerequisites:** ESE 1120.

**Industries and roles:** All hardware R&D, embedded engineering, consumer electronics, medical devices.

**🔴 AI-era self-study score:** 🔴 **Take the course** (Q1=2, Q2=1, Q3=0, Q4=1, Q5=2 = 6 → 🟡, offset to 🔴 because Q3=0)
Labs require oscilloscopes, breadboards, signal generators — **real hardware intuition is what you go to lab for**. SPICE simulations don't fully substitute. It's also a hard prereq for ESE 3500 (embedded systems lab), so skipping breaks the chain.

**Goal alignment:** Medium-High — your hardware-side credibility in HW/SW integration roles comes from here.

---

## 3. ESE 2240 — Signal and Information Processing

**What it really teaches:** How to pull information out of signals — Fourier transforms, filtering, sampling, random signals. The common ancestor of DSP and modern data science.

**Difficulty estimate:** Moderate-Heavy — abstract concepts, but tooling (Python/NumPy/SciPy) is concrete.

**Prerequisites:** MATH 1400 (multivariable calculus is enough).

**Industries and roles:** DSP engineers, ML engineers (signals → features), telecom, computer vision, audio/speech AI.

**🟡 AI-era self-study score:** 🟡 (Q1=2, Q2=2, Q3=1, Q4=1, Q5=1 = 7)
Resources are plentiful (Oppenheim's DSP textbook is the canon) and AI can both teach the theory and debug your NumPy/SciPy code. But this course forces you to think about "signal vs. data" at a conceptual level, and it's a prereq for ESE 4380 (time-series ML). **Take it, but use AI heavily as an assistant.**

**Goal alignment:** **High** — invisible foundation for the Data Science Concentration.

---

## 4. ESE 3010 — Engineering Probability

**What it really teaches:** Engineering-flavored probability — distributions, expectation, Markov chains, estimation. Statistics' close cousin.

**Difficulty estimate:** Moderate — accessible concepts, steady workload.

**Prerequisites:** MATH 1410.

**Industries and roles:** **Bedrock for DS / ML** — every ML model lives in a probabilistic frame. Also foundational for networking, reliability, control.

**🟡 AI-era self-study score:** 🟡 (Q1=2, Q2=2, Q3=2, Q4=1, Q5=1 = 8 → 🟢 on raw rubric)
Tons of textbooks (Sheldon Ross, Bertsekas) and AI is a fantastic probability-problem tutor. But **(1) it's a hard prereq for ESE 3050, ESE 4070, ESE 4380, and several other Advanced Electives** — skipping it locks downstream courses; **(2) the catalog explicitly says STAT 4300 cannot substitute**. Self-studyable in principle, mandatory in practice.

**Goal alignment:** **High** — bedrock for the Data Science Concentration and the ML path.

---

## 5. ESE 3060 — Deep Learning: A Hands-on Introduction ⭐

**What it really teaches:** Neural networks from scratch to working — CNNs, RNNs, Transformers, training pipelines. The catalog explicitly says "there will be no theory in this course"; it's PyTorch-heavy project work.

**Difficulty estimate:** Moderate — concepts aren't brutal, but the project workload is real.

**Prerequisites:** "ESE 2000 OR CIS 4210" per catalog (**assumed MATH 2400 satisfies the implicit linear-algebra prereq**; needs confirmation).

**Industries and roles:** Every AI/ML role — CV, NLP, recommendation, robotics, AI infra.

**🟢 AI-era self-study score:** 🟢 (Q1=2, Q2=2, Q3=2, Q4=1, Q5=1 = 8)
DL is the most resource-saturated topic in modern engineering education — fast.ai, Karpathy's video series, the Goodfellow textbook, and AI itself is your tutor. Q5=1 because the job market values portfolio over transcript.
**⚠️ But this is a hard Concentration requirement, not skippable. Treat the course as the incubator for portfolio projects.**

**Goal alignment:** **Very High** — Concentration requirement and resume centerpiece.

---

## 6. ESE 4020 — Statistics for Data Science ⭐

**What it really teaches:** The statistics a data scientist actually uses on the job — hypothesis testing, regression, bootstrap, intro Bayesian. The applied complement to ESE 3010.

**Difficulty estimate:** Moderate.

**Prerequisites:** Likely ESE 3010 or equivalent (catalog is silent).

**Industries and roles:** Data science, ML engineering, A/B testing, risk modeling, quant.

**🟡 AI-era self-study score:** 🟡 (Q1=2, Q2=2, Q3=2, Q4=1, Q5=1 = 8 → 🟢 on raw rubric)
Statistics is also a self-study resource feast. But this is a **Concentration requirement** and a prereq for ESE 4380 (time-series ML). Mandatory.

**Goal alignment:** **Very High** — Concentration requirement.

---

## 7. CIS 5200 — Machine Learning ⭐

**What it really teaches:** The breadth-first survey of ML — linear/logistic regression, SVMs, PCA, clustering, EM, HMMs, neural networks overview. More theoretical than ESE 3060 and broader in scope.

**Difficulty estimate:** Heavy — Penn CIS graduate-level course; problem sets + midterm + final + project; demanding on linear algebra and probability.

**Prerequisites:** "Elementary probability, calculus, linear algebra. Basic programming experience." You'll have MATH 2400 + ESE 3010 + CIS 1100 done by then.

**Industries and roles:** ML engineer, research engineer, quant, robotics.

**🟢 AI-era self-study score:** 🟢 (Q1=2, Q2=2, Q3=2, Q4=2, Q5=1 = 9)
Textbooks abound (ESL, Bishop, Murphy), Coursera Andrew Ng is a classic, and AI is the perfect tutor for proofs + code. The whole course can be self-taught.
**⚠️ But: (1) it's one of the DS Concentration electives; (2) the CIS-department line on your transcript is a recognizable resume signal for ML jobs; (3) the cohort and faculty network at Penn matters.** Don't skip unless Fall 2027 is already overloaded — see Plan B for that case.

**Goal alignment:** **Very High** — Concentration elective + Advanced Elective + resume signal.

---

## 8. ESE 5140 — Graph Neural Networks ⭐

**What it really teaches:** Deep learning on graph-structured data — GCN, GAT, message passing, applications to molecules, recommendations, social graphs.

**Difficulty estimate:** Heavy — graduate-level, math-dense (graph theory + signal processing + neural networks combined).

**Prerequisites:** Not explicitly listed; **assume ESE 3060 + solid linear algebra**.

**Industries and roles:** ML research, drug discovery, recommendation systems, social/knowledge graphs, GNN startups.

**🟡 AI-era self-study score:** 🟡 (Q1=1, Q2=2, Q3=2, Q4=1, Q5=1 = 7)
GNN resources are not as saturated as CNN/Transformer, but Stanford CS224W and Hamilton's *Graph Representation Learning* are solid. AI handles the theory but newer model debugging is still rough.
**Strong second-pick Concentration elective** — fits your "EE × AI" profile better than CIS 5450 (which leans data-engineering).

**Goal alignment:** **High** — Concentration elective and a differentiating resume bullet.

---

## 9. ESE 3500 — Embedded Systems/Microcontroller Laboratory

**What it really teaches:** Engineering at the seam where hardware meets software — MCU programming, sensors, ISRs, serial comms, A/D conversion. **This is literally what your career goal points to.**

**Difficulty estimate:** Moderate-Heavy — programming + soldering + debugging combo, but well-structured pedagogy. Should feel natural after both EE and CS foundation courses.

**Prerequisites:** ESE 2150 + CIS 1200 (both in your plan).

**Industries and roles:** **HW/SW integration, embedded systems, IoT, robotics, smart-hardware startups** — 100% overlap with your stated career goal.

**🔴 AI-era self-study score:** 🔴 **Take the course** (Q1=2, Q2=1, Q3=0, Q4=1, Q5=2 = 6 → 🟡, offset to 🔴 because Q3=0)
You could buy Arduino/ESP32 and tinker at home, but **(1) the lab uses industrial-grade MCUs + oscilloscopes + debuggers**, **(2) the final project + peer collaboration is the most resume-valuable artifact**, and **(3) embedded-systems recruiters look for this exact course on transcripts**.

**Goal alignment:** **Very High** — this course is essentially the marquee for your career identity.

---

## 10. ESE 3050 — Foundations of Data Science

**What it really teaches:** Case-driven data analysis — cleaning, exploration, modeling, visualization. More applied than ESE 3060/4020; closer to "data analyst" day-to-day.

**Difficulty estimate:** Light-Moderate.

**Prerequisites:** ESE 3010.

**Industries and roles:** Data analyst, BI, junior DS.

**🟢 AI-era self-study score:** 🟢 (Q1=2, Q2=2, Q3=2, Q4=1, Q5=1 = 8)
Kaggle + AI tutoring fully covers this material. But in the EE BSE structure it **can serve as the 1 CU Intermediate ESE Elective**, so it's a low-cost way to satisfy that category while deepening your data intuition.

**Goal alignment:** **High** — not headline-grabbing, but low-risk category-filler + skill reinforcement.

---

## 11. ESE 4000 — Engineering Economics

**What it really teaches:** Financial analysis for engineering projects — NPV, IRR, depreciation, sensitivity analysis. Unrelated to EE content, but graduation-gating.

**Difficulty estimate:** Light.

**Prerequisites:** None.

**Industries and roles:** Any engineering role where you have to make a business case — PM, consulting, founder paths.

**🟢 AI-era self-study score:** 🟢 (Q1=2, Q2=2, Q3=2, Q4=2, Q5=1 = 9)
**Textbook example of "fully self-studyable"**, but the catalog lists it as a required Professional Elective. Can't skip. Use it as a GPA buffer in an otherwise heavy semester.

**Goal alignment:** Low-Medium — pure credential value.

---

## 12. PHYS 0150 — Principles of Physics I: Mechanics and Wave Motion

**What it really teaches:** Classical mechanics — Newtonian motion, conservation laws, oscillations, waves.

**Difficulty estimate:** Moderate (Penn physics has a reputation for rigor, but materials are mature).

**Prerequisites:** None explicit (MATH 1400 implied).

**Industries and roles:** General engineer credential.

**🟡 AI-era self-study score:** 🟡 (Q1=2, Q2=2, Q3=1, Q4=1, Q5=2 = 8 → 🟢, but Q5=2 nudges it back to 🟡)
Mechanics is the flagship of open educational resources (MIT OCW, Khan Academy). However **PHYS 0150 is the implicit prereq for ESE 1120**, so it's mandatory.

**Goal alignment:** Low (but required).

---

## Brief Entries (Less Central Candidates)

| Course ID | Name | Difficulty | AI-era tag | Goal alignment | One-line take |
|-----------|------|------------|------------|----------------|---------------|
| CIS 1200 | Programming Languages I | Moderate | 🟡 | High | Required; OCaml + Java; serious programming upgrade |
| CIS 2400 | Intro to Computer Systems | Moderate | 🟡 | High | Required; C + assembly + architecture; bridges software to hardware |
| MEAM 1100 | Intro to Mechanics | Moderate | 🟡 | Low | Required; lecture + lab together |
| CHEM 1012 | General Chemistry I | Light-Moderate | 🟢 | Low | Required gen-ed |
| ESE 4500 / 4510 | Senior Design I + II | Heavy | 🔴 | High | Required two-semester capstone |
| ESE 5460 | Principles of Deep Learning | Brutal | 🟡 | High | DL theory-heavy; Plan C "depth" option |
| ESE 4380 | ML for Time-Series | Heavy | 🟡 | High | Time-series ML specialty; Fall 2028 backup |
| ESE 5390 | HW/SW Co-Design for ML | Heavy | 🔴 | **Very High** | 100% match for your profile; graduate-level, hard to self-study, strongly worth considering |
| ESE 3600 | TinyML for Embedded | Moderate | 🟡 | High | ML × embedded crossover; good backup |
| CIS 4710 | Computer Organization | Heavy | 🟡 | Medium | Required only if you go SoC-heavy; DS path can skip |
| EAS 2030 | Engineering Ethics | Light | 🟢 | — | Easiest path to Ethics requirement |
| LAWM 5060 | ML: Technology Law | Light | 🟢 | Medium | Ethics + AI policy angle |

---

## Cross-References

- Plan inclusion/exclusion for each course → `01-decision-report.md`
- Full course pool → `03-course-pool.md`
- Scoring rubric details → `references/ai-era-self-study-rubric.md`
