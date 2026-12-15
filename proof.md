# Parity equidistribution for partitions into powers of an odd prime

## Overview

This note proves the joint parity equidistribution theorem for
partitions into powers of every fixed odd prime. The proof follows the
two-part architecture of the ternary argument: first establish a
quantitative bound for long zero strings in the digit process, and then
use entropy to show that every limiting law is uniform.

The main new algebraic input in the second spacing lemma is $$
G_p(X)=1+X+\cdots+X^{p-1},
$$ which replaces the ternary trinomial. Throughout, $p\geq3$ is a fixed
odd prime. Constants implied by $\ll_p$ may depend on $p$, but not on
$N,P,K$.

## 1. Main theorem

Let $b_p(n)$ denote the number of partitions of $n$ into powers of $p$,
with repetitions allowed. Equivalently, let $f_{2,p}(n)$ count
representations of $n$ as a sum of distinct elements of $$
\{2^a p^b:a,b\geq0\}.
$$ The binary expansion of the multiplicity of each part $p^b$ gives $$
f_{2,p}(n)=b_p(n).
$$

### Theorem (odd-prime-base joint parity equidistribution)

For every fixed odd prime $p$, every fixed integer $m\geq1$, and every
$$
(e_0,\ldots,e_{m-1})\in\{0,1\}^m,
$$ we have $$
\#\left\{1\leq n\leq x:
 b_p(p^j n)\equiv e_j\pmod2
 \text{ for }0\leq j<m\right\}
=\frac{x}{2^m}+o(x).
\tag{1.1}
$$

In particular, $$
\#\{1\leq n\leq x:b_p(n)\equiv e\pmod2\}
=\frac{x}{2}+o(x),
\qquad e\in\{0,1\}.
\tag{1.2}
$$

The case $p=3$ is the theorem in the ternary note. The proof below
establishes (1.1) for every fixed odd prime.

------------------------------------------------------------------------

## 2. Recurrences and the digit operators

Put $$
a(n)=b_p(n)\pmod2,\qquad a(0)=1,\qquad a(n)=0\quad(n<0),
$$ and $$
g(n)=\sum_{i=0}^n a(i)\quad\text{in }\mathbb F_2,
\qquad g(-1)=0.
$$

The generating function for $p$-ary partitions satisfies $$
B_p(z)=\frac{1}{1-z}B_p(z^p).
$$ Reducing modulo $2$, and writing $A(z)=\sum_{n\geq0}a(n)z^n$, gives
$$
(1+z)A(z)=A(z^p).
\tag{2.1}
$$ Consequently, $$
a(pn)=a(pn+1)=\cdots=a(pn+p-1)=g(n).
\tag{2.2}
$$ Equivalently, $$
a(n)+a(n-1)=\mathbf 1_{p\mid n}\,a(n/p),
\qquad
g(n)+g(n-1)=a(n).
\tag{2.3}
$$

Set $z=1+t$ and work in $\mathbb F_2[[t]]$. Define $$
F_n(z)=z^{-n-1}\sum_{i=0}^n a(i)z^i,
\qquad F_{-1}=0.
\tag{2.4}
$$ Then $$
F_n(1)=g(n),\qquad v(F_n):=\operatorname{ord}_{t}F_n,
$$ and $$
F_{n-1}=zF_n+a(n).
\tag{2.5}
$$

For $0\leq s<p$, define $$
(S_sX)(z)=\frac{z^sX(z^p)+X(1)}{1+z}.
\tag{2.6}
$$ The recurrences above imply $$
F_{pn+p-1-s}=S_sF_n.
\tag{2.7}
$$ For $s=0$, this follows by grouping the summands in $F_{pn+p-1}$ into
blocks of length $p$; the other cases follow successively from (2.5) and
(2.2).

Since $p$ is odd, $$
\operatorname{ord}_{t}(z^p-1)=1.
$$ Thus, whenever $0<v(X)<\infty$, $$
v(S_sX)=v(X)-1
\qquad(0\leq s<p).
\tag{2.8}
$$ This is the basic long-zero-run mechanism.

For $u\in\mathbb Z[1/p]$, define $z^u$ using the unique $p$-th roots
with constant term $1$. Such roots exist by Hensel lifting because $p$
is odd. For a power of two $P$, $$
\mathbb F_2[[t]]/(t^P)
\simeq
\mathbb F_2[z,z^{-1}]/(z^P-1),
\tag{2.9}
$$ and $z^u$ corresponds to the monomial whose exponent is $u\bmod P$;
this is meaningful because $p$ is invertible modulo $P$.

------------------------------------------------------------------------

## 3. The long-zero-run estimate

The analogue of the ternary tail proposition is $$
\boxed{
\frac1N\#\{0\leq n<N:v(F_n)\geq K\}
\ll_p K^{-1/40}.
}
\tag{3.1}
$$

The exponent $1/40$ can be retained. Only the implied constant depends
on $p$.

### 3.1. The random $p$-ary digit process

Let $$
n_0=0,\qquad n_{j+1}=pn_j+p-1-s_{j+1},
\tag{3.2}
$$ where the $s_j$ are independent and uniform on $\{0,\ldots,p-1\}$.
Then $n_j$ is uniform on $[0,p^j)\cap\mathbb Z$.

Call time $j$ active if $g(n_j)=1$. If $j-1$ is active, then $$
a(n_j)=g(n_{j-1})=1.
$$ If in addition $v(F_{n_j})=R>0$, then (2.7)--(2.8) show that exactly
$R$ consecutive inactive times start at $j$, regardless of the next $R$
digits.

For a power of two $P$, put $$
E_P=\{n\geq0:a(n)=1,\ v(F_n)\geq P\}.
\tag{3.3}
$$ The starting times of inactive strings of length at least $P$ are
precisely the times for which $n_j\in E_P$.

### 3.2. First spacing lemma

