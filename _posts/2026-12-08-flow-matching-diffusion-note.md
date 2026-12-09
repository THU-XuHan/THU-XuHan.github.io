---
title: Flow Matching and Diffusion — Sampling by Transporting Noise with an ODE
tags: note
category: note
---

Note: how to sample from a hard-to-sample data distribution by learning a velocity field and integrating an ODE — the shared core of flow matching and diffusion models.

<!--more-->

**Why another note?** I have read many popular blog posts explaining diffusion models, and none of them fully satisfied me: they often go through stochastic differential equations, score functions, or variational bounds before the core idea becomes visible. I find the ODE perspective below the cleanest and most self-contained. All you need is one simple lemma, plus basic probability (conditional expectation) and basic ODEs.

**Goal**: sample from a hard-to-sample $\mathbb P_{data}$ on $\mathbb R^n$ by sampling an easy distribution and transporting the samples.

**The big picture**: seen through the lens of ODEs, flow matching and diffusion are remarkably simple. Both find a vector field $v(x,\sigma)$ such that the solution map of the ODE $dx_\sigma/d\sigma = v(x_\sigma,\sigma)$ pushes an easy-to-sample distribution forward onto the hard-to-sample $\mathbb P_{data}$. The ODE is the bridge between the two distributions: draw a sample at the easy end, follow the ODE to the other end, and you get a data sample. Everything else, such as noise schedules and training losses, is about how to choose and learn this vector field.

## Setup

- $Y\sim\mathbb P_{data}$: data, $Y\in\mathbb R^n$
- $U\sim\mathbb P_{noise}$: noise, easy to sample (may depend on $Y$)
- $X_\sigma := Y+\sigma U$: noised data at scalar level $\sigma\in[0,1]$ (flow matching) or $\sigma\in[0,\infty)$ (diffusion); a random line in $\sigma$ with velocity $U$
- $\mathbb P_\sigma := \mathrm{Law}(X_\sigma)$, the distribution of $X_\sigma$; $\mathbb P_0 = \mathbb P_{data}$
- Velocity field $v^\*\_\sigma(x) := \mathbb E[U\mid X_\sigma = x]$: average velocity of the random lines passing through $x$ at level $\sigma$

## Overview: sampling via an ODE

- ODE (ordinary differential equation): $dx_\sigma/d\sigma = v^\*\_\sigma(x_\sigma)$, where $x_\sigma\in\mathbb R^n$ is a deterministic trajectory
- Flow map $\Phi_\sigma: x\mapsto x_0$ integrates the ODE backward from state $x$ at level $\sigma$ to level $0$ (assuming the ODE is well-posed); $\Phi_0=\mathrm{id}$ (identity map)

The key fact below holds at **every** level $\sigma$, not just one special endpoint: whichever $\sigma$ we start from, integrating the ODE back to level $0$ turns $\mathbb P_\sigma$ into $\mathbb P_{data}$. This gives us freedom. In practice, we pick a level $\sigma_{max}$ at which $\mathbb P_{\sigma_{max}}$ is easy to sample (e.g., close to a Gaussian), and start the ODE there.

**Lemma**: $(\Phi_\sigma)^{\sharp}\mathbb P_\sigma = \mathbb P_{data}$ for all $\sigma$, where the pushforward is $(\Phi_\sigma)^{\sharp}\mathbb P_\sigma(A) := \mathbb P_\sigma(\Phi_\sigma^{-1}(A))$ for measurable $A\subseteq\mathbb R^n$. Equivalently, $\Phi_\sigma(X_\sigma)\overset{d}{=}Y$ ($\overset{d}{=}$: equal in distribution): carrying states at level $\sigma$ back to level $0$ turns $\mathbb P_\sigma$ into $\mathbb P_{data}$.

- Implication: if some level $\sigma_{max}$ has an easy-to-sample $\mathbb P_{\sigma_{max}}$, then $x\sim\mathbb P_{\sigma_{max}}$ gives $\Phi_{\sigma_{max}}(x)\sim\mathbb P_{data}$, where $\Phi_{\sigma_{max}}$ comes from $v^\*\_\sigma$ by numerical ODE integration.
- Two questions: (1) why does the lemma hold? (2) how do we get $v^\*\_\sigma$?

## (1) Proof of the lemma

It suffices to show, for every smooth bounded $f:\mathbb R^n\to\mathbb R$,

$$
\frac{d}{d\sigma}\,\mathbb E\big[f(\Phi_\sigma(X_\sigma))\big] = 0,
$$

because then $\mathbb E[f(\Phi_\sigma(X_\sigma))] = \mathbb E[f(\Phi_0(X_0))] = \mathbb E[f(Y)]$, i.e., $\Phi_\sigma(X_\sigma)\overset{d}{=}Y$.

By the chain rule with $dX_\sigma/d\sigma = U$,

$$
\frac{d}{d\sigma}\,\mathbb E\big[f(\Phi_\sigma(X_\sigma))\big] = \mathbb E\Big[\nabla f(\Phi_\sigma(X_\sigma))^\top\big(\partial_\sigma\Phi_\sigma(X_\sigma) + J_x\Phi_\sigma(X_\sigma)\,U\big)\Big],
$$

