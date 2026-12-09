---
layout: article
titles:
  # @start locale config
  en      : &EN       Publications
  en-GB   : *EN
  en-US   : *EN
  en-CA   : *EN
  en-AU   : *EN
  zh-Hans : &ZH_HANS  学术发表
  # @end locale config
key: page-publications
---
So far, my works consist of 3 topics as shown below. Below are my selected publications. For more details, please check my [Google Scholar](https://scholar.google.com/citations?user=XLGOc58AAAAJ&hl=en).

### 1. Stochastic and Large-Scale Optimization

Many problems in power systems and control involve convex programs with a huge number of constraints, e.g., scenario programs and security-constrained optimal power flow. We developed a Basis-Retaining Clarkson's algorithm that solves them up to ~95x faster than a full solver, with provable guarantees. See also the [note](/note/2026/12/08/basis-retaining-clarkson-note.html).

1. **H. Xu, R. Chen, Y. Xie, S. H. Low, “An Efficient Basis-Retaining Clarkson's Algorithm for Convex Programs with Many Constraints,” accepted by the IEEE Conference on Decision and Control (CDC), 2026.**

### 2. Deep Reinforcement Learning

In the past few years, deep reinforcement learning (DRL) has been widely used in power systems. However, most of the existing works are based on centralized DRL algorithms, which are not suitable for large-scale power systems. We have developed a decentralized DRL algorithms to solve this problem.

1. **H. Xu, Guannan Qu, “A Scalable Network-Aware Multi-Agent Reinforcement Learning Framework for Decentralized Inverter-based Voltage Control,” in IEEE Transactions on Smart Grid, 2024. (Under review)**[link](https://arxiv.org/abs/2312.04371)

1. H. Xu, Guannan Qu, “A Scalable Network-Aware Multi-Agent Reinforcement Learning Framework for Distributed Converter-based Microgrid Voltage Control”, in NeurIPS 2023 Workshop. (Poster)[link](https://neurips.cc/virtual/2023/76895)

### 3. Specialized Simulation Algorithms

In many cases, simulation is the best tools to analyze some complex systems, since it's the most straightforward way to understand the system. However, simulation is often time-consuming and inefficient, especially for large-scale systems. Specifically, we focus on the simulation of power electronics-based power systems (PEPS). We have developed several specialized simulation algorithms to accelerate the simulation of PEPS. 

1. **H. Xu et al., “Topology-Aware Matrix Partitioning Method for FPGA Real-Time Simulation of Power Electronics Systems,” IEEE Trans. Ind. Electron., 2023.**[link](https://ieeexplore.ieee.org/abstract/document/10242237)

1. **H. Xu et al., “Numerical Derivative-based Flexible Integration Algorithm for Power Electronic Systems Simulation Considering Nonlinear Components,” IEEE Trans. Ind. Electron., 2023.**[link](https://ieeexplore.ieee.org/abstract/document/10342664)

1. H. Xu et al., “FPGA-Based Implicit-Explicit Real-time Simulation Solver for Railway Wireless Power Transfer with Nonlinear Magnetic Coupling Components,” IEEE Transactions on Transportation Electrification, 2023.[link](https://ieeexplore.ieee.org/abstract/document/10318137)
