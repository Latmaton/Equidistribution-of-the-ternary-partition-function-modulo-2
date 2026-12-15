# Parity equidistribution for partition functions modulo 2

This repository contains proofs of joint parity equidistribution for
partition functions into powers of odd bases.

## Every fixed odd prime base

Let $b_p(n)$ denote the number of partitions of $n$ into powers of a
fixed odd prime $p$, with repetitions allowed. Equivalently, it is the
number of representations of $n$ as a sum of distinct elements of
$\{2^a p^b:a,b\geq0\}$.

For every fixed odd prime $p$, every fixed $m\geq1$, and every
$(e_0,\ldots,e_{m-1})\in\{0,1\}^m$, the proof establishes
\[
\#\{1\leq n\leq x:
b_p(p^j n)\equiv e_j\pmod2\ (0\leq j<m)\}
=\frac{x}{2^m}+o(x).
\]

[**Read the proof for every odd prime base**](proof.md).

## The ternary case

For $p=3$, the result gives joint equidistribution of
\[
\big(f_{2,3}(n),f_{2,3}(3n),\ldots,f_{2,3}(3^{m-1}n)\big).
\]
Every one of the $2^m$ parity patterns has natural density $2^{-m}$.
In particular, the one-dimensional case proves Conjecture 2 of
Ding, Liu and Z. Wang.

[**Read the original ternary proof**](ternary-proof.md).

## Reference

Y. Ding, H. Liu and Z. Wang, [Note on a theorem of Birch--Erdős and
m-ary partitions](https://doi.org/10.1016/j.jnt.2025.07.009),
*Journal of Number Theory* **279** (2026), 910--928.
[Preprint, Conjecture 2 on page 3](https://arxiv.org/pdf/2503.11676#page=3).