where $\nabla f$ is the gradient of $f$, $\partial_\sigma\Phi_\sigma$ the partial derivative of $\Phi_\sigma$ in $\sigma$, and $J_x\Phi_\sigma$ its Jacobian in $x$. Condition on $X_\sigma$ (tower property): every factor except $U$ is a function of $X_\sigma$, the expression is linear in $U$, and $\mathbb E[U\mid X_\sigma] = v^\*\_\sigma(X_\sigma)$, so

$$
\frac{d}{d\sigma}\,\mathbb E\big[f(\Phi_\sigma(X_\sigma))\big] = \mathbb E\Big[\nabla f(\Phi_\sigma(X_\sigma))^\top\big(\partial_\sigma\Phi_\sigma(X_\sigma) + J_x\Phi_\sigma(X_\sigma)\,v^*_\sigma(X_\sigma)\big)\Big].
$$

The term in parentheses is $0$ everywhere: $\Phi_\sigma(x_\sigma) = x_0$ is constant along each ODE trajectory, and every point $(x,\sigma)$ lies on one, so

$$
0 = \frac{d}{d\sigma}\Phi_\sigma(x_\sigma) = \partial_\sigma\Phi_\sigma(x_\sigma) + J_x\Phi_\sigma(x_\sigma)\,v^*_\sigma(x_\sigma). \qquad\blacksquare
$$

**Intuition**: the ODE moves each point with the average velocity of the random lines through it, so the deterministic flow has the same marginals $\mathbb P_\sigma$ as the random lines.

## (2) Learning $v^\*\_\sigma$

Regress $U$ on $X_\sigma$ with a neural net $v_\theta(x,\sigma)$ with parameters $\theta$. For fixed $\sigma$:

$$
\min_\theta\ \mathbb E_{(Y,U)}\big[\lVert v_\theta(X_\sigma,\sigma)-U\rVert_2^2\big]
$$

- The minimizer $\theta^\star$ (for an expressive enough net) gives $v_{\theta^\star}(x,\sigma) = \mathbb E[U\mid X_\sigma = x] = v^\*\_\sigma(x)$. Why: the loss is $\mathbb E\big[\mathbb E[\lVert v_\theta(X_\sigma,\sigma)-U\rVert_2^2\mid X_\sigma]\big]$, and the inner problem is solved by the conditional mean since $\arg\min_y\mathbb E[(y-Z)^2] = \mathbb E[Z]$ for any random variable $Z$. The squared $\ell_2$ (Euclidean) metric is what makes the minimizer a mean.
- One net with $\sigma$ as an input covers all levels (alternative: a separate net per $\sigma$). Train on samples $(Y_i,U_i,\sigma_i)$, $i=1,\dots,N$, with $X_{\sigma_i} = Y_i+\sigma_iU_i$.
- Generate: draw $x\sim\mathbb P_{\sigma_{max}}$ and integrate $dx_\sigma/d\sigma = v_{\theta^\star}(x_\sigma,\sigma)$ from $\sigma_{max}$ down to $0$ to get new samples $\hat Y_1,\dots,\hat Y_m\sim\mathbb P_{data}$.

### Design choices of $U$

Let $\varepsilon\sim\mathcal N(0,I_n)$ be standard Gaussian independent of $Y$ ($I_n$: $n\times n$ identity).

- **Flow matching**: $U=\varepsilon-Y$, $\sigma\in[0,1]$. Then $X_\sigma=(1-\sigma)Y+\sigma\varepsilon$ and $X_1=\varepsilon$, so $\mathbb P_1=\mathcal N(0,I_n)$ exactly ($\sigma_{max}=1$).
- **Diffusion**: $U=\varepsilon$, $\sigma\in[0,\infty)$. Then $X_\sigma=Y+\sigma\varepsilon$ and $X_\sigma/\sigma = Y/\sigma+\varepsilon\xrightarrow{d}\mathcal N(0,I_n)$ as $\sigma\to\infty$ ($\xrightarrow{d}$: convergence in distribution), so $\mathbb P_{\sigma_{max}}\approx\mathcal N(0,\sigma_{max}^2I_n)$ for large $\sigma_{max}$.

**Remark (re-parameterization)**: $U=(X_\sigma-Y)/\sigma$ for $\sigma>0$, so $v^\*\_\sigma(x) = \big(x-\mathbb E[Y\mid X_\sigma=x]\big)/\sigma$. Learning the denoiser $\mathbb E[Y\mid X_\sigma=x]$ is equivalent.

## Open questions

- Flow matching vs. diffusion: flow matching starts sampling from an exact Gaussian, diffusion from an approximate one. How well does each work in practice?
- Generalization: in practice the loss uses the empirical distribution of $Y_1,\dots,Y_N$, and its exact minimizer only reproduces the training samples. Generating genuinely new samples relies on early stopping and the generalization of neural nets, which is swept under the rug.
