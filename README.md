# MathDiscovery

A personal index of open problems I explore with AI. I choose the questions and guide the research. AI systems develop candidate arguments, search for counterexamples, and write formal proofs in Lean 4.

## Research index

The first two projects start from the same question in nonlinear control. If every nearby state can be steered to the origin, can we choose those controls continuously?

| ID | Project | Question | Status |
| --- | --- | --- | --- |
| 001 | [Coron's conjecture](https://github.com/spikeyang1030-maker/Coron-Conjecture) · [Statement](https://github.com/spikeyang1030-maker/Coron-Conjecture/blob/main/RECORD.md) | For analytic systems, does small-time local controllability guarantee such a choice with zero control at equilibrium? | [Manuscript v1 (PDF)](https://github.com/spikeyang1030-maker/Coron-Conjecture/blob/fec531cce8101a7d0828330db07d4843504f8841/main.pdf) · Independent review pending. |
| 002 | [Loop connectivity](https://github.com/spikeyang1030-maker/Loop-Connectivity) · [Proof map](https://github.com/spikeyang1030-maker/Loop-Connectivity/blob/main/Loops/README.md) | Can we characterize continuous steering by studying the connected component of zero in the space of return controls? | [Guide (PDF)](https://github.com/spikeyang1030-maker/Loop-Connectivity/blob/241792f27093517b4b243d8fa56ee8aad27d08ab/guide.pdf) · [Lean theorem](https://github.com/spikeyang1030-maker/Loop-Connectivity/blob/241792f27093517b4b243d8fa56ee8aad27d08ab/Loops/Theorem.lean) · [Local check](https://github.com/spikeyang1030-maker/Loop-Connectivity/blob/241792f27093517b4b243d8fa56ee8aad27d08ab/verification.txt) passed. Independent reproduction pending. |

Each project has its own repository. The PDF, theorem and verification links point to the first public versions. The Lean check covers the formal statement in project 002 only. Independent mathematical review of both projects remains open.

---

## 中文简介

这里是我的个人数学研究目录。我负责选题和把握研究方向，AI 负责探索证明、寻找反例，并用 Lean 4 将部分证明形式化。

最初两个课题都从非线性控制中的一个问题出发。若每个邻近状态都能被驱动到原点，能否让控制随初态连续变化，并在原点取零控制？

| 编号 | 课题 | 进展 |
| --- | --- | --- |
| 001 | [Coron 猜想与解析系统的连续归零](https://github.com/spikeyang1030-maker/Coron-Conjecture) · [命题](https://github.com/spikeyang1030-maker/Coron-Conjecture/blob/main/RECORD.md) | [论文 v1（PDF）](https://github.com/spikeyang1030-maker/Coron-Conjecture/blob/fec531cce8101a7d0828330db07d4843504f8841/main.pdf) 已公开，待独立数学审查 |
| 002 | [回路连通性与连续控制选择](https://github.com/spikeyang1030-maker/Loop-Connectivity) · [证明导读](https://github.com/spikeyang1030-maker/Loop-Connectivity/blob/main/Loops/README.md) | [导读（PDF）](https://github.com/spikeyang1030-maker/Loop-Connectivity/blob/241792f27093517b4b243d8fa56ee8aad27d08ab/guide.pdf) · [Lean 定理](https://github.com/spikeyang1030-maker/Loop-Connectivity/blob/241792f27093517b4b243d8fa56ee8aad27d08ab/Loops/Theorem.lean) · [本地核验记录](https://github.com/spikeyang1030-maker/Loop-Connectivity/blob/241792f27093517b4b243d8fa56ee8aad27d08ab/verification.txt)。已通过本地核验，待独立复现及数学审查 |

点击课题名称进入独立仓库，文稿、定理源码和核验记录的链接指向首个公开版本。Lean 核验目前只覆盖第 002 项的形式化命题。
