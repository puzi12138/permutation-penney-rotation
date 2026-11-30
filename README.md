# The smallest rotation advantage in Penney's game for permutations

[简体中文](README.zh-CN.md) · **English**

This repository contains a self-contained asymptotic proof for the rotation response in Penney's game for permutations.

## Main result

Two distinct length-(k) permutations are tested against successive independent samples from a common continuous distribution. If the first pattern is
[
A=a_1a_2cdots a_k,
]
the rotation response is
[
R(A)=a_ka_1cdots a_{k-1}.
]

Let (T_U) be the first time the relative ranks in a window of length (k) form (U). Then, as (k	oinfty),
[
min_{Ain S_k}
left(Pr(T_{R(A)}<T_A)-rac12ight)
=
rac{1}{4(k+1)}+O(k^{-2}).
]
The pattern (A=23cdots k1) attains the leading constant. The argument uses signed clusters, a uniform bound on cluster contributions, and the exact length-(k+1) coefficient difference.

## Contents

- [Full proof in English](proofs/permutation-penney-rotation.md)
- [完整中文证明](proofs/permutation-penney-rotation.zh-CN.md)

The result concerns the fixed rotation response and its worst case over the first player's pattern. It does not determine the optimal response for every first pattern and does not give an exact finite-(k) formula for the minimum.

## Relation to previous work

Elizalde and Lin introduced the permutation version and proposed the rotation response. Choudhury proved that the response wins for every (kge3), and asked whether the smallest advantage is of order (1/k). The proof in this repository answers that asymptotic question with the leading constant (1/4). It uses the signed-cluster framework developed in Choudhury's work.

- [Elizalde and Lin, *Penney's game for permutations*](https://dmtcs.episciences.org/en/articles/16361)
- [Choudhury, *The Rotation Strategy Wins Penney's Game for Permutations*](https://arxiv.org/abs/2611.28063)

The manuscript was first developed in the companion [mathematical notes repository](https://github.com/puzi12138/math-notes-e-and-grid-snakes).
