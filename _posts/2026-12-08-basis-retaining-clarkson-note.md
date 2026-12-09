---
layout: article
title: Basis-Retaining Clarkson's Algorithm — Solving Convex Programs with Millions of Constraints, Up to ~95× Faster
key: 10006
tags: note
category: note
lang: en
mathjax: true
---

Note on our work (accepted by **CDC 2026**) with Richard Chen, Yiheng Xie, and Steven H. Low (Caltech): a simple twist on a classic randomized algorithm — *keep the basis between iterations* — that speeds up convex programs with a huge number of constraints by one to two orders of magnitude, with provable guarantees.

<!--more-->

## The problem: far more constraints than variables

Many problems in control and engineering have $m \gg n$: many more constraints than decision variables.

- **Power systems**: security-constrained OPF must respect every contingency scenario, and renewable/load uncertainty multiplies the count further.
- **Scenario programs**: the scenario approach to chance-constrained optimization needs a large number of sampled scenarios to reach a target confidence level.
- **Machine learning / MPC**: SVMs on massive datasets, real-time model-predictive control.

Solving the full problem directly can be prohibitively slow. But there is a lot of structure to exploit.

## The key idea: only a few constraints matter

An optimal solution of a convex program is determined by a small subset of constraints, called a **basis**, whose size is at most the number of variables $n$ (the *combinatorial dimension* $\delta \le n$). Everything else is redundant. So instead of solving the full problem, **search for the basis** and solve the tiny problem it defines.

Clarkson's classic algorithm does this by repeatedly solving small subproblems on random samples and up-weighting (doubling) the constraints that are violated. It works, but:

1. the subproblems it solves keep growing, and
2. the basis found in each round is used only indirectly (to update weights), then thrown away.

## Our fix: Basis-Retaining Clarkson (BRC)

Each iteration of BRC:

1. solves the subproblem on the current constraint set $I\_i$ and gets a basis $B\_i$ and solution $x\_i$;
2. finds the constraints violated by $x\_i$; if there are none, **done**;
3. doubles the weights of the violated constraints;
4. builds the next subproblem as **the retained basis $B\_i$ plus $r$ fresh weighted samples**.

Retaining the basis is a one-line change, but it matters in two ways:

- **Bounded subproblems**: every subproblem has at most $r+\delta$ constraints — no growth across iterations.
- **Monotone progress**: the objective strictly increases whenever a sampled constraint hits a violated one, so the method can't cycle.

We also propose **VR-BRC**, a heuristic variant that samples *only* from the violated constraints. It has no global guarantee, but it is the fastest method in practice.

## What we prove

- **Finite termination**: BRC terminates in finitely many iterations with probability one and returns the exact optimum, for *any* sample size $r \ge 1$ (a Borel–Cantelli argument). A wrong guess of $\delta$ costs speed, never correctness.
- **Iteration complexity**: with $r = c\,\delta^2$, BRC terminates after an expected $O(\delta \log m)$ iterations — matching Clarkson's inner loop.
- **Light-tailed violations (new)**: we generalize Clarkson's double-counting argument from single violated constraints to subsets of $k$ of them. The result: the weight of violated constraints $V$ in a round satisfies

$$
\mathbb P\Big[\mu(V) \ge k\cdot\frac{\mu([m])\,\delta}{r}\Big] \le \frac{k}{e^{k-1}},
$$

i.e., it decays *exponentially* in $k$, and the violated fraction shrinks like $1/r$. With $r = l\delta$, at most an $O(1/l)$ fraction of constraints is violated per round with high probability. This motivates using a much smaller sample size, $r = O(\delta)$, than the $O(\delta^2)$ that Clarkson's analysis requires.

## Results: orders of magnitude faster

Six benchmarks: four classic computational-geometry / LP problems (fully random, unit sphere, linear box, ellipsoid box) and two real-world **security-constrained OPF** instances on the SciGRID Germany network (up to $m = 113{,}760$ constraints, $n = 2485$ variables). Solving time in seconds (mean over five runs; MOSEK backend):

| Benchmark | Full solver | Clarkson's SA | **BRC** | **VR-BRC** | VR-BRC speedup vs. full |
|---|---|---|---|---|---|
| Ellipsoid box ($m$=12,800, $n$=12) | 53.49 | 3.35 | 1.57 | **0.56** | ~95× |
| Linear box ($m$=20,000, $n$=40) | 72.49 | 40.23 | 2.00 | **1.32** | ~55× |
| Unit sphere ($m$=10,000, $n$=40) | 9.56 | 16.81 | 0.90 | **0.54** | ~18× |
| Fully random ($m$=20,000, $n$=40) | 34.24 | 20.17 | 1.72 | **1.25** | ~27× |
| Contingency ($m$=58,776, $n$=2485) | 37.59 | 18.97 | 3.78 | **1.17** | ~32× |
| Large contingency ($m$=113,760, $n$=2485) | 123.02 | 21.04 | 6.96 | **2.08** | ~59× |

Takeaways:

- BRC and VR-BRC beat the **full solver** on every benchmark, by roughly 10–35× (BRC) and 18–95× (VR-BRC).
- They beat **Clarkson's SA** too — by up to ~30× (VR-BRC) and ~20× (BRC), and by more over GA+SA — and keep working where Clarkson's SA with a small sample size $r=3\delta$ fails to converge within 1,000 iterations.
- The advantage grows with problem size: on the largest power-system instance, the full solver takes about two minutes, VR-BRC about two seconds.

## Why it matters

- **Real-time decision-making**: solving large scenario programs in seconds rather than minutes puts chance-constrained operation and contingency screening within reach of real-time use.
- **General**: works for LPs, SOCPs, and other convex programs — not just LPs like specialized simplex- or interior-point-based constraint-reduction methods.
- **Safe**: exact optimum with probability one; no approximation of the scenario set (unlike scenario reduction).
- **Plug-and-play**: it only needs an off-the-shelf solver for small subproblems; the basis comes straight from the active constraints / dual variables.

## Open question

BRC works remarkably well with $r = O(\delta)$ samples, while our $O(\delta\log m)$ iteration bound needs $r = O(\delta^2)$. The tail bound above is a first step toward explaining this gap, but a full theory for the linear-sample regime — and for why retaining the basis helps so much — is still open.
