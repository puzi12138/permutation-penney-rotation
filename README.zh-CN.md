# 排列版 Penney 游戏中的最小旋转优势

[English](README.md) · **简体中文**

本仓库收录排列版 Penney 游戏中旋转应对策略的渐近证明。

## 主结果

两位玩家选择不同的 $`k`$ 阶排列，并从同一个连续分布独立抽样。若先手选择

```math
A=a_1a_2\cdots a_k,
```

旋转应对为

```math
R(A)=a_ka_1\cdots a_{k-1}.
```

记 $`T_U`$ 为长度为 $`k`$ 的连续窗口首次出现排列 $`U`$ 的时刻。则当 $`k\to\infty`$ 时，

```math
\min_{A\in S_k}\left(\Pr(T_{R(A)}\lt T_A)-\frac12\right)
=\frac{1}{4(k+1)}+O(k^{-2}).
```

取

```math
A=23\cdots k1
```

可以达到首项常数。证明使用带符号簇、簇贡献的统一界，以及长度 $`k+1`$ 时的精确系数差。

## 文件

- [英文完整证明](proofs/permutation-penney-rotation.md)
- [中文完整证明](proofs/permutation-penney-rotation.zh-CN.md)

结论研究的是固定的旋转应对策略，并对先手排列取最坏情形。它没有确定每个先手排列的最优应对，也没有给出最小优势在每个有限 $`k`$ 下的精确公式。

## 与已有工作的关系

Elizalde 与 Lin 提出了排列版游戏及旋转应对。Choudhury 证明旋转应对对每个 $`k\ge3`$ 都获胜，并提出最小优势是否为 $`1/k`$ 量级的问题。本仓库的证明回答了这个渐近问题，并确定首项常数 $`1/4`$。证明沿用 Choudhury 的带符号簇框架。

- [Elizalde 与 Lin，*Penney's game for permutations*](https://dmtcs.episciences.org/en/articles/16361)
- [Choudhury，*The Rotation Strategy Wins Penney's Game for Permutations*](https://arxiv.org/abs/2611.28063)

更多课题与成果见[数学研究目录](https://github.com/puzi12138/math-research/blob/main/README.zh-CN.md)。