Let $$
L=\log_p P,\qquad b=\left\lceil\frac L{20}\right\rceil,
\qquad B=p^b,\qquad D=\frac{B-1}{p-1},
\tag{3.4}
$$ and $$
\Delta_b(z)=\prod_{r=0}^{b-1}(1+z^{p^r}).
\tag{3.5}
$$ Then $$
\deg\Delta_b=D,\qquad
\Delta_b(z)A(z)=A(z^B).
\tag{3.6}
$$ Moreover, $$
P^{1/20}\leq B\ll_p P^{1/20},
\qquad
(2p)^b\ll_p P^{1/10}.
\tag{3.7}
$$ The last estimate follows from $2p<p^2$ for $p\geq3$. For
sufficiently large $P$, we also have $2pB<P$.

**Lemma 3.1 (first spacing and preceding zeros).** Distinct elements of
$E_P$ are more than $P$ apart. If $N\geq P^{21/20}$, then all but $$
O_p(NP^{-41/40})
$$ elements $n\in E_P\cap[0,N)$ satisfy $$
g\!\left(\left\lfloor\frac n{p^i}\right\rfloor\right)=0
\qquad
(b+1\leq i\leq\lfloor L\rfloor).
\tag{3.8}
$$

**Proof.** If $n,n+d\in E_P$, $d>0$, then $$
W(z):=\sum_{r=1}^{d}a(n+r)z^{r-1}
=F_n(z)+z^dF_{n+d}(z)
\equiv0\pmod{z^P-1}.
\tag{3.9}
$$ Since $a(n+d)=1$, $W$ has degree $d-1$. If $d\leq P$, the congruence
forces $W=0$, a contradiction. Hence $d>P$.

Now suppose $d<BP$. By (3.6), for $D\leq k\leq d-1$, the coefficient of
$z^k$ in $\Delta_bW$, before reduction modulo $z^P-1$, is $$
\mathbf 1_{B\mid n+1+k}\,
a\!\left(\frac{n+1+k}{B}\right).
\tag{3.10}
$$ Indeed, in $\mathbb F_2[[z]]$, the identity $\Delta_b(z)A(z)=A(z^B)$
shows that on this range the coefficients of $\Delta_bW$ agree with
those of $z^{-n-1}A(z^B)$.

The possible nonzero interior coefficients occur at positions in one
residue class modulo $B$. Since $d<BP$ and $(B,P)=1$, no two such
interior positions are congruent modulo $P$. As
$\Delta_bW\equiv0\pmod{z^P-1}$, each nonzero interior coefficient must
therefore be cancelled by a coefficient from one of the two end
intervals $$
[0,D-1],\qquad [d,d+D-1]\pmod P.
\tag{3.11}
$$ On the circle $\mathbb Z/P\mathbb Z$, the candidate positions $$
k_0,\ k_0+B,\ \ldots,\ k_0+(p-1)B
$$ have pairwise circular separation at least $B$, because $2pB<P$. Each
end interval has length $D<B$, so it contains at most one candidate
position. Thus, among any $p$ consecutive values $$
a(r),a(r+1),\ldots,a(r+p-1)
$$ whose corresponding coefficient positions all lie in the interior
range, at most two can be nonzero.

If $a(m)=1$, (2.2) forces the entire aligned block $$
a(p\lfloor m/p\rfloor),\ldots,
a(p\lfloor m/p\rfloor+p-1)
$$ to consist of ones. If $Bm$ is at distance at least $C_pB$ from both
ends of the interior $k$-range, where $C_p$ is sufficiently large, the
coefficient positions corresponding to this aligned block all remain in
the interior range. This contradicts the preceding paragraph.
Consequently, $$
a(m)=0
\quad\text{whenever}\quad
n+C_pB\leq Bm\leq n+d-C_pB.
\tag{3.12}
$$

Partition $[0,N)$ into intervals of length $\lfloor P^{21/20}\rfloor$.
In each interval meeting $E_P$, discard the elements within $P^{41/40}$
of its first or last element of $E_P$. By the separation already proved,
there are $O(P^{1/40})$ discarded elements per interval. Since there are
$O(NP^{-21/20})$ intervals, the total number discarded is
$O_p(NP^{-41/40})$.

Let $n'$ be a remaining element in one of these intervals, and let
$n_0,n_1$ be the first and last elements of $E_P$ in that interval.
Their distance is less than $BP$, so (3.12) applies to the pair
$n_0,n_1$. Since $n'$ is at distance at least $P^{41/40}$ from both
endpoints, it follows that $a(m)=0$ on an interval of radius $$
\gg_p P^{41/40}/B
$$ about $n'/B$.

If $a$ vanishes on an interval of radius $R$ about an integer $w$, then
(2.2) shows that $g$ vanishes on an interval of radius $R/p-O_p(1)$
about $\lfloor w/p\rfloor$: every complete block $\{pk,\ldots,pk+p-1\}$
contained in the zero interval has common $a$-value $g(k)=0$.
Conversely, if $g$ vanishes on an interval about $w$, then (2.3) shows
that $a(n)=g(n)+g(n-1)=0$ on a slightly shorter interval about $w$.
Applying the preceding observation to this zero interval for $a$ gives a
zero interval for $g$ about $\lfloor w/p\rfloor$, again with radius
$R/p-O_p(1)$. Thus each passage to the next quotient by $p$ loses a
factor $p$ in the radius. After $i-b$ such passages the radius is $$
\gg_p \frac{P^{41/40}}{B p^{i-b}}-O_p(1)
=\gg_p P^{41/40}p^{-i}-O_p(1).
$$ For $i\leq\lfloor L\rfloor$, this is $\gg_p P^{1/40}$, and is
positive for sufficiently large $P$. The centre is
$\lfloor n'/p^i\rfloor$. This proves (3.8). $\square$

### 3.3. Locating the preceding long run

