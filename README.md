# Equidistribution of the ternary partition function modulo 2

Let $`f_{2,3}(n)`$ be the number of partitions of $`n`$ into powers of three. Equivalently, it counts the ways to write $`n`$ as a sum of distinct integers of the form $`2^a3^b`$ with $`a,b\ge 0`$.

How often is $`f_{2,3}(n)`$ even? The answer is half the time, as Ding, Liu and Wang [conjectured](https://arxiv.org/pdf/2503.11676#page=3).

[**Read the proof**](proof.md)

The proof gives a joint distribution result. For any fixed $`m\ge1`$, each of the $`2^m`$ possible parity patterns of

```math
\big(f_{2,3}(n), f_{2,3}(3n),\ldots,f_{2,3}(3^{m-1}n)\big)
```

occurs with natural density $`2^{-m}`$.

For example, $`f_{2,3}(n)`$ and $`f_{2,3}(3n)`$ are both odd for a quarter of all positive integers $`n`$. The other three parity pairs occur just as often.

The question appears as Conjecture 2 in [Note on a theorem of Birch–Erdős and m-ary partitions](https://doi.org/10.1016/j.jnt.2025.07.009), *Journal of Number Theory* **279** (2026), 910–928.
