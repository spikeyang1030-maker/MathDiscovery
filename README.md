# MathDiscovery

AI-assisted mathematics · 个人数学研究目录 · [@spikeyang1030-maker](https://github.com/spikeyang1030-maker)

| Project · 项目 | Rating¹ | Result · 主要成果 |
| :--- | :---: | :--- |
| **[001 · Coron's conjecture](https://github.com/spikeyang1030-maker/Coron-Conjecture)**<br>Coron 猜想<br>[PDF](https://github.com/spikeyang1030-maker/Coron-Conjecture/blob/main/paper/main.pdf) · [TeX](https://github.com/spikeyang1030-maker/Coron-Conjecture/blob/main/paper/main.tex) | ★★★★☆ | **Proposed counterexample** to Open Problem 11.25.<br>十二维多项式系统小时间局部可控，却不能连续选取在原点取零的归零控制。**待独立审查** |
| **[002 · Loop connectivity](https://github.com/spikeyang1030-maker/Loop-Connectivity)**<br>回路连通性<br>[PDF](https://github.com/spikeyang1030-maker/Loop-Connectivity/blob/main/paper/guide.pdf) · [Lean](https://github.com/spikeyang1030-maker/Loop-Connectivity/tree/main/Loops) | ★★★★★ | **Five equivalent conditions** for continuous steering.<br>用回路连通性刻画连续选取。**Lean 4 本地检查通过** |
| **[003 · Homogeneous controllability](https://github.com/spikeyang1030-maker/Homogeneous-Controllability)**<br>齐次漂移系统的全局可控性<br>[PDF](https://github.com/spikeyang1030-maker/Homogeneous-Controllability/blob/main/paper/main.pdf) · [Lean](https://github.com/spikeyang1030-maker/Homogeneous-Controllability/tree/main/lean) | ★★★★★ | **Proposed proof** of $\Sigma^0_1$-completeness.<br>候选结论为正例可枚举、一般不可判定。**部分引理已通过 Lean，主定理尚未完整形式化，待独立审查。** |

¹ Personal picks · 个人推荐按研究深度和复用潜力评分，与 GitHub 收藏数和同行评审无关。

[**001 + 002**　Illustrated notes · 从一份手稿到回路判据 →](stories/01-control/)

---

I select problems and guide the research. ChatGPT and Codex developed the arguments, manuscripts and Lean proofs. I have not independently verified the mathematics. 002 has been checked locally in Lean. For 003, selected lemmas have been checked locally. The main theorem remains unformalized.

我负责选题和研究指导，AI 完成主要推导、写作与形式化。我尚未独立核验数学证明。002 的 Lean 检查不覆盖 001 的反例。003 仅核验了部分引理。
