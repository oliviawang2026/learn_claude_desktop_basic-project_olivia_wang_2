# Course Reference — AI-Era Self-Study Assessment

> Generated: 2026-05-19 15:30
> Rubric: see `references/ai-era-self-study-rubric.md`.

---

## Deep-dive entries

### CS 425 — Distributed Systems

**What it really teaches (plain English):**
How to build software that runs across many machines and still works when machines fail, the network is slow, or messages arrive out of order. You'll learn consensus algorithms (Paxos, Raft), replication, fault tolerance, and distributed data stores. Substantial programming project where you implement parts of a distributed key-value store.

**Difficulty estimate:** Heavy — the conceptual content is hard, and the project is large.

**Prerequisites you should already feel comfortable with:**
- Operating systems basics (processes, threads, sockets)
- Algorithms (CS 374-level)
- Comfort writing networked code in Go, Rust, or Java

**Industries and roles that use this:**
Every modern backend role at scale: SaaS, fintech, cloud infra, anything that processes >1 QPS reliably. This is the single most-tested topic in Big Tech and mid-size SaaS backend interviews.

**🔴 AI-era self-study score:** 🔴 (Q1 2 + Q2 1 + Q3 0 + Q4 1 + Q5 2 = 6 — borderline 🟡, but Q3=0 forces 🔴 because the course's hands-on multi-machine project is hard to replicate solo)
The textbook material is online, and AI can tutor concepts well, but the project (building and debugging a multi-node distributed system, comparing your performance against classmates) is the highest-value part and almost impossible to recreate at the same depth alone. Take this course.

**Goal alignment:** **High** — direct match for backend at a SaaS company.

---

### CS 411 — Database Systems

**What it really teaches (plain English):**
How databases actually work under the hood: B-trees, query planners, indexes, transactions, isolation levels, recovery. You'll also write SQL, but the meat is the internals. Includes a project where you implement parts of a small database engine.

**Difficulty estimate:** Moderate–Heavy.

**Prerequisites you should already feel comfortable with:**
- Data structures (CS 225)
- Comfort with C++ or similar systems language for the project

**Industries and roles that use this:**
Backend engineering broadly. SaaS companies live and die by their database choices and query performance. Anyone writing SQL daily benefits from knowing the internals.

**🔴 AI-era self-study score:** 🔴 (Q1 2 + Q2 1 + Q3 1 + Q4 1 + Q5 2 = 7 — would be 🟡 except the project is structured around peer code review and shared bench-marking)
You can read about B-trees and isolation levels online, but the project work — building, profiling, and tuning a small database alongside classmates — is the differentiator. Take this course.

**Goal alignment:** **High** — backend interviews ask about indexes and transactions constantly.

---

### CS 446 — Machine Learning

**What it really teaches (plain English):**
The math and algorithms behind supervised and unsupervised learning. Linear regression, logistic regression, SVMs, neural networks (basics), clustering. Heavy on derivations.

**Difficulty estimate:** Heavy — calculus and linear algebra are non-negotiable.

**Prerequisites you should already feel comfortable with:**
- Linear algebra (matrix operations, eigenvectors)
- Multivariate calculus (gradients)
- Probability & statistics basics

**Industries and roles that use this:**
ML and data science roles. Less directly used in backend SaaS engineering than CS 425/411, but still resume-relevant.

**🟡 AI-era self-study score:** 🟡 (Q1 2 + Q2 2 + Q3 2 + Q4 1 + Q5 1 = 8 — high, but stays 🟡 not 🟢 because the course's structured deadlines and peer-graded problem sets add real value over solo study)
Andrew Ng's courses, fast.ai, Sutton & Barto, and others cover this material extremely well, and AI tutoring is excellent for the math derivations. If Maya's goal were "ML engineer" we'd flag 🟢. For a backend goal where ML is a "nice to have" line, taking it is still the right call (required for the track), but be efficient about the time investment.

**Goal alignment:** **Medium** — required for the AI Track, but ML isn't core to the stated backend goal.

---

### CS 498-CL — Cloud Computing Applications (Plan C only)

**What it really teaches (plain English):**
Practical cloud platforms: AWS / GCP services, container orchestration, serverless functions, infrastructure as code. Mostly hands-on labs.

**Difficulty estimate:** Moderate (lots of small assignments, low conceptual depth).

**Prerequisites:** General programming comfort.

**Industries and roles that use this:**
Every SaaS company. Directly applicable to backend infra work.

**🟢 AI-era self-study score:** 🟢 (Q1 2 + Q2 2 + Q3 2 + Q4 1 + Q5 1 = 8 — and unlike CS 446, the course adds less value because all the labs can be done on personal AWS / GCP free tier with AI tutoring)
⚠️ **Bold recommendation:** Skip this course and self-study. Suggested plan:
- Free AWS account + the AWS "Solutions Architect Associate" learning path.
- Pair with the Kubernetes docs and a "build it yourself" project deploying a real backend service.
- ~5 hr/wk for 12 weeks. Total cost: <$30 of AWS credits.
- Validation: deploy a side project to production on AWS or GCP, write up the architecture publicly.

**Goal alignment:** **High** for the goal, but **AI-era assessment says it's not worth a course slot** if there's a competing 🔴 course.

---

## Brief entries (less central candidates)

| Course ID | Name | Difficulty | AI-era tag | Goal alignment | One-line take |
|-----------|------|------------|------------|----------------|---------------|
| ENG 202 | Tech Writing | Light | 🟡 | Medium | Useful for clear backend docs & PR descriptions; closes Gen Ed |
| CS 296-25 | Honors Seminar | Light | 🟡 | Low | Resume line, low workload — good filler |
| CS 477 | Software Engineering Principles | Moderate | 🟡 | Medium | Solid backup for CS 425 |
| CS 412 | Intro to Data Mining | Moderate | 🟢 | Low | If goal were data eng, more useful; lower priority for backend |
| HIST 100 | World History to 1500 | Light | 🟡 | Low | Easy Gen Ed backup, GPA-friendly |

---

## Cross-references

- Plan that includes / excludes each of these → `01-decision-report.md`
- Full course pool → `03-course-pool.md`
- Scoring rubric explained → `references/ai-era-self-study-rubric.md`
