---
title: "只有分布内的数据，能给出分布偏移下的最坏风险界吗？"
tags: note-中文版
category: note-中文版
excerpt: "不留测试集，风险界还能有多紧？我们用 Pick-to-Learn 在 MNIST 上训练了一个网络。仅凭训练数据算出的界，与用 4,000 张独立测试图片算出的界非常接近。"
---

[English version](/note/2026/12/31/ood-risk.html) · [arXiv](https://arxiv.org/abs/2612.50624) · [论文 PDF](https://arxiv.org/pdf/2612.50624)

这是我的第一篇理论工作！非常感谢两位合作者 **Nicolas Lanzetti** 和 **Dario Paccagnan**，和我一起完成了这篇论文 [*Tight out-of-distribution assessment and certification of learning-based methods*](https://arxiv.org/abs/2612.50624)。

1. **只需要分布内的数据。** 给定平均运输代价的预算，我们只用原分布的样本，就能给出最坏分布下出错概率的上下界。
2. **研究一维 CDF，绕开维数灾难。** 我们用失效代价的累积分布函数（CDF）构造了高置信度的有限样本界。它对所有 ε > 0 同时成立，[收敛速率不显含输入维数](https://arxiv.org/pdf/2612.50624#page=14)。
3. **我们的界具有 Pareto 最优性。** 这是我们在 arXiv 第一版发布后的新发现。

## 四个实验

### 用 Pick-to-Learn（P2L）训练，不留测试集也能得到很紧的界
{: #p2l }

在 MNIST 上，**我们只用训练数据就能给出网络最坏错误率的上下界**。作为对照，我们用 4,000 张独立测试图片给同一个网络再算了一组界。以旋转和平移为例，当平均偏移代价 ε = 0.25 时，两组上界完全相同，下界只差 0.7 个百分点。

| 计算风险界所用的数据 | 下界 | 上界 |
|:---|---:|---:|
| **仅用训练数据** | **11.7%** | **14.8%** |
| 4,000 张测试图片 | 12.4% | 14.8% |

为什么可以复用训练数据？在这个实验中，P2L 每轮挑出一张被分错的图片，再用所有已选图片更新网络。固定随机种子后，仅靠从 60,000 张训练图片中选出的 1,472 张，就能重现同一个网络。根据[推论 3.3](https://arxiv.org/pdf/2612.50624#page=18)，利用已选图片的数量和其余每张图片的失效代价，我们就能算出置信度为 95% 的上下界，对所有 ε > 0 同时成立。

<figure>
  <a href="/images/ood-risk/mnist-p2l.png"><img src="/images/ood-risk/mnist-p2l.png" width="2136" height="1420" loading="lazy" alt="在刚体变换和遮挡两种偏移下，仅用训练数据得到的蓝色区间与测试集算出的虚线几乎重合。下方展示了轻微变化如何让网络认错手写数字。" /></a>
  <figcaption><a href="https://arxiv.org/pdf/2612.50624#page=22">图 4</a> · 蓝色区域是仅用训练数据算出的界，橙色虚线是用 4,000 张测试图片算出的参考界。黑线是另用 5,000 张图片估计的经验最坏错误率，在表中的条件下为 13.7%。</figcaption>
</figure>

### 哪个网络更经得起运动模糊？

一张图片至少要模糊到什么程度，分类器才会认错？这个最小的模糊强度就是它的失效代价。

在清晰的 CIFAR-10 图片上，普通网络的错误率更低，只有 5.4%，鲁棒网络则是 7.2%。但当平均运动模糊强度达到 ε = 0.6 时，排名反过来了。只用 1,000 张清晰的测试图片，我们就能把两个网络的最坏错误率限定在两个互不重叠的区间内。普通网络为 **93.8%–98.1%**，鲁棒网络为 **49.1%–60.3%**。

<figure>
  <a href="/images/ood-risk/cifar10.png"><img src="/images/ood-risk/cifar10.png" width="1800" height="921" loading="lazy" alt="运动模糊和对比度下降时，鲁棒网络的最坏错误率上升得比普通网络慢。" /></a>
  <figcaption><a href="https://arxiv.org/pdf/2612.50624#page=20">图 2</a> · 虚线是用 1,000 张图片算出的上下界，实线是用另外 9,000 张图片算出的经验曲线。</figcaption>
</figure>

### 保形预测的覆盖率会下降多少？

许多样本点紧贴预测集边界的内侧，稍微挪一下就会跑到外面去。平均位移只需达到 0.05，经验漏覆盖率就能从 **0.9% 升到 30.0%**。只用构造这个预测集时的 1,000 个校准样本，我们就能将最坏漏覆盖率限定在 **25.9%–34.6%** 之间。

<figure>
  <a href="/images/ood-risk/conformal.png"><img src="/images/ood-risk/conformal.png" width="1790" height="627" loading="lazy" alt="左图的经验漏覆盖率曲线位于蓝色带内，右图中预测集边界附近的红点随偏移预算增加而增多。" /></a>
  <figcaption><a href="https://arxiv.org/pdf/2612.50624#page=24">图 5</a> · 右侧的红点标出了最坏情形下被移出预测集的样本。</figcaption>
</figure>

### 维数升高后，风险界还紧吗？

我们固定基金数量，把基金投资的股票数量从 **2 只增加到 500 只**。在 ε = 0.1 时，我们比较了投资组合收益低于目标的最坏概率上界和对应的经验值。在所有测试维数下，两者的平均差距都不超过 **3.2 个百分点**。有意思的是，差距最大的时候恰好只有两只股票。

<figure>
  <a href="/images/ood-risk/portfolio.png"><img src="/images/ood-risk/portfolio.png" width="1920" height="762" loading="lazy" alt="股票数量从 2 增至 500 时，蓝色风险界始终紧贴黑色经验曲线，Wasserstein DRO 上界从 5 只股票起就达到 1。" /></a>
  <figcaption><a href="https://arxiv.org/pdf/2612.50624#page=28">图 8</a> · 每个点取 100 次实验的均值，阴影表示一个标准差。</figcaption>
</figure>