Suppose $p^j\geq P^{21/20}$, $n_j\in E_P$, and $n_j$ satisfies (3.8).
Since $$
\left\lfloor n_j/p^i\right\rfloor=n_{j-i},
$$ the times $j-i$, for $b+1\leq i\leq\lfloor L\rfloor$, are inactive.

Since $j-1$ is active, choose the largest $h\in[1,b]$ such that $j-h$ is
active. Let $i$ be the start of the inactive string ending at $j-h-1$.
Then $$
j=i+R+h,\qquad
R=v(F_{n_i})\geq \frac9{10}L,
\qquad 1\leq h\leq b,
\tag{3.13}
$$ for sufficiently large $P$, and $a(n_i)=1$.

### 3.4. Reversing the recurrence

Put $$
\Delta_R(z)=\prod_{r=0}^{R-1}(1+z^{p^r}),
\qquad
A_R(z)=\prod_{r=1}^{R}(1+z^{p^{-r}}).
\tag{3.14}
$$ Then $v(A_R)=R$.

Fix a starting time $i$ with $v(F_{n_i})=R>0$, and condition on the
digits through time $i$. The next $R$ digits give $$
U(z):=F_{n_{i+R}}(z)
=z^\ell\frac{F_{n_i}(z^{p^R})}{\Delta_R(z)},
\qquad 0\leq\ell<p^R,
\tag{3.15}
$$ where $\ell$ is uniform on this range. Indeed, $\ell$ is the base-$p$
integer formed by the next $R$ digits.

If $Y=S_sX$, the inverse of one digit step is $$
X(z)=z^{-s/p}
\left(c+(1+z^{1/p})Y(z^{1/p})\right),
\qquad c=X(1).
\tag{3.16}
$$ Prescribe the next $h$ digits and the intervening constant terms. If
the final valuation is at least $P$, repeated use of (3.16) gives a
Laurent polynomial $C$ such that $$
U(z)\equiv C(z^{p^{-h}})\pmod{t^P},
\qquad C(1)=1,
\qquad \operatorname{supp}C\subseteq[-p^h,p^h].
\tag{3.17}
$$ To see the support bound, put $y=z^{p^{-h}}$. The shifts introduced
by the $h$ inverse steps have total negative exponent at least $$
-(p-1)(1+p+\cdots+p^{h-1})=-(p^h-1),
$$ while the factors $1+z^{1/p^j}$ contribute total positive exponent at
most $$
1+p+\cdots+p^{h-1}=\frac{p^h-1}{p-1}.
$$ Both bounds lie in $[-p^h,p^h]$. There are at most $$
(2p)^h
\tag{3.18}
$$ choices of the data: $p$ digit choices and at most two choices for
each intervening constant term at every step. The initial value $U(1)=1$
is fixed.

Combining (3.15) and (3.17), multiplying by $\Delta_R$, and substituting
$z^{p^{-R}}$ for $z$, gives $$
F_{n_i}(z)\equiv
z^u A_R(z)C(z^\beta)
\pmod{t^{P+R}},
\tag{3.19}
$$ where $$
u=-\ell p^{-R},\qquad \beta=p^{-R-h}.
\tag{3.20}
$$ For fixed $n_i$ and fixed prescribed data, cancellation of the
order-$R$ factor $A_R$ determines $z^u\bmod t^P$. Hence the possible
$\ell$'s lie in one residue class modulo $P$, and $$
\mathbb P(\text{the prescribed endpoint condition}\mid
s_1,\ldots,s_i)
\leq \frac1P+\frac1{p^R}.
\tag{3.21}
$$

### 3.5. Second spacing lemma

The following argument is the main new algebraic step.

**Lemma 3.2 (second spacing).** Suppose $$
\frac9{10}\log_pP\leq R\leq P^{1/4},
\qquad 1\leq h\leq b,
\qquad \beta=p^{-R-h}.
$$ Fix a Laurent polynomial $C$ satisfying (3.17). Then the integers
$n\geq0$ for which $a(n)=1$ and $$
F_n(z)\equiv z^uA_R(z)C(z^\beta)\pmod{t^P}
\tag{3.22}
$$ for some $u\in\mathbb Z[1/p]$ are pairwise more than $P^{1/2}$ apart.

**Proof.** Suppose $n,n+d$ both satisfy (3.22), with $0<d\leq P^{1/2}$.
Put $$
W(z)=F_n(z)+z^dF_{n+d}(z).
$$ Since $a(n+d)=1$, $W$ is a nonzero polynomial of degree $d-1$. The
two congruences in (3.22) give $$
W(z)\equiv z^vA_R(z)C(z^\beta)(1+z^w)
\pmod{z^P-1}
\tag{3.23}
$$ for some $v,w\in\mathbb Z[1/p]$.

Let $Q=p^h$ and $$
G_p(X)=1+X+\cdots+X^{p-1}.
\tag{3.24}
$$ The identities $$
(1+z^{Q\beta})A_R(z^p)=(1+z)A_R(z)
\tag{3.25}
$$ and $$
(1+X)G_p(X)=1+X^p
\tag{3.26}
$$ give, without cancelling any factor in the quotient ring, $$
\begin{aligned}
W(z^p)(1+z^{Q\beta})C(z^\beta)
\equiv{}&
W(z)(1+z)z^{(p-1)v}\\
&\times C(z^{p\beta})G_p(z^w)
\pmod{z^P-1}.
\end{aligned}
\tag{3.27}
$$

We lift (3.27) to an exact Laurent-polynomial identity. Put $$
M=\lfloor P^{1/8}\rfloor.
$$ Apply the three-dimensional box principle to $$
k\big(\beta,(p-1)v,w\big)\pmod P,
\qquad 0\leq k\leq M^3.
$$ There exist an integer $1\leq m\leq P^{3/8}$ and signed
representatives $q,e,r$ such that $$
q\equiv m\beta,\qquad
e\equiv m(p-1)v,\qquad
r\equiv mw\pmod P,
\tag{3.28}
$$ with $$
|q|,|e|,|r|\ll P^{7/8}.
\tag{3.29}
$$ Also $q\neq0$, since $\beta$ is invertible modulo $P$ and $m<P$.

