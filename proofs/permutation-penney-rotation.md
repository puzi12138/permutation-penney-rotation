# The smallest rotation advantage in Penney's game for permutations

**English** · [简体中文](permutation-penney-rotation.zh-CN.md)

Two players choose distinct permutations of length $k\ge3$. Observe an infinite sequence of independent samples from the same continuous distribution. A pattern $U$ occurs when the relative ranks in a consecutive window of $k$ observations form $U$. Let $T_U$ be the number of observations when $U$ first occurs. If the first player chooses $A=a_1a_2\cdots a_k$, the rotation response is $B=R(A)=a_ka_1\cdots a_{k-1}$, moving the last entry to the front. Elizalde and Lin proposed this response, and Choudhury proved that it wins with probability greater than $1/2$. Question 7.2 of Choudhury's paper asks for the order of the smallest advantage. [Elizalde and Lin, *Penney's game for permutations*](https://dmtcs.episciences.org/en/articles/16361) · [Choudhury, Question 7.2, p. 11](https://arxiv.org/pdf/2611.28063v1#page=11)

**Result.** As $k\to\infty$,

```math
\min_{A\in S_k}\left(\Pr(T_{R(A)}\lt T_A)-\frac12\right)
=\frac{1}{4(k+1)}+O(k^{-2}).
```

In particular, $k$ times the smallest advantage tends to $1/4$. The response to $A=23\cdots k1$ attains that leading constant. The proof uses Choudhury's signed clusters and bounds the sum of the two cluster series as well as their difference. The sum determines the denominator that converts cluster counts into probabilities. [Choudhury, §§2–4](https://arxiv.org/abs/2611.28063v1)

## Signed clusters and first occurrences

Number window starts from zero. Call a start a *target* if its window has pattern $A$ or $B$. An ordering of the first $n$ observations is their relative order, and each of the $n!$ orderings has probability $1/n!$. A cluster on such an ordering marks target starts including $0$ and $n-k$, with every gap between successive marked starts less than $k$. A set of $s$ marks has weight $(-1)^s$. For $`U\in\{A,B\}`$, let $c_n^U$ sum the cluster weights with final pattern $U$ over all orderings of length $n$, and put

$$
C_U=\sum_{n\ge k}\frac{c_n^U}{n!},\qquad
D=C_A-C_B,\qquad E=C_A+C_B.
$$

Let $T=\min(T_A,T_B)$ and $F=\sum_{n\ge0}\Pr(T>n)=\mathbb E[T]$. Disjoint $k$-observation windows give independent chances $2/k!$ of a target, so $T$ is almost surely finite and $F<\infty$. The cluster sums converge absolutely by the bounds below. They satisfy

```math
\Pr(T_A\lt T_B)=-FC_A,\qquad \Pr(T_B\lt T_A)=-FC_B.
```

To see the signs and the factor $F$, fix an ordering of length $n$ with final pattern $U$. Mark the final occurrence and any subset of earlier targets. Assign sign $(-1)^{|M|-1}$ to the resulting set of marks $M$. The alternating sum over earlier marks counts the ordering once if the final occurrence is the first target, and zero otherwise. Split $M$ at the last gap of size at least $k$, or take the whole marked sequence if it has no such gap. If the final cluster begins at position $s$, the preceding marks lie entirely within the first $s$ observations. Summing the signs of all choices of those preceding marks contributes $1$ exactly when the prefix avoids both patterns. The final cluster contributes its weight multiplied by $-1$. For fixed $s$, the prefix and cluster occupy disjoint observations, so their relative orders are independent. This gives

$$
\Pr(T=n,\ T_U=T)=-\sum_{s=0}^{n-k}\Pr(T>s)\frac{c_{n-s}^U}{(n-s)!}.
$$

Absolute convergence permits summing over $n$. As the two patterns are distinct, the race has a unique winner. Adding and subtracting the two win probabilities gives

```math
1=-FE,\qquad \Pr(T_B\lt T_A)-\frac12=\frac{FD}{2}.
```

This is Choudhury's cluster identity, including its consequence for the sum of the win probabilities. [Choudhury, Lemma 2.2 and Proposition 3.4](https://arxiv.org/pdf/2611.28063v1#page=3)

## Uniform bounds for the cluster coefficients

For $d\ge1$, write $G_d$ for the event that targets occur at starts $0$ and $d$, connected by actual target starts whose successive gaps are all less than $k$. The sum of cluster weights for an individual ordering lies in $`\{-1,0,1\}`$ and vanishes outside $G_d$. For a short proof, list the actual target starts as $0=t_1<\cdots<t_m=d$ and let $w_j$ be the weight sum of marked chains from $t_1$ to $t_j$. Then $w_1=-1$. Appending $t_j$ to a chain reverses its sign, so for $j>1$,

```math
w_j=-\sum_{\substack{i\lt j\\t_j-t_i\lt k}}w_i.
```

Let $S_j=\sum_{i=1}^j w_i$, with $S_0=0$. The indices in the sum form a suffix of $1,\ldots,j-1$, so $S_j$ equals an earlier $S_i$. Consequently $`S_j\in\{0,-1\}`$ and $`w_j\in\{-1,0,1\}`$. A gap of at least $k$ prevents any group of marks from connecting across it. Each ordering has a unique final label if it ends in a target. Thus the same bound applies to the two combinations

$$
\frac{|c_{k+d}^A\pm c_{k+d}^B|}{(k+d)!}\ \le\ \Pr(G_d).
$$

For $1\le d<k$, specify the two endpoint patterns. Their common $k-d$ entries have a fixed relative order if the patterns are compatible. The $d$ entries exclusive to each window form two internally ordered lists. A shuffle of the lists determines the remaining comparisons, since the endpoint patterns already compare every exclusive entry with every common entry. There are at most $\binom{2d}{d}$ shuffles and four choices of endpoint labels. Therefore

$$
\Pr(G_d)\le\frac{4\binom{2d}{d}}{(k+d)!}
\le\frac{4}{k!}\left(\frac4{k+1}\right)^d.
$$

For $d\ge k$, the two endpoint windows are disjoint. Between them take $\lfloor(d-k)/L\rfloor$ consecutive disjoint blocks of $L=2k-2$ observations. Each block contains $k-1$ possible full window starts, and $G_d$ forces at least one target among them. In fact, a run of $k-1$ consecutive absent starts between two targets would force a gap of at least $k$. With $p=2/k!$ and $q=(k-1)p$, the chance of a target in a block is at most $q$. The endpoint windows and the blocks use disjoint observations. This yields

```math
\sum_{d\ge k}\Pr(G_d)
\le p^2\sum_{d\ge k}q^{\lfloor(d-k)/L\rfloor}
=\frac{8(k-1)}{k!\,[k!-2(k-1)]}.
```

These estimates also give absolute convergence for $C_A$ and $C_B$ individually. The long part is $O(1/(k^2 k!))$, as is the geometric sum for $2\le d<k$. These bounds are independent of $A$. The single term $d=1$ is $O(1/(k k!))$. At $d=0$ the two coefficients are both $-1$, from the one-mark clusters. Writing $\Delta(A)=c_{k+1}^A-c_{k+1}^B$, we obtain

$$
E=-\frac2{k!}+O\left(\frac{1}{k k!}\right),\qquad
D=\frac{\Delta(A)}{(k+1)!}+O\left(\frac{1}{k^2 k!}\right).
$$

The bound for the sum $E$ uses the same per-ordering estimate as the one for $D$. [Choudhury, Lemmas 3.1–3.3 and 4.1](https://arxiv.org/pdf/2611.28063v1#page=4)

## The coefficient at length $k+1$

Write $N_1(U,V)$ for the number of orderings of length $k+1$ with patterns $U$ and $V$ at starts $0$ and $1$. When both windows are targets the only cluster marks both, so its sign is positive. Thus

$$
\Delta(A)=N_1(A,A)+N_1(B,A)-N_1(A,B)-N_1(B,B).
$$

For a compatible pair $U,V$, the two exclusive entries have fixed positions relative to the common sorted entries. There are two orders precisely when the exclusive entries fall in the same gap of the common sorted list, and one otherwise. The gap indices are $u_1-1$ for the first window and $v_k-1$ for the second, counting from zero below the smallest common entry. In the pair $(B,A)$ the common windows match and both exclusive ranks are $a_k$, so $N_1(B,A)=2$. In $(A,B)$ the exclusive ranks $a_1$ and $a_{k-1}$ differ, giving at most one order.

A pattern $U$ can follow itself at a shift of one only when all its successive comparisons have the same direction. Indeed, equality of the ranks on the shifted common positions forces the signs of comparisons one position apart to agree. Thus $N_1(U,U)=0$ unless $U$ is monotone, when it equals $1$. If $B$ is monotone, the last comparison in $A$ goes against that direction, whereas the corresponding comparison in the prefix of $B$ follows it. So $(A,B)$ is incompatible. Hence the two subtracted counts have sum at most one, and $1\le\Delta(A)\le3$. For $A=23\cdots k1$ with $B=12\cdots k$, the four terms in order are $0,2,0,1$, giving $\Delta(A)=1$. [Choudhury, Lemma 4.2](https://arxiv.org/pdf/2611.28063v1#page=7)

## Taking the minimum

The identity $1=-FE$ and the estimate for $E$ give $F=(k!/2)(1+O(k^{-1}))$. For every $A$,

```math
\Pr(T_{R(A)}\lt T_A)-\frac12
=\frac{FD}{2}
=\frac{\Delta(A)}{4(k+1)}+O(k^{-2}),
```

with the same error bound for all patterns of length $k$. Thus $\Delta(A)\ge1$ gives the lower bound for the minimum, and the pattern $23\cdots k1$ supplies the matching upper bound.
