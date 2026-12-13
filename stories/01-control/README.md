[← MathDiscovery](../../) · [001](https://github.com/spikeyang1030-maker/Coron-Conjecture) · [002](https://github.com/spikeyang1030-maker/Loop-Connectivity) · [中文](#中文)

![The path from a question in Lviv to a counterexample and a loop criterion.](home.svg)

# The price of doing nothing

Imagine a steering rule that sends every nearby starting point home in one minute. Even if you are already home, it sends you out on a tiny round trip. Can we redesign the whole family so that you stay put at home, with no abrupt changes for anyone starting nearby?

That last requirement is the heart of [Coron's Open Problem 11.25](https://www.ljll.fr/~coron/Documents/Coron-book.pdf#page=316). We arrived there by following a different question.

## 1 · A question written in Lviv

On 13 August 2017 Alexander Zuyev asked whether a small-time locally controllable system could be stabilized by finite Fourier feedback. The handwritten question occupies [page 57](https://www.math.lviv.ua/szkocka/viewpage.php?page=57) and [page 58](https://www.math.lviv.ua/szkocka/viewpage.php?page=58) of the *Lviv Scottish Book*. An [English transcription](https://mathoverflow.net/questions/302926/the-asymptotic-stability-of-a-control-system) is on MathOverflow.

Feedback decides what to do now from the time and current state. A continuous selection chooses an entire input from the starting state. The latter is an ingredient in stabilization results, so we followed the trail to [Coron's 1995 conjecture](https://www.ljll.fr/~coron/Documents/1995siamarticle.pdf#page=2). The two questions need separate proofs.

## 2 · One number exposes the obstruction

![A continuous change from zero to a positive peak would cross forbidden levels accumulating at zero.](peaks.svg)

In the proposed [polynomial example](https://github.com/spikeyang1030-maker/Coron-Conjecture/blob/main/paper/main.tex), start on the positive last-coordinate ray. Write the first coordinate as *w* and record its peak *m* over a fixed time interval.

1. The zero control at the origin has peak zero. Steering from a nearby positive point on the ray to zero needs a positive peak.
2. Changing the control continuously in strong L¹ changes the peak continuously, even if the time at which it occurs jumps.
3. Proposition 6 of the manuscript excludes a sequence of positive peaks descending to zero for the relevant small trajectories. The intermediate value theorem gives the contradiction.

The orange marks illustrate the ordering only. The difficult part is proving the gaps. The periodic feedback argument adds a separate estimate uniform in the duration. It treats continuous current-state feedback and all maximal forward classical solutions. Discontinuous coefficients and sampled control remain outside this claim.

## 3 · Where do the regular returns live?

![Close but disconnected regular returns compared with a regular return in the zero component.](components.svg)

Take a control that returns the equilibrium to itself. It is **regular** if the derivative of the endpoint with respect to the control is onto. Think of being able to nudge the landing point in any direction to first order. Each dot represents a whole control, not a position in physical space.

For the systems in [002](https://github.com/spikeyang1030-maker/Loop-Connectivity), small-control local controllability supplies arbitrarily small regular returns. The theorem asks where they lie. For every time and every budget, does at least one lie in the connected component containing zero? This is equivalent to continuous null steering with the specified smallness at zero.

The constructive step starts with mere connectedness. Finite chains give approximate paths. Corrections on alternate halves of the time interval then recover exact endpoints. [Read the proof map](https://github.com/spikeyang1030-maker/Loop-Connectivity/tree/main/Loops) or [inspect the Lean statement](https://github.com/spikeyang1030-maker/Loop-Connectivity/blob/main/Loops/Theorem.lean#L79-L95).

## 4 · How the two results fit together

Here is a consequence **conditional on the proof of 001**. For fixed time and sufficiently small L¹ budget, the peak is continuous on the return controls and misses positive levels accumulating at zero. On the zero component it must vanish. Since the system also integrates *w* into a coordinate that returns to zero, *w* has integral zero. Being nonpositive and continuous, it vanishes throughout.

Along these loops the forcing in the last equation has zero first derivative. The endpoint derivative loses that direction. Meanwhile the smooth endpoint choices in §4 give regular returns approaching zero, by differentiating the endpoint identity. Passing to a subsequence puts a forbidden peak between each successive pair. Thus infinitely many distinct components containing regular returns accumulate at zero.

This argument uses the manuscript. The Lean proof covers the general criterion alone. Both pictures are schematics.

## 中文

### 从一份手稿到一个反例

2017 年，Zuyev 在利沃夫问题集里问，能否用周期反馈把系统稳定下来？反馈根据此刻的状态决定下一步。我们沿着镇定理论追到 Coron 更早的猜想，改问能否根据初态一次选好整段控制，并让初态稍变时控制也只稍变。两问相关，各有自己的证明。

第一张图里的橙色叉号是某个坐标在整段运动中不能取得的**峰值**。原点静止时峰值是零。从特定方向的邻近点回到家，峰值却必须为正。只要控制连续变化，峰值就要经过中间的每个数。手稿命题 6 给出一列逼近零的禁值，恰好堵住了这条路。周期镇定部分还需要独立的长时间估计，只覆盖连续的当前状态反馈和全部经典解。

### 从反例到一般定理

第二张图里，一个点代表一整段回路控制。空心圆是零控制。绿色菱形表示正则回路，轻微改变它，就能在一阶近似下把终点向任意方向移动。小控制局部可控性保证能找到任意小的正则回路。关键是它们能否出现在零控制所在的连通分支里。

反例和定理在这里相遇。若 001 的手稿成立，固定时长并取足够小的 L¹ 预算，零分支上的峰值只能为零。回路还要求这个坐标的积分为零，因此该坐标恒为零，端点导数缺失最后一个方向。另一边，任意小的正则回路却存在。用禁值逐个隔开它们，就能找出无穷多个向零聚积的不同分支。**这段推论依赖 001，尚未形式化。** 002 的 Lean 证明给出一般判据，两个图都只作示意。

[Read 001](https://github.com/spikeyang1030-maker/Coron-Conjecture) · [Verify 002](https://github.com/spikeyang1030-maker/Loop-Connectivity) · [Back to the index](../../)