Substitute $z^m$ for $z$ in (3.27). This is an endomorphism of the
quotient ring even when $m$ is even. Using the representatives in
(3.28), we obtain $$
\begin{aligned}
W(z^{pm})(1+z^{Qq})C(z^q)
={}&W(z^m)(1+z^m)z^e\\
&\times C(z^{pq})G_p(z^r)
\end{aligned}
\tag{3.30}
$$ as an exact Laurent-polynomial identity. Indeed, $$
Q=p^h\ll_p P^{1/20},
$$ and $\operatorname{supp}C\subseteq[-p^h,p^h]$. Every exponent on
either side of (3.30) is therefore $$
O_p(P^{7/8}+P^{37/40})=o(P).
$$ For sufficiently large $P$, both sides are supported in $(-P/2,P/2)$,
where reduction modulo $z^P-1$ is injective.

We first take orders of vanishing at $z=1$. For every nonzero integer
$c$, $$
\operatorname{ord}_{z=1}(1+z^c)=2^{v_2(c)}.
\tag{3.31}
$$ Indeed, write $c=2^\nu c_0$ with $c_0$ odd and use
$1+z^c=(1+z^{c_0})^{2^\nu}$ in characteristic two. Since $p$ and $Q$ are
odd, substitution by $z^p$ preserves order at $1$, and $G_p(1)=1$ in
$\mathbb F_2$. Comparing the two sides of (3.30) therefore gives $$
v_2(q)=v_2(m).
\tag{3.32}
$$

Next let $\ell\neq p$ be an odd prime and $k\geq1$. Sum the orders of
vanishing of (3.30) over all primitive $\ell^k$-th roots of unity in an
algebraic closure of $\mathbb F_2$. For any Laurent polynomial \(H\), the sums contributed by
\(H(z^{pm})\) and \(H(z^m)\) are equal. Indeed, at a primitive
\(\ell^k\)-th root \(\zeta\), the local multiplicity of the substitution
\(z\mapsto z^m\) is \(2^{v_2(m)}\); the same is true for
\(z\mapsto z^{pm}\), since \(p\) is odd. Moreover,
\(\zeta\mapsto\zeta^p\) permutes the primitive \(\ell^k\)-th roots.
Consequently,
\[
\sum_{\zeta}\operatorname{ord}_{\zeta}H(z^{pm})
=2^{v_2(m)}\sum_{\zeta}\operatorname{ord}_{\zeta^{pm}}H
=2^{v_2(m)}\sum_{\eta}\operatorname{ord}_{\eta^m}H
=\sum_{\zeta}\operatorname{ord}_{\zeta}H(z^m).
\]
Thus the contributions of \(W(z^{pm})\) and \(W(z^m)\) cancel, as do
those of \(C(z^q)\) and \(C(z^{pq})\).

Moreover, $$
G_p(\zeta^r)\neq0
$$ for every primitive $\ell^k$-th root $\zeta$. A zero of $G_p$ is a
nontrivial $p$-th root of unity, whereas the order of $\zeta^r$ divides
$\ell^k$, and $\ell\neq p$. The monomial $z^e$ also has no zeros at
these roots.

For a nonzero integer $c$, the multiplicity of $1+z^c$ at a primitive
$\ell^k$-th root is $2^{v_2(c)}$ if $\ell^k\mid c$, and is zero
otherwise. Consequently, after the cancellations just described, (3.30)
gives $$
\ell^k\mid Qq
\quad\Longleftrightarrow\quad
\ell^k\mid m.
$$ Since $\ell\neq p$ and $Q=p^h$, this is equivalent to $$
\ell^k\mid q
\quad\Longleftrightarrow\quad
\ell^k\mid m.
\tag{3.33}
$$ Combining (3.32) and (3.33) over all primes $\ell\neq p$, we obtain
$$
\frac qm=\pm p^\nu
\qquad\text{for some }\nu\in\mathbb Z.
\tag{3.34}
$$ The bounds $|q|\ll P^{7/8}$ and $m\leq P^{3/8}$ imply
$\nu=O_p(\log P)$.

On the other hand, (3.28) and $\beta=p^{-R-h}$ imply $$
p^{R+h}q\equiv m\pmod P.
$$ Using (3.34), and reducing the modulus by $\gcd(P,m)$, gives $$
p^{R+h+\nu}\equiv\pm1
\pmod{P/\gcd(P,m)}.
\tag{3.35}
$$ The exponent $E=R+h+\nu$ is positive. Indeed, if $\nu<0$, then
$p^{-\nu}\leq m\leq P^{3/8}$, whereas $$
p^{R+h}\geq p^{(9/10)\log_pP}=P^{9/10}.
$$ Also $$
P/\gcd(P,m)\geq P^{5/8}.
\tag{3.36}
$$

The congruence (3.35) is impossible for large $P$. For the minus sign,
LTE gives $$
v_2(p^E+1)\leq\max\{1,v_2(p+1)\}.
$$ For the plus sign, $$
v_2(p^E-1)\leq v_2(p^2-1)+v_2(E).
$$ Since $R\leq P^{1/4}$, $h=O_p(\log P)$, and $\nu=O_p(\log P)$, we
have $$
v_2(E)\leq\frac14\log_2P+O_p(1).
$$ But (3.36) would require the relevant $2$-adic valuation to be at
least $\frac58\log_2P$. This contradiction proves the lemma. $\square$

### 3.6. Counting long-run starting times

The analogue of the ternary window estimate is $$
\boxed{
\sum_{j\in I}\mathbb P(n_j\in E_P)\ll_p P^{-1/40}
}
\tag{3.36}
$$ for every interval $I$ of at most $2P$ positive integer times,
uniformly in its position.

