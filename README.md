# MathDiscovery

An index of AI-assisted mathematical research by [@spikeyang1030-maker](https://github.com/spikeyang1030-maker) · 个人 AI 数学研究成果目录

| Project · 项目 | Interest¹ · 推荐 | Result · 主要成果 |
| :--- | :---: | :--- |
| **[001 · Coron's conjecture](https://github.com/spikeyang1030-maker/Coron-Conjecture)**<br>Coron 猜想<br>[PDF](https://github.com/spikeyang1030-maker/Coron-Conjecture/blob/main/paper/main.pdf) · [TeX](https://github.com/spikeyang1030-maker/Coron-Conjecture/blob/main/paper/main.tex) | ★★★★☆ | **Proposed counterexample** to Open Problem 11.25. A polynomial system is locally controllable in small time, yet admits no continuous choice of null controls through zero.<br>十二维多项式反例候选。小时间局部可控，仍无法连续选择在原点取零的归零控制。**手稿待独立审查。** |
| **[002 · Loop connectivity](https://github.com/spikeyang1030-maker/Loop-Connectivity)**<br>回路连通性<br>[PDF](https://github.com/spikeyang1030-maker/Loop-Connectivity/blob/main/paper/guide.pdf) · [Lean](https://github.com/spikeyang1030-maker/Loop-Connectivity/tree/main/Loops) | ★★★★★ | **Five equivalent conditions** for continuous steering under small-control local controllability. A test uses the connected component of the zero control.<br>回路连通性等价定理。用零控制所在的连通分支刻画连续选取。**Lean 4 本地检查通过。** |

¹ Personal research interest, based on depth and potential reuse. 星级是对研究价值的主观推荐，与 GitHub 收藏数、证明正确性和同行评审无关。

[**Illustrated notes · 图解**　001 & 002　From a handwritten question to a loop criterion · 从手稿到回路判据 →](stories/01-control/)

---

I choose the questions and guide the research. ChatGPT and Codex developed the main arguments, manuscripts and Lean proofs. I have not independently verified the mathematics. Lean checks are specific to the linked formal statements. Independent review is welcome.

我负责选题和研究指导，AI 完成主要推导、写作与形式化。我尚未独立核验数学证明。002 的 Lean 检查不覆盖 001 的反例。
