# Equidistribution of the ternary partition function modulo 2

[Back to the overview](README.md)

Let $`f_{2,3}(n)`$ count the representations of $`n`$ as a sum of distinct elements of $`\{2^a3^b:a,b\geq 0\}`$. Expanding the multiplicity of each part $`3^b`$ in base two identifies $`f_{2,3}(n)`$ with the number of partitions of $`n`$ into powers of three.

We will show that for every fixed integer $`m\ge1`$ and every $`(e_0,\ldots,e_{m-1})\in\{0,1\}^m`$,

```math
\#\{1\le n\le x:f_{2,3}(3^j n)\equiv e_j\pmod{2}
      \text{ for }0\le j<m\}
=\frac{x}{2^m}+o(x).
```

The case $`m=1`$ gives [Conjecture 2](https://arxiv.org/pdf/2503.11676#page=3) of Ding, Liu and Wang.

The proof has two parts. First we [bound the frequency of long runs of zeros](#long-runs-of-zeros) in a process that reads the ternary digits of an integer. We then [use entropy](#entropy-inequalities) to show that any failure of uniformity would force such runs to occur too often.

## Two recurrences

Put $`a(n)=f_{2,3}(n)\bmod 2`$, with $`a(0)=1`$ and $`a(n)=0`$ for $`n<0`$. In $`\mathbb{F}_2`$ we have

```math
a(3n)=a(3n+1)=a(3n+2)=g(n),\qquad
 g(n)=\sum_{i=0}^n a(i).
\tag{1}
```

Indeed, removing all the ones and dividing the remaining parts by three gives the sum on the right. In particular, with $`g(-1)=0`$,

```math
a(n)+a(n-1)=\mathbf{1}_{3\mid n}\,a(n/3),\qquad
 g(n)+g(n-1)=a(n),
\tag{2}
```

where the first right-hand side is zero if $`3\nmid n`$.

Write $`z=1+t`$ and work in $`\mathbb{F}_2[[t]]`$. For a series $`X(z)`$ expanded at $`z=1`$, write $`X_i=[t^i]X`$, $`X(1)=X_0`$ and $`v(X)=\operatorname{ord}_t X`$, with $`v(0)=\infty`$. Define

```math
F_n(z)=z^{-n-1}\sum_{i=0}^n a(i)z^i,\qquad F_{-1}=0.
```

Thus $`F_n(1)=g(n)`$ and $`v(F_n)\le n`$ for $`n\ge0`$. We use both

```math
F_{n-1}=zF_n+a(n),
\tag{3}
```

```math
F_{3n+2-s}=S_sF_n,\qquad
(S_s X)(z)=\frac{z^s X(z^3)+X(1)}{1+z}
\quad(s=0,1,2).
\tag{4}
```

For $`s=0`$, multiply the sum defining $`F_{3n+2}`$ by $`1+z`$ and use (2). The other cases follow from (3) and (1). If $`0<v(X)<\infty`$, then $`v(S_sX)=v(X)-1`$ for all $`s`$.

The last observation explains the role of $`v(F_n)`$. If it equals $`R>0`$, the constant term will stay zero for exactly $`R`$ steps, counting the current one, whatever digits come next.

For $`u\in\mathbb{Z}[1/3]`$ we define $`z^u`$ by taking successive cube roots with constant term one. These roots exist uniquely by comparison of coefficients. Substitution of $`z^3`$ or $`z^{1/3}`$ for $`z`$ preserves order, since $`(1+t)^3+1`$ has order one. For a power of two $`P`$,

```math
\mathbb{F}_2[[t]]/(t^P)\simeq\mathbb{F}_2[z,z^{-1}]/(z^P-1).
```

In this ring $`z^u`$ is the monomial with exponent $`u\bmod P`$, using the inverse of $`3`$ modulo $`P`$.

## Long runs of zeros

Our first goal is to show that for all positive integers $`K`$ and $`N`$,

```math
\frac1N\#\{0\le n<N:v(F_n)\ge K\}\ll K^{-1/40}.
```

Let $`n_0=0`$ and $`n_{j+1}=3n_j+2-s_{j+1}`$, where the $`s_i`$ are independent and uniform on $`\{0,1,2\}`$. Then $`n_j`$ is uniform on $`[0,3^j)\cap\mathbb{Z}`$. Call time $`j`$ active if $`g(n_j)=1`$. Time zero is active. If $`j-1`$ is active and $`v(F_{n_j})=R>0`$, then exactly $`R`$ consecutive inactive times start at $`j`$, by (4). Since $`a(n_j)=g(n_{j-1})`$, the starting times of strings of at least $`P`$ inactive times are characterized by

```math
n_j\in E_P,\qquad E_P=\{n\ge0:a(n)=1,\ v(F_n)\ge P\}.
```

Throughout this section $`P`$ is a sufficiently large power of two and $`L=\log_3 P`$. Put $`b=\lceil L/20\rceil`$. We use the bounds $`3^b\ll P^{1/20}`$ and $`6^b\ll P^{1/10}`$. All implied constants in this section are absolute.

### What comes before a long run

**First spacing bound.** Distinct elements of $`E_P`$ are more than $`P`$ apart. If $`N\ge P^{21/20}`$, then all but $`O(NP^{-41/40})`$ members $`n`$ of $`E_P\cap[0,N)`$ satisfy

```math
g(\lfloor n/3^i\rfloor)=0\qquad
 (b+1\le i\le \lfloor L\rfloor).
\tag{5}
```

For $`n,n+d\in E_P`$, $`d>0`$, we have

```math
W(z)=\sum_{i=1}^{d}a(n+i)z^{i-1}=F_n+z^d F_{n+d}
 \equiv0\pmod{z^P-1}.
\tag{6}
```

Since $`a(n+d)=1`$, the polynomial has degree $`d-1`$, proving the separation.

Set $`B=3^b`$, $`D=(B-1)/2`$ and $`\Delta_b(z)=\prod_{i=0}^{b-1}(1+z^{3^i})`$ (of degree $`D`$). Suppose $`d<BP`$. The coefficient of $`z^k`$ in $`\Delta_b W`$ before reduction, for $`D\le k\le d-1`$, is

```math
\mathbf{1}_{B\mid n+1+k}\,a\big((n+1+k)/B\big).
```

Indeed, in $`\mathbb{F}_2[[z]]`$ put $`A(z)=\sum_{n\ge0}a(n)z^n`$. Then (2) gives $`(1+z)A(z)=A(z^3)`$ and hence $`\Delta_b(z)A(z)=A(z^B)`$. On this range the coefficients of $`\Delta_b W`$ agree with those of $`z^{-n-1}\Delta_b A`$.

The indices of the possible nonzero coefficients lie in a single class modulo $`B`$. They remain distinct modulo $`P`$ since $`(B,P)=1`$ and $`d<BP`$. As the whole product vanishes modulo $`z^P-1`$, each nonzero coefficient in this range must have its index in one of the two intervals

```math
[0,D-1],\qquad [d,d+D-1]\pmod{P}
```

coming from the ends of the product. Each interval contains at most one of $`k,k+B,k+2B`$ modulo $`P`$, since $`D<B`$ and $`3B<P`$. Hence three successive samples of $`a`$ in the interior cannot all equal one. By (1) each one belongs to a triple of ones. Consequently

```math
a(m)=0\quad\text{if}\quad n+5B\le Bm\le n+d-5B .
\tag{7}
```

Partition $`[0,N)\cap\mathbb{Z}`$ into intervals of length $`\lfloor P^{21/20}\rfloor`$, allowing a shorter last interval. There are $`O(NP^{-21/20})`$ intervals, including the last one. In each interval meeting $`E_P`$ take its first and last members of $`E_P`$. Discard the members within $`P^{41/40}`$ of either extreme. By separation there are $`O(P^{1/40})`$ discarded members per interval, in total $`O(NP^{-41/40})`$. The distance between the extremes is less than $`BP`$.

For any remaining member $`n'`$ between them, (7) gives $`a(m)=0`$ throughout an interval about $`\lfloor n'/B\rfloor`$ of radius at least $`P^{41/40}/(2B)`$. A zero interval for $`a`$ about $`w`$ of radius $`D'`$ gives a zero interval for $`g`$ about $`\lfloor w/3\rfloor`$ of radius at least $`D'/3-2`$. A zero interval for $`g`$ gives the same conclusion for $`g`$ one level higher, with radius at least $`D'/3-3`$, by (2) and (1). After $`i-b`$ divisions the radius is at least $`P^{41/40}/(2\cdot3^i)-5`$, and the centre is $`\lfloor n'/3^i\rfloor`$. For $`i\le\lfloor L\rfloor`$ the radius is at least $`P^{1/40}/2-5>0`$, proving (5).

Suppose $`3^j\ge P^{21/20}`$ and $`n_j\in E_P`$ satisfies (5). Since $`j-1`$ is active, we may take the largest $`h\in[1,b]`$ such that $`j-h`$ is active. All times from $`j-\lfloor L\rfloor`$ through $`j-h-1`$ are inactive. Let $`i`$ be the start of the entire string ending at $`j-h-1`$. Since $`\lfloor L\rfloor-b\ge(9/10)L`$ for large $`P`$, we have

```math
i\ge1,\quad R=v(F_{n_i})=j-h-i\ge(9/10)L,\qquad
 1\le h\le b.
\tag{8}
```

In particular $`a(n_i)=1`$.

### Reading the recurrence backwards

Write

```math
A_R(z)=\prod_{k=1}^R(1+z^{3^{-k}}),\qquad v(A_R)=R.
```

Fix a starting time $`i`$ with $`v(F_{n_i})=R>0`$, and condition on the digits through time $`i`$. The next $`R`$ digits give

```math
U(z)=F_{n_{i+R}}(z)
 = z^\ell\frac{F_{n_i}(z^{3^R})}{\Delta_R(z)},
 \qquad 0\le \ell<3^R .
\tag{9}
```

Here $`\ell`$ is uniform on this range, since the constant term vanishes at each of the $`R`$ steps and the exponent changes by $`\ell\mapsto 3\ell+s`$. As above, $`\Delta_R(z)=\prod_{k=0}^{R-1}(1+z^{3^k})`$.

For $`1\le h\le b`$, prescribe the next $`h`$ digits and the constant terms before these steps, starting with $`U(1)=1`$. If $`v(F_{n_{i+R+h}})\ge P`$, then for a Laurent polynomial $`C`$ determined by these data we have

```math
U(z)\equiv C(z^{3^{-h}})\pmod{t^{P}},\qquad
 C(1)=1,\qquad \operatorname{supp}C\subseteq[-3^h,3^h].
\tag{10}
```

Indeed, a step with digit $`s`$ and $`X(1)=c`$ is inverted by

```math
X(z)=z^{-s/3}\big(c+(1+z^{1/3})(S_sX)(z^{1/3})\big).
```

Iterate backwards from zero modulo $`t^P`$. In the variable $`z^{3^{-h}}`$ every exponent lies between $`-2\sum_{k=0}^{h-1}3^k`$ and $`\sum_{k=0}^{h-1}3^k`$, giving (10). There are at most $`6^h`$ choices of the data.

For each choice, multiply (9) by $`\Delta_R`$, use (10) and substitute $`z^{3^{-R}}`$ for $`z`$. Since $`v(\Delta_R)=R`$, we obtain

```math
F_{n_i}(z)\equiv z^u A_R(z) C(z^\beta)\pmod{t^{P+R}},
 \qquad u=-\ell/3^R,\qquad \beta=3^{-R-h}.
\tag{11}
```

For fixed $`n_i`$ and data, cancelling the factor of order $`R`$ in (11) determines $`z^u`$ modulo $`t^P`$, since $`C(1)=1`$. Thus the possible $`\ell`$ lie in one class modulo $`P`$, and their conditional probability is at most

```math
\frac{1}{P}+\frac{1}{3^R}.
\tag{12}
```

### A second spacing bound

Let $`R,h`$ be integers with $`(9/10)L\le R\le P^{1/4}`$ and $`1\le h\le b`$, and put $`\beta=3^{-R-h}`$. Let $`C`$ be as in (10). The integers $`n\ge0`$ such that $`a(n)=1`$ and

```math
F_n(z)\equiv z^u A_R(z) C(z^\beta)\pmod{t^{P}}
 \quad\text{for some }u\in\mathbb{Z}[1/3]
\tag{13}
```

are pairwise more than $`P^{1/2}`$ apart.

Suppose that $`n,n+d`$ both satisfy these conditions and $`0<d\le P^{1/2}`$. As in (6) put $`W=F_n+z^dF_{n+d}`$. This is a polynomial of degree $`d-1`$ since $`a(n+d)=1`$. From (13) we obtain

```math
W(z)\equiv z^v A_R(z) C(z^\beta)(1+z^w)\pmod{z^P-1}
```

for some $`v,w\in\mathbb{Z}[1/3]`$. Put $`Q=3^h`$. Since

```math
(1+z^{Q\beta})A_R(z^3)=(1+z)A_R(z),
```

we have the following identity modulo $`z^P-1`$,

```math
\begin{aligned}
 W(z^3)(1+z^{Q\beta}) C(z^\beta)
 &\equiv W(z)(1+z)z^{2v} C(z^{3\beta})\\
 &\quad\cdot(1+z^w+z^{2w}).
 \end{aligned}
\tag{14}
```

This uses $`(1+z^w)(1+z^w+z^{2w})=1+z^{3w}`$ and involves no cancellation in the quotient ring.

We lift (14) to an equality of Laurent polynomials. Take $`M=\lfloor P^{1/8}\rfloor`$ and divide $`[0,P)^3`$ into $`M^3`$ equal boxes. Two of the $`M^3+1`$ points

```math
k(\beta,2v,w)\bmod P,\qquad 0\le k\le M^3,
```

lie in the same box. Taking their difference gives an integer $`1\le m\le P^{3/8}`$ and signed representatives

```math
q\equiv m\beta,\quad e\equiv 2mv,\quad p\equiv mw\pmod{P},\qquad
|q|,|e|,|p|\le 2P^{7/8}.
```

Here $`q\ne0`$, since $`\beta`$ is invertible modulo $`P`$. Substitute $`z^m`$ for $`z`$ in (14). This is an endomorphism of the quotient ring even if $`m`$ is even. It gives

```math
\begin{aligned}
 W(z^{3m})(1+z^{Qq}) C(z^q)
 &=W(z^m)(1+z^m)z^e C(z^{3q})\\
 &\quad\cdot(1+z^p+z^{2p})
 \end{aligned}
\tag{15}
```

as an *exact* identity. Indeed, all exponents on the two sides are $`O(P^{7/8}+P^{37/40})=o(P)`$ in absolute value, since $`md\le P^{7/8}`$ and $`Q\ll P^{1/20}`$. Reduction modulo $`z^P-1`$ is injective on Laurent polynomials supported in $`(-P/2,P/2)`$. Both sides are nonzero.

At $`z=1`$ the two $`W`$ factors have equal orders of vanishing, $`C(1)=1`$, and the trinomial does not vanish. Since $`Q`$ is odd, we obtain $`v_2(|q|)=v_2(m)`$.

For a prime $`\ell\ge5`$ and $`k\ge1`$, sum the orders of vanishing in (15) over all primitive $`\ell^k`$-th roots of unity in an algebraic closure of $`\mathbb{F}_2`$. Cubing permutes these roots and has nonzero derivative there. Thus the sums from $`W(z^{3m})`$ and $`W(z^m)`$ cancel, as do the sums from $`C(z^q)`$ and $`C(z^{3q})`$. The trinomial does not vanish there, since the $`p`$-th power of such a root cannot have order three. For every nonzero integer $`a`$, the multiplicity of $`1+z^a`$ at such a root is $`2^{v_2(|a|)}`$ if $`\ell^k\mid a`$, and zero otherwise. It follows that $`\ell^k\mid Qq`$ if and only if $`\ell^k\mid m`$. Hence

```math
q/m=\pm3^r,\qquad r\in\mathbb{Z},\quad |r|=O(\log P).
```

Since $`3^{R+h}q\equiv m\pmod{P}`$, this yields

```math
3^{R+h+r}\equiv\pm1\pmod{P/\gcd(P,m)} .
```

The exponent is positive, for if $`r<0`$ then $`3^{-r}\le m\le P^{3/8}<3^{R+h}`$. The modulus is a power of two of size at least $`P^{5/8}`$. The minus sign is impossible modulo eight. The plus sign requires $`R+h+r\ge P^{5/8}/4`$, since $`v_2(3^{2u}-1)=3+v_2(u)`$ for positive integers $`u`$ (by successive squaring starting from $`9`$). This contradicts $`R\le P^{1/4}`$.

### Counting the starting times

We claim that for every interval $`I`$ of at most $`2P`$ positive integer times,

```math
\sum_{j\in I}\mathbb{P}(n_j\in E_P)\ll P^{-1/40},
\tag{16}
```

uniformly in its position. By the [first spacing bound](#what-comes-before-a-long-run) and $`v(F_n)\le n`$, the probability at any one time is $`O(P^{-1})`$. Thus the terms with $`j\le 2P^{1/4}`$ contribute $`O(P^{-3/4})`$. At the other times $`3^j\ge P^{21/20}`$, so the exceptions in the [first spacing bound](#what-comes-before-a-long-run) contribute $`O(P^{-1/40})`$ in total. For the remaining events use $`i,R,h`$ from (8).

First let $`R\le P^{1/4}`$. For a fixed $`j,R,h`$ the index $`i=j-R-h`$ exceeds $`L`$ for sufficiently large $`P`$. For each choice of the $`h`$ digits and bits in (10), the [second spacing bound](#a-second-spacing-bound) shows that the probability of the necessary condition (13) at $`n_i`$ is $`O(P^{-1/2}+3^{-i})=O(P^{-1/2})`$. Given the digits through time $`i`$, the bound in (12) is $`O(P^{-9/10})`$. These bounds multiply by conditioning, since the first condition involves only $`n_i`$ for the prescribed data. As $`\sum_{h=1}^b6^h\ll P^{1/10}`$, the total contribution is

```math
\ll P\cdot P^{1/4}\cdot P^{1/10}\cdot P^{-1/2}P^{-9/10}
=P^{-1/20}.
```

Now suppose $`R>P^{1/4}`$. Write $`R_i=v(F_{n_i})`$ and let $`B_i`$ be the event that a string starts at $`i`$, with $`R_i>P^{1/4}`$ and $`i+R_i\in[\min I-b,\max I]`$. The event $`B_i`$ is determined by the digits through $`i`$. On each path $`\sum_i\mathbf{1}_{B_i}\ll 1+P^{3/4}`$, since these strings are disjoint and the corresponding times $`i+R_i`$ are separated by more than $`P^{1/4}`$. On $`B_i`$, by (12),

```math
\mathbb{E}\left[\sum_{h=1}^b\mathbf{1}_{\{n_{i+R_i+h}\in E_P\}}
         \,\middle|\,s_1,\ldots,s_i\right]
\le\sum_{h=1}^b6^h(P^{-1}+3^{-R_i})\ll P^{-9/10}.
```

Multiplying by $`\mathbf{1}_{B_i}`$, taking expectations and summing over $`i`$ bounds the remaining contribution by $`O(P^{-3/20})`$. This proves (16).

Fix a time $`k`$ and a sufficiently large power of two $`K`$. If $`v(F_{n_k})\ge K`$, there is a start $`j\le k`$ with $`v(F_{n_j})\ge K+k-j`$. For $`0\le k-j<K`$ use (16) with $`P=K`$. For $`P\le k-j<2P`$, $`P=K,2K,4K,\ldots`$, use (16) at the indicated $`P`$. Consequently

```math
\sup_{k\ge0}\mathbb{P}(v(F_{n_k})\ge K)\ll K^{-1/40}.
```

For general $`K`$ use the largest power of two not exceeding $`K`$. The implied constant covers bounded $`K`$. For general $`N`$ enlarge $`[0,N)`$ to the next interval $`[0,3^k)`$, losing a factor at most three. This proves the claimed bound for all $`K`$ and $`N`$.

## Entropy inequalities

We use base-two entropy $`\mathrm{H}(U)=-\sum_u p_u\log_2p_u`$, conditional entropy $`\mathrm{H}(U\mid V)`$, and mutual information $`\mathrm{I}(U;V)=\mathrm{H}(U)-\mathrm{H}(U\mid V)`$. We use the chain rule $`\mathrm{H}(U,V)=\mathrm{H}(V)+\mathrm{H}(U\mid V)`$ and the fact that conditioning reduces entropy. Write $`d_{\mathrm{TV}}(P,Q)=\frac12\sum_x|P(x)-Q(x)|`$.

If the laws of $`(U,V)`$ differ by $`\epsilon`$ in total variation and $`U`$ is binary, their conditional entropies differ by at most $`H_2(\epsilon)+\epsilon`$, where $`H_2`$ is binary entropy. This follows by writing both laws as mixtures of their common part and a remainder.

If $`s`$ is uniform on three values and $`\mathrm{I}(s;Y)=o(1)`$, the three conditional laws of $`Y`$ differ by $`o(1)`$ in total variation. Indeed, the uniform law uniquely maximizes entropy on three points. Hence the conditional law of $`s`$ given $`Y`$ tends in mean to the uniform law. The joint law is then $`o(1)`$ from the product of the marginals. These two estimates hold even when the ranges of $`V`$ and $`Y`$ grow.

### Limiting laws

Put $`\mathcal{R}_m=\mathbb{F}_2[[t]]/(t^m)`$. Starting with any sequence $`N\to\infty`$, write $`N_m=\lfloor N/3^{m-1}\rfloor`$ and pass to a subsequence along which the law of $`F_n\bmod t^m`$, for $`n`$ uniform on $`[0,N_m)\cap\mathbb{Z}`$, converges to a measure $`\mu_m`$ for every fixed $`m`$. The [bound on long runs](#long-runs-of-zeros) gives

```math
\mu_m\{X:X\equiv0\pmod{t^{K}}\}\ll K^{-1/40}
 \qquad(1\le K\le m).
\tag{17}
```

All limits defining these measures are taken with $`m`$ fixed.

For $`m\ge2`$ and $`X`$ with law $`\mu_m`$, put $`c=X_0`$, $`Y_s=S_sX`$, and let $`s`$ be independent and uniform on $`\{0,1,2\}`$. Then

```math
\mathcal{L}(Y_s)=\mathcal{L}(zY_s+c)=\mu_{m-1},
 \qquad\text{for random }s.
\tag{18}
```

Indeed, $`3n+2-s`$ is uniform on $`[0,3N_m)`$, its $`a`$-value is $`g(n)`$, and $`0\le N_{m-1}-3N_m\le2`$, so (3) and (4) apply. Likewise, shifting $`n`$ to $`n-i`$ and discarding the negligible endpoints shows that for $`0\le i<m`$ there is a coupling of $`X`$ with another variable $`X'`$ of law $`\mu_m`$ such that

```math
X'=z^iX+P_i(z),\qquad \deg P_i<i.
\tag{19}
```

Here $`P_i`$ may be random, and $`P_0=0`$.

Write $`h_m=\mathrm{H}(\mu_m)/m`$ for $`m\ge1`$, and for $`m\ge2`$ put

```math
\alpha_{m,s}=\mathrm{H}(c\mid Y_s),\qquad
\alpha_m=\frac13\sum_{s=0}^2\alpha_{m,s},\qquad
I_m=\mathrm{I}(s;Y_s).
```

The digit is fixed in $`\alpha_{m,s}`$ and random in $`I_m`$. The kernel of $`S_s:\mathcal{R}_m\to\mathcal{R}_{m-1}`$ is $`\langle z^{-s/3}\rangle`$, so $`X\mapsto(c,Y_s)`$ is a bijection for each fixed $`s`$. Thus $`\mathrm{H}(X)=\mathrm{H}(Y_s\mid s)+\alpha_m`$ and $`\mathrm{H}(Y_s)=(m-1)h_{m-1}`$ for a random digit. The chain rule gives

```math
(m-1)(h_{m-1}-h_m)=h_m-\alpha_m+I_m.
\tag{20}
```

### Three bounds for conditional entropy

For $`m\ge2`$, with $`X_{\ge j}=(X_j,\ldots,X_{m-1})`$, we have

```math
\alpha_m\le h_m,\qquad \alpha_{m,0}\le h_m,\qquad
\mathrm{H}(X_0,X_1\mid X_{\ge2})
\le\frac{m h_m}{\lfloor m/2\rfloor}.
```

Given $`X_{\ge1}`$, relation (19) fixes $`X'_{\ge i+1}`$ and makes $`X'_i`$ equal to $`X_0`$ plus a known bit. Since $`S_0X`$ is equivalent to $`X_{\ge1}`$,

```math
\mathrm{H}(X_i\mid X_{\ge i+1})\ge\alpha_{m,0}.
\tag{21}
```

Summing proves the second bound. The same argument for pairs $`(X'_i,X'_{i+1})`$, which are invertible affine functions of $`(X_0,X_1)`$ given $`X_{\ge2}`$, proves the third bound by summing over even $`i`$ with $`i+1<m`$.

For the first bound put $`B=z^{1/3}`$. Each list $`B^r,\ldots,B^{r+m-1}`$, with $`r=-2,-1,0`$, is a basis of $`\mathcal{R}_m`$, since $`B+1`$ has order one. The integral powers of $`z`$ in this list are $`1,z,\ldots,z^{d-1}`$ for some $`d\ge0`$, with the list empty if $`d=0`$. The remaining powers are $`z^{i-s/3}`$ with $`s=1,2`$ and $`0\le i\le d`$. Their images $`w`$ under $`\pi X=X_{\ge d}`$ form a basis of the quotient. By (19), $`\pi X'=\pi(z^iX)`$. Given $`S_sX`$, the two possible inputs differ by $`z^{-s/3}`$, so the corresponding values of $`\pi X'`$ differ by $`w`$. Hence

```math
\mathrm{H}(\pi X\mid\pi X\bmod\langle w\rangle)
\ge\mathrm{H}(\pi X'\mid S_sX)=\alpha_{m,s}.
```

The sum of the coordinate entropies conditional on all other coordinates is at most the joint entropy. Applying this to the quotient basis and adding (21) for $`i<d`$ bounds the sum of the corresponding $`m`$ values of $`\alpha_{m,s}`$ by $`mh_m`$. Across the three lists each residue class of the exponent of $`B`$ occurs $`m`$ times. Thus $`3mh_m\ge3m\alpha_m`$.

## Why the limiting laws are uniform

By (20) and the [entropy bounds](#three-bounds-for-conditional-entropy), $`h_m`$ decreases to some $`h\ge0`$ and

```math
\sum_{m\ge2}\frac{h_m-\alpha_m+I_m}{m-1}<\infty.
```

Both terms in the numerator are nonnegative. We can therefore choose $`m\to\infty`$ so that, for every fixed integer $`j`$,

```math
\alpha_{m+j}\to h,\qquad I_{m+j}\to0.
\tag{22}
```

Indeed, for each $`k`$, the indices where the numerator exceeds $`1/k`$, together with their translates by $`-k,\ldots,k`$, have finite harmonic sum. Choose successively larger indices outside these sets. All limits below use this sequence and its fixed translates.

By (18) and (22), for every fixed digit $`s`$, the law of $`Y_s`$ is now $`o(1)`$ in total variation from $`\mu_{m-1}`$. For a random digit we also have

```math
\alpha_m=\mathrm{H}(c\mid Y_s,s)\le\mathrm{H}(c\mid Y_s)
 \le\alpha_{m-1,0}\le h_{m-1}.
\tag{23}
```

For the middle inequality in (23), $`zY_s+c`$ has law $`\mu_{m-1}`$ and its positive-degree coefficients are determined by $`Y_s`$. Its constant term is $`(Y_s)_0+c`$. Thus $`\alpha_{m-1,0}\to h`$, and shifting the index by one gives $`\alpha_{m,0}\to h`$. The chain rule now gives $`\mathrm{I}(s;c,Y_s)=I_m+\mathrm{H}(c\mid Y_s)-\alpha_m\to0`$. In particular, the laws of $`(c,Y_0)`$ and $`(c,Y_1)`$ differ by $`o(1)`$ in total variation.

Put $`B=z^{1/3}`$. Since $`S_0(BX)=S_1X`$ and $`(BX)_0=c`$, the bijection $`X\mapsto(c,S_0X)`$ gives

```math
d_{\mathrm{TV}}(\mu_m,\mathcal{L}(BX))=o(1),\qquad
 d_{\mathrm{TV}}(\mu_m,\mathcal{L}(zX))=o(1),
\tag{24}
```

the second assertion following from $`B^3=z`$.

### Three directions in the first two coordinates

For a nonzero vector $`w\in\mathcal{R}_m`$, write $`D_w=\mathrm{H}(X\mid X\bmod\langle w\rangle)`$. This is the entropy of one bit given the coset. We have $`D_1=\alpha_{m,0}\to h`$, and (24) gives $`D_z\to h`$. To see that $`D_t\ge h-o(1)`$, apply $`S_2`$ to a variable with law $`\mu_{m+1}`$ and condition on all but its constant term. The output changes by $`S_2(1)=t`$ when that term changes, so its entropy along $`t`$ is at least $`\alpha_{m+1,0}`$, and its law is $`o(1)`$ from $`\mu_m`$.

Put $`Z=X_{\ge2}`$. Any two distinct vectors $`v,w`$ in $`\{1,t,z\}`$ are a basis of the first two coordinates, whence

```math
D_v+D_w\le\mathrm{H}(X_0,X_1\mid Z)\le2h+o(1).
\tag{25}
```

The gap on the left is the conditional mutual information of the two coordinates in that basis given $`Z`$. The upper bound follows from the [third entropy bound](#three-bounds-for-conditional-entropy). Thus $`D_t\to h`$, the middle entropy tends to $`2h`$, and all three gaps tend to zero.

### The conditional law of the first two bits

The conditional law of $`(X_0,X_1)`$ given $`Z`$ has mean total variation distance $`o(1)`$ from the set of four point masses and the uniform law on $`\mathbb{F}_2^2`$. Indeed, the three gaps in (25) are the averages of the mutual information for each of the three pairs among $`X_0,X_1,X_0+X_1`$ under the conditional laws.

Consider a law for which all three vanish. Write $`u,v,w`$ for the expectations of $`(-1)^{X_0},(-1)^{X_1},(-1)^{X_0+X_1}`$ under that law. Pairwise independence gives $`u=vw`$, $`v=uw`$, and $`w=uv`$. Either all three are zero, giving the uniform law, or all have absolute value one, giving a point mass. The sum of the three mutual informations is continuous on the compact simplex of laws on $`\mathbb{F}_2^2`$. It is therefore bounded away from zero outside any fixed neighborhood of these five laws. The claim follows from (25).

Assign each conditional law to its nearest one of these five laws, with arbitrary fixed choices for ties and for values of $`Z`$ of probability zero. Let $`\mathcal{D}_m\subseteq\mathcal{R}_m`$ be the set assigned to a point mass. Membership in $`\mathcal{D}_m`$ depends only on $`Z`$. Since the conditional entropy tends to $`2h`$ and the five laws have entropies zero or two, we get

```math
\mu_m(\mathcal{D}_m)=1-h+o(1).
```

Replacing each conditional law by its assigned law changes the full law by $`o(1)`$ in total variation. In the replaced law, the first two coefficients are functions of $`Z`$ on $`\mathcal{D}_m`$ and are uniform given $`Z`$ on its complement.

### Ruling out the point masses

Now $`S_1X=zS_0X+c`$. Both $`S_1X`$ and $`zS_0X`$ have laws $`o(1)`$ from $`\mu_{m-1}`$, and their positive-degree coefficients agree. On the event $`E=\{S_1X\in\mathcal{D}_{m-1}\}`$ their constant terms must therefore agree, apart from an event of probability $`o(1)`$. Thus $`\mathbb{P}(E,c=1)=o(1)`$.

The event $`E`$ depends only on $`X_{\ge1}`$, since $`S_0X`$ is independent of the choice of the constant term when the other coefficients are fixed. Thus

```math
\mathbb{P}(E,X\notin\mathcal{D}_m)
=2\mathbb{P}(E,X\notin\mathcal{D}_m,c=1)+o(1)=o(1).
```

Since $`\mathbb{P}(E)`$ and $`\mu_m(\mathcal{D}_m)`$ both tend to $`1-h`$, we obtain

```math
\mathbb{P}\big(E\mathbin{\triangle}\{X\in\mathcal{D}_m\}\big)=o(1),
 \qquad \mathbb{P}(X\in\mathcal{D}_m,\ c=1)=o(1).
\tag{26}
```

For each fixed $`K`$, the laws of $`S_1^iX`$ are $`o(1)`$ from $`\mu_{m-i}`$ for $`0\le i<K`$, by induction since a map cannot increase total variation distance. Iterating (26) shows that with probability at least $`1-h-o(1)`$ all constant terms of $`X,S_1X,\ldots,S_1^{K-1}X`$ vanish. By (4), this is equivalent to $`X\equiv0\pmod{t^{K}}`$. Letting $`m\to\infty`$ and using (17) gives $`1-h\ll K^{-1/40}`$. Since $`K`$ is arbitrary, we conclude that $`h=1`$.

## Returning to the parities

Therefore $`h_m=1`$ and $`\mu_m`$ is uniform for every fixed $`m`$. As the initial sequence was arbitrary, the law of $`F_n\bmod t^m`$ for $`0\le n<\lfloor N/3^{m-1}\rfloor`$ tends to the uniform law. Replacing $`N`$ by $`3^{m-1}N`$ proves the same assertion for $`0\le n<N`$.

Fix $`s\in\{0,1,2\}`$ and write $`n=3u+2-s`$. The entries of

```math
\big(a(n),a(3n),\ldots,a(3^{m-1}n)\big)
```

are the first $`m`$ constant terms obtained by starting with $`F_u`$, applying $`S_s`$ once and then applying $`S_2`$ repeatedly. This follows from (1) and (4), since $`S_2`$ corresponds to multiplication of the index by three. Each map $`X\mapsto(X_0,S_sX)`$ is a bijection from $`\mathcal{R}_k`$ to $`\mathbb{F}_2\times\mathcal{R}_{k-1}`$ for $`k\ge2`$, so the displayed vector is a bijective image of $`F_u\bmod t^m`$. For $`m=1`$ we simply take the constant term of $`F_u`$. Averaging over the three residue classes now gives frequency $`2^{-m}`$ for every parity pattern, as claimed.

**A further consequence.** Since

```math
[t^j]F_n=\sum_{i=0}^n\binom{n-i+j}{j}a(i)\quad\text{in }\mathbb{F}_2,
```

the proof also gives joint equidistribution of every fixed number of iterated partial sums of $`a(n)`$, each starting at index zero.

## Reference

Y. Ding, H. Liu and Z. Wang, [Note on a theorem of Birch–Erdős and m-ary partitions](https://doi.org/10.1016/j.jnt.2025.07.009), *Journal of Number Theory* **279** (2026), 910–928. [Preprint, Conjecture 2 on page 3](https://arxiv.org/pdf/2503.11676#page=3).