**Proof.** For $p^j<P$, the event $n_j\in E_P$ is impossible because
$n_j<p^j$ and $v(F_n)\leq n$. For $p^j\geq P$, the first spacing bound
gives $$
\#(E_P\cap[0,p^j))\leq1+\frac{p^j}{P},
$$ so $\mathbb P(n_j\in E_P)\ll P^{-1}$. Thus the times $j\leq2P^{1/4}$
contribute $O(P^{-3/4})$.

For the remaining times, $p^j\geq P^{21/20}$ for large $P$. The
exceptional elements in Lemma 3.1 contribute $O_p(P^{-41/40})$ at each
time, hence $O_p(P^{-1/40})$ in total over $I$. For the nonexceptional
events, use $i,R,h$ from (3.13).

First suppose $R\leq P^{1/4}$. Since $j>2P^{1/4}$ and $h=O_p(\log P)$,
the index $$
i=j-R-h>P^{1/4}-O_p(\log P)>L
$$ for sufficiently large $P$. Fix $j,R,h$ and one choice of the inverse
data in (3.17). Lemma 3.2 says that the possible values of $n_i$
satisfying the required condition are pairwise more than $P^{1/2}$
apart. Since $n_i$ is uniform on $[0,p^i)$, the probability of this
condition is $$
O(P^{-1/2}+p^{-i})=O(P^{-1/2}).
$$ Conditionally on the digits through time $i$, (3.21) gives the
additional probability bound $$
P^{-1}+p^{-R}\ll P^{-9/10}.
$$ These factors multiply: the spacing condition depends only on $n_i$
and the prescribed inverse data, while the next $R$ digits forming
$\ell$ are independent of the digits through time $i$. There are $O(P)$
choices of $j$, $O(P^{1/4})$ choices of $R$, and at most $$
\sum_{h=1}^{b}(2p)^h\ll_p P^{1/10}
$$ choices of inverse data. The total contribution is therefore $$
\ll_p
P\cdot P^{1/4}\cdot P^{1/10}
\cdot P^{-1/2}\cdot P^{-9/10}
=P^{-1/20}.
\tag{3.37}
$$

Now suppose $R>P^{1/4}$. Let $B_i$ be the event that an inactive string
starts at $i$, has length $R_i>P^{1/4}$, and ends at a time in
$[\min I-b,\max I]$. The event $B_i$ is determined by the digits through
time $i$. The corresponding strings are disjoint, and their endpoints
are separated by more than $P^{1/4}$. Hence, on every sample path, $$
\sum_i\mathbf1_{B_i}\ll 1+P^{3/4}.
$$ On $B_i$, condition on the digits through time $i$. Summing (3.21)
over all $h\leq b$ and all inverse data gives $$
\mathbb E\left[
\sum_{h=1}^b
\mathbf1_{\{n_{i+R_i+h}\in E_P\}}
\,\middle|\,s_1,\ldots,s_i
\right]
\leq
\sum_{h=1}^b(2p)^h(P^{-1}+p^{-R_i})
\ll_p P^{-9/10}.
$$ Multiplying by $\mathbf1_{B_i}$, taking expectations, and summing
over $i$, the large-$R$ contribution is $O_p(P^{-3/20})$. This proves
(3.36).

For a sufficiently large power of two $K$, if $v(F_{n_k})\geq K$, the
time $k$ lies in an inactive string starting at some $j\leq k$. Write
$d=k-j$. The length $R$ of that string satisfies $R\geq K+d$. Thus
$n_j\in E_K$ if $d<K$, and $n_j\in E_P$ if $P\leq d<2P$, where
$P=K,2K,4K,\ldots$ is dyadic. Use (3.36) on the corresponding interval
of possible starting times and sum the resulting geometric series to
obtain $$
\sup_{k\geq0}\mathbb P(v(F_{n_k})\geq K)
\ll_p K^{-1/40}
$$ when $K$ is a sufficiently large power of two. For general $K$, use
the largest power of two not exceeding $K$. Finally, passing from
intervals of length $p^j$ to arbitrary initial intervals loses at most a
factor $p$. This proves (3.1). $\square$

## 4. Entropy argument

Once (3.1) is established, the entropy proof is largely independent of
the base. The only change is that the random digit takes $p$ values
rather than three.

Let $$
\mathcal R_m=\mathbb F_2[[t]]/(t^m).
$$ Starting with an arbitrary sequence $N\to\infty$, put $$
N_m=\left\lfloor\frac{N}{p^{m-1}}\right\rfloor
$$ and pass to a diagonal subsequence along which the law of
$F_n\bmod t^m$, for $n$ uniform on $[0,N_m)$, converges to a probability
measure $\mu_m$ for every fixed $m$.

We use two elementary facts. If two joint laws of a pair $(U,V)$ are
within $\varepsilon$ in total variation and $U$ is binary, then their
conditional entropies differ by at most $H_2(\varepsilon)+\varepsilon$,
where $H_2$ is binary entropy. This bound is independent of the size of
the range of $V$. Also, if $s$ is uniform on a fixed finite set and
$I(s;Y)=o(1)$, then the conditional laws $\mathcal L(Y\mid s)$ are all
$o(1)$ in total variation from the marginal law of $Y$. The latter
follows because the uniform law is the unique entropy maximizer for $s$.

The tail estimate gives $$
\mu_m\{X:X\equiv0\pmod{t^K}\}
\ll_p K^{-1/40}
\qquad(1\leq K\leq m).
\tag{4.1}
$$

For $m\geq2$, let $X\sim\mu_m$, put $c=X_0$, and let $s$ be independent
and uniform on $\{0,\ldots,p-1\}$. Set $$
Y_s=S_sX.
$$ The empirical recurrences (2.5) and (2.7) imply $$
\mathcal L(Y_s)=\mathcal L(zY_s+c)=\mu_{m-1}
\tag{4.2}
$$ when $s$ is random. As in the ternary proof, shifting the index by
$i$ also gives a coupling of $X$ with $X'\sim\mu_m$ such that $$
X'=z^iX+P_i(z),\qquad \deg P_i<i,
\qquad 0\leq i<m.
\tag{4.3}
$$

