# MathDiscovery

A personal index of open problems I explore with AI. I choose the questions and guide the research. AI systems develop candidate arguments, search for counterexamples, and write formal proofs in Lean 4.

## Research index

The first two projects start from the same question in nonlinear control. If every nearby state can be steered to the origin, can we choose those controls continuously?

| ID | Project | Question | Status |
| --- | --- | --- | --- |
| 001 | Coron's conjecture | For analytic systems, does small-time local controllability guarantee such a choice with zero control at equilibrium? | Manuscript in preparation. Independent review pending. |
| 002 | Loop connectivity | Can we characterize continuous steering by studying the connected component of zero in the space of return controls? | Lean 4 proof checked locally. Independent reproduction pending. |

Each project will have a separate repository for its manuscripts, verification materials, and release history. Links will appear here as the projects go public. The Lean check covers the formal statement in project 002 only. Independent mathematical review of both projects remains open.

---

## 中文简介

这里是我的个人数学研究目录。我负责选题和把握研究方向，AI 负责探索证明、寻找反例，并用 Lean 4 将部分证明形式化。

最初两个课题都从非线性控制中的一个问题出发。若每个邻近状态都能被驱动到原点，能否让控制随初态连续变化，并在原点取零控制？

| 编号 | 课题 | 进展 |
| --- | --- | --- |
| 001 | Coron 猜想与解析系统的连续归零 | 论文整理中，待独立数学审查 |
| 002 | 回路连通性与连续控制选择 | 形式化证明已通过本地 Lean 4 核验，待独立复现及数学审查 |

各课题将在独立仓库发布手稿、核验材料和版本记录。这里会逐项补上链接。Lean 核验目前只覆盖第 002 项的形式化命题。
