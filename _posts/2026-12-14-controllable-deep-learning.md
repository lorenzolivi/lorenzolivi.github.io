---
layout: post
title: "Toward Controllable and Robust Deep Learning"
description: "Training can drift into regimes where learning fails. Slides from a talk on steering the learning dynamics into regimes that support the task, and keeping them there."
image: /assets/posts/controllable-deep-learning/regimes.png
---
*Training can drift into regimes where learning fails. Slides from a talk on steering the learning dynamics into regimes that support the task, and keeping them there.*

The slides are **[here (PDF)](/assets/posts/controllable-deep-learning/toward-controllable-and-robust-deep-learning.pdf)**; the papers behind them are listed at the end.

---

Deep learning models work across many domains, yet during training their dynamics can still drift into regimes that undermine learning: gradients vanish, long-range structure stops being learnable, new learning overwrites old. We usually find a good regime by trial and error, tuning learning rates, schedules and initializations until training behaves, and we learn which regime a network ended up in only afterward.

The talk describes the research program I have been working on to change this, by treating robustness as a control problem. Training traces a trajectory through a space of dynamical regimes. The aim is to identify the regimes that support the task, steer training into them, and keep the dynamics there while learning continues.

![Training as a trajectory through the space of dynamical regimes](/assets/posts/controllable-deep-learning/regimes.png)

*Training as a trajectory through the space of dynamical regimes, with familiar failures in the corners. The blue region is the family of viable regimes for the task: left alone (dashed), training can drift out of it; under control (solid), it stays inside.*
{: .caption}

## Learning as a coupled dynamical system

The starting point is that learning is itself a dynamical system with two coupled parts. The network's state evolves under its input, and its parameters evolve under the optimizer. Parameter updates change how the state evolves; the state dynamics shape the gradients, and hence the updates. The time scales of this coupled process describe the regime that training is in, which makes them the natural quantities to observe and steer.

Gated recurrent networks are already dynamical systems, so that is where I started. The program has four steps so far:

1. **Time-scale coupling.** The state dynamics give each neuron its own effective learning rate at each lag, so the network's dynamics shape its own parameter updates.
2. **Learnability.** The coupling weakens with the lag, and with finite data and noisy gradients only the lags where it stays detectable can be learned. Exponential forgetting makes long lags exponentially expensive in data; vanishing and exploding gradients are special cases of that regime.
3. **Anti-collapse.** How fast the coupling decays is set by the distribution of time scales across neurons. A broad, heavy-tailed spectrum gives slow, power-law decay and sustains learning over long horizons; a collapsed one does not.
4. **A Pareto front of control targets.** Broader spectra reach further back in time, but they are harder to steer and statistically more fragile. This trade-off identifies feasible control targets. In experiments with gated RNNs, a simple feedback rule steered most networks to a commanded regime, which then persisted while SGD continued. This step is joint work with [Filippo Maria Bianchi](https://sites.google.com/view/filippombianchi/home).

The [slides](/assets/posts/controllable-deep-learning/toward-controllable-and-robust-deep-learning.pdf) go through each step with its main equations and experiments.

## Where this goes

Two directions come next. The first is to extend the theory beyond gated RNNs, to state-space models, transformers, deep feed-forward networks and graph neural networks. The second is to build feedback control around the Pareto front. A controller would estimate the time-scale spectrum during training and apply bounded adjustments to bring the learning dynamics to a target regime, or into a range of viable ones, and move them along the front as the task's demands change, while SGD keeps fitting the task. The talk ends with the question this raises: can we certify, before acting, that a target is reachable by a deadline within a given control budget?

---

**Slides.** *Toward Controllable and Robust Deep Learning: Dynamical Foundations for Steering the Learning Dynamics.* [PDF](/assets/posts/controllable-deep-learning/toward-controllable-and-robust-deep-learning.pdf)

**Papers.**

- L. Livi, *Time-Scale Coupling Between States and Parameters in Recurrent Neural Networks*, IEEE Transactions on Neural Networks and Learning Systems, 2026. DOI: [10.1109/TNNLS.2026.3764740](https://doi.org/10.1109/TNNLS.2026.3764740). Preprint: [arXiv:2508.12121](https://arxiv.org/abs/2508.12121).
- L. Livi, *Learnability Window in Gated Recurrent Neural Networks*, Physical Review E 114, 035301, 2026. DOI: [10.1103/843n-yshj](https://doi.org/10.1103/843n-yshj). Preprint: [arXiv:2512.05790](https://arxiv.org/abs/2512.05790).
- L. Livi, *Anti-Collapse Dynamics and the Emergence of Multi-Time-Scale Learning in Recurrent Neural Networks*, 2026. Preprint: [arXiv:2606.29519](https://arxiv.org/abs/2606.29519).
- L. Livi and F. M. Bianchi, *A Pareto Front of Control Targets for the Learning Dynamics of Recurrent Neural Networks*, 2026. Preprint: [arXiv:2612.06026](https://arxiv.org/abs/2612.06026).