Write $$
h_m=\frac{H(\mu_m)}m,
$$ and define $$
\alpha_{m,s}=H(c\mid Y_s),\qquad
\alpha_m=\frac1p\sum_{s=0}^{p-1}\alpha_{m,s},
\qquad
I_m=I(s;Y_s).
\tag{4.4}
$$ For fixed $s$, the map $$
X\longmapsto(c,S_sX)
$$ is a bijection from $\mathcal R_m$ to
$\mathbb F_2\times\mathcal R_{m-1}$: the kernel of $S_s$ is the
one-dimensional space generated by $z^{-s/p}$. The chain rule therefore
gives $$
(m-1)(h_{m-1}-h_m)=h_m-\alpha_m+I_m.
\tag{4.5}
$$

### 4.1. The three entropy bounds

For $m\geq2$, write $X_{\geq j}=(X_j,\ldots,X_{m-1})$. We claim $$
\alpha_m\leq h_m,\qquad
\alpha_{m,0}\leq h_m,\qquad
H(X_0,X_1\mid X_{\geq2})
\leq\frac{m h_m}{\lfloor m/2\rfloor}.
\tag{4.6}
$$

The coupling (4.3) gives, for $0\leq i<m$, $$
X'=z^iX+P_i,\qquad \deg P_i<i.
$$ Consequently $X'_{\geq i+1}$ is a function of $X_{\geq1}$, while $$
X'_i=X_0+\phi_i(X_{\geq1})
$$ for a deterministic linear function $\phi_i$. Since $X'$ has law
$\mu_m$, conditioning first on the full vector $X_{\geq1}$ gives $$
\begin{aligned}
H(X_i\mid X_{\geq i+1})
&=H(X'_i\mid X'_{\geq i+1})\\
&\geq H(X'_i\mid X_{\geq1})\\
&=H(X_0\mid X_{\geq1})
=\alpha_{m,0}.
\end{aligned}
\tag{4.7}
$$ Summing (4.7) over $i$ and using the chain rule proves
$\alpha_{m,0}\leq h_m$.

For each even $i$ with $i+1<m$, the two coefficients $(X'_i,X'_{i+1})$
are an invertible affine function of $(X_0,X_1)$ when $X_{\geq2}$ is
fixed. Indeed, the coefficient of $X_0$ in $X'_i$ is $1$, the
coefficient of $X_0$ in $X'_{i+1}$ is $0$, and the coefficient of $X_1$
in $X'_{i+1}$ is $1$. Moreover, $X'_{\geq i+2}$ is a function of
$X_{\geq2}$. Hence $$
\begin{aligned}
H(X_i,X_{i+1}\mid X_{\geq i+2})
&=H(X'_i,X'_{i+1}\mid X'_{\geq i+2})\\
&\geq H(X'_i,X'_{i+1}\mid X_{\geq2})\\
&=H(X_0,X_1\mid X_{\geq2}).
\end{aligned}
$$ The pairs $(X_i,X_{i+1})$, for even $i$, are disjoint. Applying the
chain rule from the highest pair downwards gives $$
\lfloor m/2\rfloor\,H(X_0,X_1\mid X_{\geq2})
\leq H(X)=m h_m,
$$ which proves the third bound.

It remains to prove $\alpha_m\leq h_m$. Put $B=z^{1/p}$. For each $$
r=-(p-1),\ldots,0,
$$ the list $$
B^r,B^{r+1},\ldots,B^{r+m-1}
\tag{4.8}
$$ is a basis of $\mathcal R_m$, since $B-1$ has order one. In each list
the integral powers are exactly $$
1,z,\ldots,z^{d-1}
$$ for some $d\geq0$. The remaining basis vectors have the form $$
w=z^{i-s/p},
\qquad 1\leq s\leq p-1,\quad 0\leq i\leq d.
$$ Let $\pi X=X_{\geq d}$, the projection onto the coefficients of
degree at least $d$. The images $\pi w$ of the nonintegral basis vectors
form a basis of the quotient space.

Fix one such $w=z^{i-s/p}$. By (4.3), $$
\pi X'=\pi(z^iX),
$$ because $\deg P_i<i\leq d$. The kernel of $S_s$ is
$\langle z^{-s/p}\rangle$, and the two possible inputs with the same
value of $S_sX$ differ by $z^{-s/p}$. Consequently, the two
corresponding values of $\pi X'$ differ by $\pi(z^{i-s/p})=\pi w$. Hence
$\pi X'\bmod\langle\pi w\rangle$ is determined by $S_sX$, and $$
\begin{aligned}
H\big(\pi X'\mid \pi X'\bmod\langle\pi w\rangle\big)
&\geq H(\pi X'\mid S_sX)\\
&=H(X_0\mid S_sX)
=\alpha_{m,s}.
\end{aligned}
\tag{4.9}
$$ The left side is the conditional entropy in the quotient-basis
direction $\pi w$.

By the chain rule in the quotient basis, the entropy $H(\pi X')$ is at
least the sum of these directional conditional entropies over all
nonintegral basis vectors. For the integral powers $1,z,\ldots,z^{d-1}$,
use (4.7) in descending order: $$
H(X_{<d}\mid X_{\geq d})
=\sum_{i=0}^{d-1}H(X_i\mid X_{\geq i+1})
\geq d\,\alpha_{m,0}.
$$ Combining the quotient and integral parts shows that, for each list
(4.8), the sum of its $m$ corresponding values among
$\alpha_{m,0},\ldots,\alpha_{m,p-1}$ is at most $H(X)=mh_m$.

Across the $p$ lists, each residue class of the exponent of $B$ modulo
$p$ occurs exactly $m$ times. Therefore $$
m\sum_{s=0}^{p-1}\alpha_{m,s}
\leq p\,m h_m,
$$ which is precisely $\alpha_m\leq h_m$. This proves (4.6).

### 4.2. Forcing the limiting entropy to be maximal

By (4.5) and (4.6), $h_m$ decreases to a limit $h\geq0$, and $$
\sum_{m\geq2}
\frac{h_m-\alpha_m+I_m}{m-1}<\infty.
\tag{4.10}
$$ Both terms in the numerator are nonnegative. We may therefore choose
a sequence $m\to\infty$, together with all its fixed translates, such
that $$
\alpha_{m+j}\to h,\qquad I_{m+j}\to0
\tag{4.11}
$$ for every fixed integer $j$. To see this, for each $k$ the set of
indices where $h_m-\alpha_m+I_m>1/k$ has finite harmonic sum. The same
is true after taking the union of its finitely many translates by
$-k,\ldots,k$. A diagonal choice outside these sets gives (4.11).

Since the digit alphabet has fixed finite size $p$, $I_m\to0$ implies
that, for each fixed $s$, the law of $Y_s$ is $o(1)$ in total variation
from the marginal law $\mu_{m-1}$.

For random $s$, we have $$
\alpha_m
=H(c\mid Y_s,s)
\leq H(c\mid Y_s)
\leq \alpha_{m-1,0}
\leq h_{m-1}.
\tag{4.12}
$$ For the middle inequality, $Z=zY_s+c$ has law $\mu_{m-1}$, and its
positive-degree coefficients are determined by $Y_s$. Its constant term
is $(Y_s)_0+c$. Thus $$
H(c\mid Y_s)=H(Z_0\mid Y_s)
\leq H(Z_0\mid Z_{\geq1})
=\alpha_{m-1,0},
$$ because $S_0Z$ is equivalent to $Z_{\geq1}$. Since the two outer
bounds in (4.12) tend to $h$, we get $\alpha_{m-1,0}\to h$, and hence
$\alpha_{m,0}\to h$ after shifting the index. Moreover, $$
I(s;c,Y_s)
=I_m+H(c\mid Y_s)-\alpha_m\to0.
\tag{4.13}
$$ In particular, the joint laws of $(c,Y_0)$ and $(c,Y_1)$ are $o(1)$
apart in total variation.

Put $B=z^{1/p}$. Since $$
S_0(BX)=S_1X,\qquad (BX)_0=c,
$$ and $X\mapsto(c,S_0X)$ is a bijection, (4.13) gives $$
d_{\rm TV}(\mu_m,\mathcal L(BX))=o(1).
$$ Since $B^p=z$, it follows that $$
d_{\rm TV}(\mu_m,\mathcal L(zX))=o(1).
\tag{4.14}
$$ Applying multiplication by $z^{-1}$ to this relation also shows that
$\mathcal L(z^{-1}X)$ is $o(1)$ from $\mu_m$.

For a nonzero $w\in\mathcal R_m$, write $$
D_w=H(X\mid X\bmod\langle w\rangle).
$$ This is the conditional entropy in the one-dimensional direction
$\langle w\rangle$. We have $$
D_1=\alpha_{m,0}\to h.
$$ Also $$
D_z=D_1(\mathcal L(z^{-1}X))\to h,
$$ because multiplication by $z^{-1}$ carries the direction
$\langle z\rangle$ to $\langle1\rangle$, and conditional entropy is
continuous under total-variation perturbations when the conditioned
variable is binary.

Finally, $D_t\geq h-o(1)$. Apply $S_2$ to a variable $X'$ with law
$\mu_{m+1}$, and put $Y=S_2X'$. The law of $Y$ is $o(1)$ from $\mu_m$,
since the fixed-digit law is close to the random-digit marginal.
Changing the constant term of $X'$ changes $Y$ by $$
S_2(1)=\frac{1+z^2}{1+z}=t.
$$ Consequently, the coset $Y\bmod\langle t\rangle$ is determined by
$X'_{\geq1}$, and $$
D_t(\mathcal L(Y))
=H(Y\mid Y\bmod\langle t\rangle)
\geq H(Y\mid X'_{\geq1})
=H(X'_0\mid X'_{\geq1})
=\alpha_{m+1,0}.
$$ The binary conditional-entropy continuity bound then gives
$D_t\geq h-o(1)$.

Let $Z=X_{\geq2}$. The three directions $1,t,z=1+t$ are the three
nonzero vectors in the first two coordinates. Any two distinct ones form
a basis of those coordinates. Hence, for distinct $v,w\in\{1,t,z\}$, $$
D_v+D_w
\leq H(X_0,X_1\mid Z)
\leq2h+o(1).
\tag{4.15}
$$ The first gap is the conditional mutual information of the two
coordinates in the corresponding basis. Since each of $D_1,D_t,D_z$
tends to $h$, all three gaps tend to zero, and $$
H(X_0,X_1\mid Z)\to2h.
$$

It follows that the conditional law of $(X_0,X_1)$ given $Z$ is, on
average, $o(1)$ in total variation from the set consisting of the four
point masses and the uniform law on $\mathbb F_2^2$. Indeed, if all
three pairwise mutual informations among $X_0,X_1,X_0+X_1$ vanish, then,
writing $$
u=\mathbb E((-1)^{X_0}),\quad
v=\mathbb E((-1)^{X_1}),\quad
w=\mathbb E((-1)^{X_0+X_1}),
$$ pairwise independence gives $u=vw$, $v=uw$, and $w=uv$. The only
possibilities are the uniform law ($u=v=w=0$) and the four point masses
($|u|=|v|=|w|=1$). Compactness of the simplex of laws on $\mathbb F_2^2$
gives the asserted approximation.

Assign each conditional law to a nearest one of these five laws, with
arbitrary fixed choices for ties. Let $\mathcal D_m$ be the set of
$X\in\mathcal R_m$ whose conditional law is assigned to a point mass.
Membership in $\mathcal D_m$ depends only on $Z$. Since the five model
laws have entropies zero or two, and $H(X_0,X_1\mid Z)\to2h$, we obtain
$$
\mu_m(\mathcal D_m)=1-h+o(1).
\tag{4.16}
$$ Replacing the conditional laws by their assigned model laws changes
the full law by $o(1)$ in total variation.

Now
\[
S_1X=zS_0X+c.
\tag{4.17}
\]
Both \(S_1X\) and \(zS_0X\) have laws \(o(1)\) from
\(\mu_{m-1}\). For \(S_1X\), this follows from \(I_m\to0\); for
\(zS_0X\), it follows from the \(z\)-invariance (4.14) at level
\(m-1\). Their positive-degree coefficients agree.

On the event
\[
E=\{S_1X\in\mathcal D_{m-1}\},
\]
the common positive-degree tail is assigned to a point mass. By the
definition of \(\mathcal D_{m-1}\), the constant coefficient is then
asymptotically determined by that tail. Since both random series have
marginal laws \(o(1)\) from \(\mu_{m-1}\), their constant coefficients
must agree except on an event of probability \(o(1)\). In view of
(4.17), this implies
\[
\mathbb P(E,c=1)=o(1).
\tag{4.18}
\]

The event \(E\) depends only on \(X_{\geq1}\): the positive-degree
coefficients of \(S_1X\) are those of \(zS_0X\), and \(S_0X\) is
determined by \(X_{\geq1}\). On the complement of \(\mathcal D_m\),
the conditional law of \((X_0,X_1)\), given \(Z=X_{\geq2}\), is
asymptotically uniform. In particular, conditional on \(X_1,Z\),
the bit \(c=X_0\) is asymptotically uniform. Hence
\[
\begin{aligned}
\mathbb P(E,X\notin\mathcal D_m)
&=2\mathbb P(E,X\notin\mathcal D_m,c=1)+o(1)\\
&=o(1),
\end{aligned}
\]
by (4.18). Since
\[
\mathbb P(E)=1-h+o(1),
\qquad
\mu_m(\mathcal D_m)=1-h+o(1),
\]
we obtain
\[
\mathbb P\big(E\mathbin{\triangle}\{X\in\mathcal D_m\}\big)=o(1),
\qquad
\mathbb P(X\in\mathcal D_m,\ c=1)=o(1).
\tag{4.19}
\]

For each fixed \(K\), the laws of \(S_1^iX\) are \(o(1)\) from
\(\mu_{m-i}\), for \(0\leq i<K\). This follows by induction from the
fixed-digit total-variation convergence: applying a measurable map
cannot increase total variation distance. Iterating (4.19), we find
that with probability at least \(1-h-o(1)\), all the constant terms of
\[
X,S_1X,\ldots,S_1^{K-1}X
\]
vanish. By (2.8), this is equivalent to
\[
X\equiv0\pmod{t^K}.
\]
Consequently, (4.1) gives
\[
1-h\ll_p K^{-1/40}.
\]
Since \(K\) is arbitrary, \(h=1\).

Since \(h_m\leq1\) and \(h_m\downarrow h=1\), we have \(h_m=1\)
for every fixed \(m\). Thus \(\mu_m\) is uniform on \(\mathcal R_m\).
Recall that \(\mu_m\) was obtained from the initial interval
\[
0\leq n<N_m,\qquad
N_m=\left\lfloor\frac{N}{p^{m-1}}\right\rfloor.
\]
Given any sequence \(M\to\infty\), apply the argument with
\(N=p^{m-1}M\), so that \(N_m=M\). It follows that every
subsequential limit of the law of \(F_n\bmod t^m\), for
\(0\leq n<M\), is uniform. Hence this empirical law converges to the
uniform law as \(M\to\infty\).

## 5. Recovering the joint parity distribution

Fix \(s\in\{0,\ldots,p-1\}\) and write
\[
n=pu+p-1-s.
\]
By (2.2) and (2.7),
\[
a(n)=g(u)=F_u(1),\qquad
a(pn)=g(n)=(S_sF_u)(1).
\]
Moreover, taking \(s=p-1\) in (2.7) gives
\[
S_{p-1}F_v=F_{pv}.
\]
Thus
\[
\begin{aligned}
\big(a(n),a(pn),\ldots,a(p^{m-1}n)\big)
=\big(&F_u(1),\ (S_sF_u)(1),\\
&(S_{p-1}S_sF_u)(1),\ldots\big).
\end{aligned}
\tag{5.1}
\]

For each fixed \(s\), the map
\[
X\longmapsto(X_0,S_sX)
\]
is a bijection from \(\mathcal R_m\) to
\(\mathbb F_2\times\mathcal R_{m-1}\). Iterating this bijection with
\(s=p-1\) shows that the vector in (5.1) is a bijective image of
\(F_u\bmod t^m\). Since the latter is asymptotically uniform, every
vector in \(\mathbb F_2^m\) occurs with frequency \(2^{-m}\) in each
residue class \(n\bmod p\). Averaging over the \(p\) residue classes
proves (1.1). The case \(m=1\) gives (1.2), completing the proof.

## 6. Further consequence

Since
\[
[t^j]F_n
=\sum_{i=0}^n\binom{n-i+j}{j}a(i)
\quad\text{in }\mathbb F_2,
\]
the same argument gives joint equidistribution of every fixed number
of iterated partial sums of the parity sequence \(a(n)\), each
summation starting at index zero.

## Reference

Y. Ding, H. Liu and Z. Wang, *Note on a theorem of Birch--Erd\H{o}s
and m-ary partitions*, \textit{Journal of Number Theory}
\textbf{279} (2026), 910--928.
[DOI: 10.1016/j.jnt.2025.07.009](https://doi.org/10.1016/j.jnt.2025.07.009).
The ternary parity statement is Conjecture 2 in their
[preprint](https://arxiv.org/pdf/2503.11676#page=3).
