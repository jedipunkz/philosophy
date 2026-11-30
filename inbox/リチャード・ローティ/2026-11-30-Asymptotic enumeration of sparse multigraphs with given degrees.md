---
source: "https://arxiv.org/abs/1303.4218v2"
title: "Asymptotic enumeration of sparse multigraphs with given degrees"
author: "Catherine Greenhill, Brendan D McKay"
year: "2013"
publication: "arXiv preprint / math.CO"
download: "https://arxiv.org/pdf/1303.4218v2"
pdf: "https://arxiv.org/pdf/1303.4218v2"
captured_at: "2026-11-30T07:32:18Z"
updated_at: "2026-11-30T07:32:18Z"
capture_tool: "scrapem"
source_name: "arxiv"
keyword: "リチャード・ローティ"
query: "Richard McKay Rorty"
tags:
  - "現代哲学"
  - "プラグマティズム"
  - "ネオプラグマティズム"
  - "反表象主義"
status: raw
---

# Asymptotic enumeration of sparse multigraphs with given degrees

- 著者: Catherine Greenhill, Brendan D McKay
- 年: 2013
- 掲載情報: arXiv preprint / math.CO
- 情報源: [arxiv](https://arxiv.org/abs/1303.4218v2)
- ダウンロード: https://arxiv.org/pdf/1303.4218v2
- PDF: https://arxiv.org/pdf/1303.4218v2

## Obsidian Links

- 研究動向: [[リチャード・ローティ-現代研究動向]]
- キーワード: [[リチャード・ローティ]]
- 関連分野: [[現代哲学]]
- 関連分野: [[プラグマティズム]]
- 関連分野: [[ネオプラグマティズム]]
- 関連分野: [[反表象主義]]
- 関連タグ: #現代哲学 #プラグマティズム #ネオプラグマティズム #反表象主義

## Abstract

Let J and J* be subsets of Z+ such that 0,1\in J and 0\in J*. For infinitely many n, let k=(k_1,..., k_n) be a vector of nonnegative integers whose sum M is even. We find an asymptotic expression for the number of multigraphs on the vertex set {1,..., n} with degree sequence given by k, such that every loop has multiplicity in J* and every non-loop edge has multiplicity in J. Equivalently, these are symmetric integer matrices with values J* allowed on the diagonal and J off the diagonal. Our expression holds when the maximum degree K satisfies K = o(M^(1/3)). We prove this result using the switching method, building on an asymptotic enumeration of simple graphs with given degrees (McKay and Wormald, 1991). Our application of the switching method introduces a novel way of combining several different switching operations into a single computation.

## PDF Text

arXiv:1303.4218v2 [math.CO] 22 Sep 2013

Asymptotic enumeration of sparse multigraphs with given degrees
Catherine Greenhill ∗

Brendan D. McKay ∗

School of Mathematics and Statistics

Research School of Computer Science

The University of New South Wales

Australian National University

Sydney NSW 2052, Australia

Canberra, ACT 0200, Australia

csg@unsw.edu.au

bdm@cs.anu.edu.au

Abstract
Let J and J ∗ be subsets of N such that 0, 1 ∈ J and 0 ∈ J ∗ . For infinitely many n, let k = (k1 , . . . , kn ) be a vector of nonnegative integers whose sum M is even. We find an asymptotic expression for the number of multigraphs on the vertex set {1, . . . , n}
with degree sequence given by k, such that every loop has multiplicity in J ∗ and every non-loop edge has multiplicity in J. Equivalently, these are symmetric integer matrices with values J ∗ allowed on the diagonal and J off the diagonal. Our expression holds when the maximum degree kmax satisfies kmax = o(M 1/3 ). We prove this result using the switching method, building on an asymptotic enumeration of simple graphs with given degrees (McKay and Wormald, 1991). Our application of the switching method introduces a novel way of combining several different switching operations into a single computation.

1

Introduction

Multigraphs arise in many applications including modelling transportation networks [1], the structure of RNA [6, 10] and in nonparametric statistics [7]. We use terminology “multigraphs” inclusively, with both multiple edges and (possibly multiple) loops allowed. We seek an asymptotic enumeration formula for multigraphs with a given degree sequence, satisfying certain conditions.
∗

Research supported by the Australian Research Council.

1

Let ki,n be a nonnegative integer for all pairs (i, n) of integers which satisfy 1 ≤ i ≤ n.
Then for each n ≥ 1, let k = k(n) = (k1,n , . . . , kn,n ). We usually write ki instead of ki,n .
P
Define M = ni=1 ki . We assume that M is even for an infinite number of values of n, and tacitly restrict ourselves to such n.
For subsets J, J ∗ of N, define G(k, J, J ∗ ) to be the set of all multigraphs on the vertex set
{1, . . . , n} with degree sequence given by k such that the multiplicity of every loop belongs to J ∗ and the multiplicity of every non-loop edge belongs to J. Loops contribute 2 to the degree of their vertex. Also define G(k) to be the set of multigraphs on {1, . . . , n} with degree sequence k (and no restrictions on the multiplicities).
Equivalently we may think of G(k, J, J ∗ ) as the set of all n × n symmetric matrices
A = (aij ) with all diagonal entries in J ∗ , all off-diagonal entries in J and with
X
2aii +
aij = ki
(1.1)
j6=i

for i = 1, 2, . . . , n. Note that diagonal entries are weighted by 2 in the row sum.
Let kmax = maxni=1 ki . We find an asymptotic expression for
G(k, J, J ∗ ) = |G(k, J, J ∗ )|
that holds when kmax = o(M 1/3 ). For r = 1, 2, . . . let
Mr =

n
X

[ki ]r

i=1

where [a]r = a(a − 1)(a − 2) · · · (a − r + 1) denotes the falling factorial. Then M1 = M and
Mr ≤ kmax Mr−1 for all r ≥ 2.
For i ≥ 0, define xi =


 1,

if i ∈ J,

 0,

otherwise;

yi =


 1,

if i ∈ J ∗ ,

 0,

otherwise.

Our main result is the following.
Theorem 1.1. Let J and J ∗ be subsets of N such that 0, 1 ∈ J and 0 ∈ J ∗ . Suppose that
3
n → ∞, M → ∞ and kmax
= o(M ). Then
G(k, J, J ∗ )
M!
exp
=
(M/2)! 2M/2 k1 ! · · · kn !



 M2
 M22
M24
+
+ x2 − 12
M
2M 2 4M 5

2
2
M2 M3
3
1 M3
−
+ x3 − x2 + 3 )
+ O(kmax /M ) .
2M 4
2M 3

y1 − 12

2

For convenience, we restate the formula in the regular case.
Corollary 1.2. Suppose that k = (k, . . . , k) with kn even, such that k = o(n1/2 ) as n → ∞.
Then

(kn)!
2
G(k, J, J ∗ ) =
exp
−Q(k, n)
+
O(k
/n)
,
(kn/2)! 2kn/2 (k!)n where


k3
(6x2 − 6x3 + 1).
Q(k, n) = 41 (k − 1) (−1)x2 (k − 1) + 2(−1)y1 +
12n

Setting y1 = x2 = x3 = 0 we recapture the asymptotic expression for sparse simple graphs with given degrees presented in [17, Theorem 5.2]. Similarly, setting y1 = 1, x2 = x3 = 0 we obtain the asymptotic enumeration by degree sequence of sparse graphs with loops allowed but no multiple edges: this is the second expression in [5, Theorem 1.5].
We remark that the conditions 0 ∈ J ∗ and 0, 1 ∈ J in Theorem 1.1 can be replaced by weaker conditions: namely, that J ∗ is non-empty and that J has at least two elements with the smallest two consecutive. Let s denote the least element of J ∗ and let t, t + 1 be the smallest two elements of J. This case is reduced to ours by subtracting s from each diagonal element, t from each off-diagonal element, and 2s + (n − 1)t from each ki , provided the new degree sequence satisfies the conditions of Theorem 1.1.
Theorem 1.1 is proved using the switching method, building on an asymptotic enumeration of simple graphs with given degrees [17]. Our application of the switching method introduces a novel way of combining several different switching operations into a single computation.
The remainder of the paper is structured as follows. The history of this asymptotic enumeration problem is briefly reviewed in Section 1.1, then the new switching theorem is given in Section 2. In Section 3 we describe 15 types of switchings on multigraphs, which are used to show that certain multiplicities of edges or loops are rare. These switchings are analysed together in Subsection 3.14 using the new switching theorem. In Section 4 we complete the enumeration with the help of some calculations performed in [17].
Finally, in Section 5 we show that a naı̈ve argument leads to a formula for G(k, J, J ∗ )
which differs asymptotically by a constant factor from the result of Theorem 1.1 in the regular case. The constant factor takes two different values, depending on whether 2 ∈ J.

1.1

History

The earliest work on this problem was that of Read [19, p. 156], who found exact and asymptotic formulae when k1 = · · · = kn = 3, for all four combinations of J ∗ ∈ {{0}, N}
3

and J ∈ {{0, 1}, N}. The best result for J ∗ = {0}, J = {0, 1} in the sparse range is that of McKay and Wormald [17] who treated kmax = o(M 1/3 ); see that paper for a survey of the many earlier results on the 0-1 case. In addition to J ∗ = {0}, J = {0, 1}, Bender and
Canfield [3] found the asymptotics for J ∗ = {0}, J = N when kmax = O(1). (Although that paper allows nonzero diagonal entries, they contribute singly to the row sums, not doubly as we have it.)
In [15], McKay and Wormald considered J ∗ = {0}, J = {0, 1} in the dense domain defined by min{k, n − k − 1} ≥ cn/ log n for c > 32 and |ki − k| = O(n1/2+ε ) for all i, where k is the average degree. McKay [12] found a better error term under the same conditions, while Barvinok and Hartigan allowed a wider range of degrees [2]. Greenhill and McKay [5]
added the option of loops in both the sparse and dense ranges by considering J ∗ = {0, 1},
J = {0, 1}. Finally, McLeod and McKay [13] analysed the case of J ∗ = {0}, J = N when k1 = · · · = kn > cn/ log n for c > 16 .
For sparse rectangular matrices which are not necessarily symmetric, see Greenhill and
McKay [4].

2

The switching theorem

In order to bound the number of multigraphs having some unusual properties, we will apply the method of switchings. It will be necessary to apply several switching types, which we could analyse one at a time as in [4]. Instead we now prove a generalized switching theorem that allows us to analyse all of them at once.
In order to facilitate use of the method in future work, we will present the theorem in greater generality than is required in this paper.
Theorem 2.1. Let Γ = Γ (V, E) be a directed multigraph, and let α : E → R+ be a positive weighting of the edges of Γ . Fix a non-empty finite set C, whose elements we will call colours, and let c : E → C be an edge colouring of Γ (which need not be proper). For all v ∈ V and c ∈ C denote by Γc− (v) the set of edges of colour c entering v, and by Γc+ (v) the set of edges of colour c leaving v.
We introduce the set of variables {N (v) : v ∈ V } ∪ {s(e) : e ∈ E} and consider the following system of linear inequalities on these variables:
N (v) ≥ 0,

(v ∈ V )

(2.1)

s(e) ≥ 0,

(e ∈ E)

(2.2)

4

X

s(e) ≤ N (v),

(v ∈ V, c ∈ C)

(2.3)

(v ∈ V, c ∈ C, Γc+ (v) 6= ∅).

(2.4)

e∈Γc− (v)

X

α(e)s(e) ≥ N (v),

e∈Γc+ (v)

Let C(v) = {c ∈ C : Γc− (v) 6= ∅} be the set of colours entering v. For each v ∈ V which is
P
not a source, let λc (v), c ∈ C(v) be positive numbers such that c∈C(v) λc (v) ≤ 1. For each vw ∈ E, define α̂(vw) = α(vw)/λc(vw) (w). Extend this function to any directed path P by
Q
defining α̂(P ) = e∈P α̂(e).
Now suppose that Y, Z ⊆ V satisfy the following conditions:
1. Z 6= ∅ and Y ∩ Z = ∅;
2. If v ∈ V is a sink of Γ , or if α̂(vw) ≥ 1 for some vw ∈ E, then v ∈ Z.
For any W, W 0 ⊆ V , define P(W, W 0 ) to be the set of non-trivial directed paths in Γ which start in W , end in W 0 , and have no internal vertices in Y ∪Z. Then every solution of (2.1)–
(2.4) satisfies
X
maxP ∈P(Y,Z) α̂(P ) X
N (v) ≤
N (v),
(2.5)
1 − maxP ∈P(Y,Y ) α̂(P ) v∈Z
v∈Y
where the maximum over an empty set is taken to be 0.
Proof. The case of one colour appears in [9, Theorem 3], apart from an inconsequential difference in the conditions on Z. We proceed by reducing the general problem to one in which there is only one colour, then modifying Γ slightly so that [9, Theorem 3] applies.
Define Γ − (v) and Γ + (v) to be the set of all edges (regardless of colour) entering v or leaving v, respectively. For each edge vw ∈ E, define ŝ(vw) = s(vw)λc(vw) (w). If we weight inequality (2.3) by λc (v) and sum over c ∈ C(v), we obtain
X

ŝ(e) ≤ N (v),

(v ∈ V ).

(2.6)

e∈Γ − (v)

Similarly, if Γ + (v) 6= ∅, then we can sum (2.4) over those c ∈ C with Γc+ (v) 6= ∅ to obtain
X
α̂(e)ŝ(e) ≥ N (v),
(v ∈ V, Γ + (v) 6= ∅).
(2.7)
e∈Γ + (v)

Together with the nonnegativity of N (v) and ŝ(e), we have equations of the form of (2.1)–
(2.4) with only one colour.

5

Next remove from Γ all edges vw where v ∈ Z. Doing so can only weaken the conditions, by decreasing the left hand side of some inequalities in (2.6) or removing some inequalities in (2.7). Note that none of the quantities in (2.5) are changed by removal of these edges.
After this change to Γ , Z satisfies the requirements of [9, Theorem 3], with the variable X
defined there set equal to Z. Applying that theorem to the system defined by (2.6), (2.7)
and the nonnegativity of N (v) and ŝ(e) gives (2.5).
We now describe how Theorem 2.1 can be used for counting.
Suppose we have a finite set of “objects” partitioned into disjoint classes S(v), where v ∈ V for some index set V . Define N (v) = |S(v)| for each v ∈ V . Also suppose that for each c ∈ C we have a relation Ψc between objects: to be precise, Ψc is a multiset of ordered pairs (Q, R) of objects. (We call Ψc a switching and usually define it by some operation that modifies Q to make R.)
Now define an edge-coloured directed multigraph Γ = (V, E) with vertex set V , where
Γ has a directed edge vw of colour c if and only if (Q, R) ∈ Ψc for some Q ∈ S(v) and
R ∈ S(w). (There is at most one edge of each colour between any pair of distinct vertices of Γ .) For each vw ∈ E let s0 (vw) = |{(Q, R) ∈ Ψc : Q ∈ S(v), R ∈ S(w)}|, counting multiplicities, where c is the colour of vw.
Fix v ∈ V and c ∈ C such that Γc+ (v) 6= ∅. Suppose that for any Q ∈ S(v) there are at least ac (v) > 0 objects R with (Q, R) ∈ Ψc , counting multiplicities. Then
X

s0 (e) ≥ ac (v)N (v).

e∈Γc+ (v)

Similarly, for fixed w ∈ V and c ∈ C, suppose that for every R ∈ S(w) there are at most bc (w) > 0 objects Q with (Q, R) ∈ Ψc , counting multiplicities. Then
X
s0 (e) ≤ bc (w)N (w).
e∈Γc− (w)

Defining s(vw) = s0 (vw)/bc(vw) (w) and α(vw) = bc(vw) (w)/ac(vw) (v) we obtain equations (2.1)–
P
(2.4). Theorem 2.1 can thus be used to bound the relative values of v∈Z |S(v)| and
P
P
P
v∈Y |S(v)| if Y, Z satisfy the requirements of the lemma. Since v∈Z |S(v)| ≤
v∈V |S(v)|,
P
P
this also bounds v∈Y |S(v)| relative to v∈V |S(v)|; i.e., it bounds the fraction of all objects
S
that lie in v∈Y S(v).

6

3

Switchings on multigraphs

Define

N1 = max dlog M e, d480M2 /M e ,

N2 = max dlog M e, d240M22 /M 2 e ,

N3 = max dlog M e, d240M32 /M 3 e .

(3.1)

(We have not attempted to optimise constants.) Given a multigraph Q, let `D (Q) denote the number of loops with multiplicity D and let eD (Q) denote the number of non-loop edges with multiplicity D, for D ≥ 1.
Let
G0 = G(k, J ∪ {4, 5, 6, . . .}, J ∗ ∪ {2, 3, 4, . . .})
be the set of all multigraphs with degree sequence k, and allowing all multiplicities except for those in {1} − J ∗ on loops and those in {2, 3} − J on non-loops. Note that G(k, J, J ∗ ) ⊆ G0 .
We also define the subsets Y , Z of G0 by
Y = G0 − {Q ∈ G0 | `D (Q) = 0 for D ≥ 2, eD (Q) = 0 for D ≥ 4,
`1 (Q) ≤ N1 , e2 (Q) ≤ N2 , e3 (Q) ≤ N3 },

(3.2)

Z = {Q ∈ G0 | `D (Q) = 0 for D ≥ 2, eD (Q) = 0 for D ≥ 4,
`1 (Q) ≤ dN1 /2e, e2 (Q) ≤ dN2 /2e, e3 (Q) ≤ dN3 /2e}.

(3.3)

We define 15 coloured switchings which act to reduce the number of loops or edges with high multiplicities, moving in steps from Y towards Z. These switchings are defined below, together with a description of when each should be used. Indeed, any given switching will only be used on multigraphs in G0 for which none of the switchings with a lower-labelled colour are applicable. An important property of all the switchings is that they do not create simple loops (with multiplicity 1) and they do not create non-loop edges of multiplicity
2 or 3, as these may not be allowed for multigraphs in G0 .
For each switching colour c and multigraphs Q, R we will define the following parameters:
• ac (Q) is a lower bound on the number of ways in which a switching of colour c can be applied to Q.
• bc (R) is an upper bound on the number of ways in which a switching of colour c can produce R.
• If R can be obtained from Q by performing a switching of colour c, then we let α(Q, R)
be an upper bound on bc (R)/ac (Q). (Note that the colour c is determined by the edge QR.)
7

Finally in Section 3.14 we will analyse all the switchings at once by applying Theorem 2.1.

3.1

Switchings of colour 1

A switching of colour 1 is used to reduce the number of loops of multiplicity equal to 2 or multiplicity at least 4. It is applied to multigraphs Q ∈ G0 with L(Q) > d3M 1/2 e, where
X
L(Q) = `2 (Q) +
`D (Q)
(3.4)
D≥4

is the number of loops in Q with multiplicity 2 or multiplicity at least 4. The switching is described by the sequence (v1 , v2 ) of distinct vertices such that there is a loop of multiplicity
D1 at v1 and a loop of multiplicity D2 at v2 , with D1 , D2 ∈ {2} ∪ {4, 5, . . .}.
Let m be the multiplicity of the edge from v1 to v2 in Q (which may equal zero). The switching reduces the multiplicity of both loops by 2, and increases the multiplicity of the edge {v1 , v2 } by 4. This operation is depicted in Figure 1.
D1

D1 − 2

D2
m

D2 − 2
m+4

Figure 1: A switching of colour 1

Suppose that R can be produced from Q using a switching of colour 1. The number of ways to perform a switching of colour 1 in Q is exactly
[L(Q)]2 ≥ 9M
as there is no restriction on the value of m. The number of ways that R can be produced using a switching of colour 1 is bounded above by M/4, which is a bound on the number of ways to choose an oriented edge with multiplicity at least 4. Hence we can set a1 (Q) = 9M
and b1 (R) = M/4, giving
1.
α(Q, R) = 36

3.2

Switchings of colour 2

A switching of colour 2 is used to reduce the number of loops of multiplicity three to at most d3M 1/2 e. It is performed for multigraphs Q for which switchings of colour 1 do not

8

apply and such that `3 (Q) > d3M 1/2 e. The switching is described by the sequence (v1 , v2 )
of distinct vertices such that there is a loop of multiplicity 3 at v1 and at v2 .
Let m be the multiplicity of the edge from v1 to v2 in Q (which may equal zero). The switching removes the loop at v1 and at v2 , and increases the multiplicity of the edge {v1 , v2 }
by 6, as illustrated in Figure 2.
3

3
m

m+6

Figure 2: A switching of colour 2

Suppose that the multigraph R can be produced from Q using a switching of colour 2.
The number of ways to perform a switching of colour 2 in Q is exactly [`3 (Q)]2 ≥ 9M , and the number of ways that R can be produced using a switching of colour 2 is at most M/6
(since an oriented edge of multiplicity at least 6 determines the reverse operation, from R
to Q). Hence we can take a2 (Q) = 9M and b2 (R) = M/6, leading to
1.
α(Q, R) = 54

3.3

Switchings of colour 3

A switching of colour 3 is used to reduce the number of loops of multiplicity 1 to at most dM 1/2 e. It is applied to multigraphs Q for which switchings of colour 1 and 2 do not apply and such that `1 (Q) > dM 1/2 e. The switching is defined by the sequence (v1 , v2 , v3 ) of distinct vertices such that each of v1 , v2 , v3 has a simple loop in Q (of multiplicity 1), and none of the edges {v1 , v2 }, {v1 , v3 }, {v2 , v3 } are present in Q. The switching removes these three loops and joins the three vertices pairwise by simple edges (of multiplicity 1), as illustrated in Figure 3.
Suppose that the multigraph R can be produced from Q using a switching of colour 3.
The number of ways to perform a switching of colour 3 in Q is at least

[`1 (Q)]3 − O kmax `1 (Q)2 = `1 (Q)3 (1 − o(1)) ≥ 21 M 3/2 , while the number of ways that R can be produced using a switching of colour 3 is at most kmax M . Therefore we can take a3 (Q) = 12 M 3/2 and b3 (R) = kmax M , leading to
α(Q, R) =

2kmax
= o(1).
M 1/2
9

1

0
1

0

0

1

1

1

1

Figure 3: A switching of colour 3

3.4

Switchings of colour 4

A switching of colour 4 is used to reduce the number of non-loop edges of multiplicity greater
1/2
than max{4, dkmax e}. It is applied to multigraphs Q for which switchings of colours 1, 2, 3
1/2
do not apply and such that E + (Q) > d4kmax M 1/2 e, where kX
max

E + (Q) =

eD (Q).

(3.5)

1/2

D=max{4, dkmax e}+1

A switching of colour 4 in Q is described by a sequence (v1 , w1 , v2 , w2 ) of distinct vertices such that
• the multiplicity of edge (v1 , w1 ) in Q is D1 and the multiplicity of (v2 , w2 ) in Q is D2 ,
1/2
where D1 , D2 > max{4, dkmax e},
• the edges {v1 , v2 } and {w1 , w2 } have multiplicity zero in Q (they are non-edges).
The switching reduces the multiplicity of edges (v1 , w1 ) and (v2 , w2 ) by one and gives multiplicity 1 to edges {v1 , v2 } and {w1 , w2 }, as shown in Figure 4.
D1 − 1

D1

0

0

1

1

D2 − 1

D2

Figure 4: A switching of colour 4 or 5

10

Now suppose that the multigraph R can be produced from Q using a switching of colour 4.
The number of switchings of colour 4 that can be performed in Q is bounded below by
2
E + (Q)) = 4E + (Q)2 (1 − o(1)) ≥ 64 kmax M (1 − o(1)) > 60kmax M,
4[E + (Q)]2 − O(kmax

and the number of switchings of colour 4 that can produce R is at most
2
M
2kmax
1/2

max{4, dkmax e}2

≤ 2kmax M.

Hence we can take a4 (Q) = 60 kmax M and b4 (R) = 2kmax M , leading to
1.
α(Q, R) = 30

3.5

Switchings of colour 5

A switching of colour 5 is used to reduce the number of non-loop edges of multiplicity at
1/2
least 5 and at most dkmax e. For a multigraph Q ∈ G0 , let
1/2

dkmax e

E − (Q) =

X

eD (Q).

D=5

Switchings of colour 5 are applied to multigraphs Q for which switchings of colours 1, . . . , 4
do not apply and such that E − (Q) > d3kmax M 1/2 e.
A switching of colour 5 is described by a sequence (v1 , w1 , v2 , w2 ) of distinct vertices such that
• the multiplicity of {v1 , w1 } in Q is D1 and the multiplicity of {v2 , w2 } in Q is D2 , where
1/2
D1 , D2 ∈ {5, 6, . . . , dkmax e}, and
• the multiplicity of {v1 , v2 } and {w1 , w2 } in Q is zero (these are non-edges).
This switching is also illustrated by Figure 4, but with different conditions on D1 , D2 as above.
Suppose that R can be produced from Q using a switching of colour 5. The number of ways that a switching of colour 5 can be performed in Q is bounded below by
2
2
4[E − (Q)]2 − O(kmax
E − (Q)) = 4E − (Q)2 (1 − o(1)) ≥ 30kmax
M,

and the number of ways to produce R using a switching of colour 5 is at most
2
kmax
M.
2
2
Hence we can let a5 (Q) = 30kmax
M and b5 (R) = kmax
M , leading to

1.
α(Q, R) = 30

11

3.6

Switchings of colour 6, 7, 8

A switching of colour 4 + j is used to reduce the number of edges of multiplicity j to at most dM 5/6 e, for j = 2, 3, 4. Switchings of colour 4 + j are applied to multigraphs Q for which switchings of colours 1, . . . , 3 + j do not apply and such that ej (Q) > dM 5/6 e.
Given such a multigraph Q, a switching of colour 4 + j is defined by a sequence
(v1 , w1 , v2 , w2 , . . . , vj , wj )
of distinct vertices such that
• (vr , wr ) is an edge of multiplicity j in Q for r = 1, . . . , j,
• every edge {vr , ws } with 1 ≤ r 6= s ≤ j has multiplicity 0 in Q (it is a non-edge).
The switching deletes these j edges of multiplicity j, and inserts a complete bipartite graph
Kj,j on {v1 , . . . , vj } ∪ {w1 , . . . , wj }, with all j 2 new edges simple (that is, multiplicity 1).
This operation is illustrated in the Figure 5 for the case j = 4.
j j
j j
Figure 5: A switching of colour 8

Suppose that the multigraph R can be obtained from Q using a switching of colour 4 + j, for j ∈ {2, 3, 4}. The number of ways in which a switching of colour 4 + j can be performed in Q is bounded below by
2
2j [ej (Q)]j − O(kmax ej (Q)j−1 ) ≥ 21 M 5j/6 ,
2j−2
while the number of switchings of colour 4 + j which produce R is at most kmax
M . Hence
1
5j/6
2j−2
we can define a4+j (Q) = 2 M
and b4+j (R) = kmax M for j ∈ {2, 3, 4}. Since j ≥ 2, this leads to
 2 
2j−2
2kmax
M
kmax
α(Q, R) =
=O
= o(1).
5j/6
M
M 2/3

12

Before describing more coloured switchings, we prove a useful fact.
Lemma 3.1. Suppose that Q ∈ G0 is such that no switching of colour 1 to 8 applies to Q.
Then e1 (Q) = ( 12 − o(1))M .
Proof. Since no switching of colour 1, 2 or 3 applies we have
X
D `D (Q) = O(kmax M 1/2 ) = O(M 5/6 ),
D≥1

and since no switching of colour 4–8 applies we know that
X

1/2
D eD (Q) ≤ 9dM 5/6 e + kmax E + (Q) + dkmax e E − (Q)

D≥2
3/2
= O(M 5/6 + kmax
M 1/2 )

= o(M ).
The result follows.

3.7

Switchings of colour 9

Switchings of colour 9 reduce the number of loops of multiplicity 2 or multiplicity at least 4, until this number is zero. They are applied to multigraphs Q for which the switchings of colours 1, . . . , 8 do not apply and such that L(Q) ≥ 1.
Let Q be such a multigraph. A switching of colour 9 in Q is defined by a sequence
(v0 , v1 , w1 , v2 , w2 ) of distinct vertices such that
• there is a loop at vertex v0 in Q with multiplicity D, where D = 2 or D ≥ 4,
• {v1 , w1 } and {v2 , w2 } are simple edges (of multiplicity 1),
• {v0 , v1 }, {v0 , v2 }, {v0 , w1 }, {v0 , w2 } are all non-edges in Q (with multiplicity zero).
The switching reduces the multiplicity of the loop at v0 to D − 2, removes the two simple edges {v1 , w1 } and {v2 , w2 } and inserts the four simple edges {v0 , v1 }, {v0 , v2 }, {v0 , w1 },
{v0 , w2 }, as shown in Figure 6.
Suppose that the multigraph R can be produced from Q by a switching of colour 9. The number of ways to perform a switching of colour 9 in Q is at least

2
L(Q) [2e1 (Q)]2 − O(kmax e1 (Q)) ≥ 12 L(Q)M 2 ,

13

D−2

D

Figure 6: A switching of colour 9

using Lemma 3.1, while the number of ways to produce R using a switching of colour 9 is at most M4 . (We ignore the presence of the loop at v0 in this upper bound, since no such loop exists when D = 2.)
Hence we can let a9 (Q) = 21 L(Q)M 2 and b9 (R) = M4 , leading to
 3 
2M4
k
α(Q, R) =
= O max
2
L(Q) M
M
since L(Q) ≥ 1.

3.8

Switchings of colour 10

Switchings of colour 10 reduce the number of loops of multiplicity 3, until this number is zero. They are applied to multigraphs Q such that switchings of colours 1, . . . , 9 do not apply and such that `3 (Q) ≥ 1.
Let Q be such a multigraph. A switching of colour 10 is defined by a sequence of distinct vertices (v0 , v1 , w1 , v2 , w2 , v3 , w3 ) such that
• there is a loop of multiplicity 3 at v0 in Q,
• there is a simple edge {vj , wj } in Q, for j = 1, 2, 3,
• the edges {v0 , vj } and {v0 , wj } all have multiplicity 0 in Q, for j = 1, 2, 3.
The switching removes the loop of multiplicity 3 and the simple edges {vj , wj } for j = 1, 2, 3, and adds the six simple edges {{v0 , vj }, {v0 , wj } | j = 1, 2, 3}, as shown in Figure 7.
Now let R be a multigraph which can be formed from Q by a switching of colour 10. The number of ways that a switching of colour 10 can be performed in Q is at least

2
`3 (Q) [2e1 (Q)]3 − O(kmax e1 (Q)2 ) ≥ 21 `3 (Q)M 3 ,

14

3

Figure 7: A switching of colour 10

using Lemma 3.1, and the number of ways that R can be produced using a switching of colour
10 is bounded above by M6 . Hence we can take a10 (Q) = 12 `3 (Q) M 3 and b10 (R) = M6 . This leads to
 5 
 3 
2 M6
kmax kmax
α(Q, R) =
=
O
=
o
.
`3 (Q) M 3
M2
M
We do not tackle single loops yet. Instead, the next two switchings reduce non-loop edges of high multiplicity down to zero.

3.9

Switchings of colour 11

Switchings of colour 11 reduce the number of non-loop edges with multiplicity 4 or multiplicity at least 7, until this number is zero. Switchings of colour 11 are applied to multigraphs
Q for which switchings of colours 1, . . . , 10 do not apply and E(Q) ≥ 1, where
E(Q) = e4 (Q) +

X

eD (Q).

D≥7

Let Q be such a multigraph. A switching of colour 11 in Q is defined by a sequence
(v0 , w0 , v1 , w1 , v2 , w2 , v3 , w3 )
of distinct vertices such that
• the edge {v0 , w0 } has multiplicity D in Q, where D = 4 or D ≥ 7,
• edges {vj , wj } are simple edges in Q (with multiplicity 1) for j = 1, 2, 3,
• the edges {v0 , vj } and {w0 , wj } are non-edges in Q for j = 1, 2, 3 (with multiplicity zero).

15

The switching reduces the multiplicity of {v0 , w0 } to D − 3, removes the edges {vj , wj } for j = 1, 2, 3 and adds the simple edges {v0 , vj } and {w0 , wj } for j = 1, 2, 3. This operation is illustrated in Figure 8.
D−3

D

Figure 8: A switching of colour 11

Suppose that the multigraph R can be obtained from Q by performing a switching of colour 11. The number of ways to perform a switching of colour 11 in Q is at least

2
2E(Q) [2e1 (Q)]3 − O(kmax e1 (Q)2 ) ≥ E(Q) M 3 , using Lemma 3.1, and the number of ways to produce R using a switching of colour 11 is at
3
3
most kmax
M4 . Hence we can let a11 (Q) = E(Q) M 3 and b11 (R) = kmax
M4 . This leads to
 6 
 3 
3
kmax
M4
kmax k
=O
= o max .
α(Q, R) =
3
2
E(Q)M
M
M

3.10

Switchings of colour 12

Switchings of colour 12 reduce the number of non-loop edges with multiplicity 5 or 6, until this number is zero. They are applied to multigraphs Q such that switchings of colours
1, . . . , 11 do not apply and e5 (Q) + e6 (Q) ≥ 1.
Let Q be such a multigraph. Then a switching of colour 12 is defined by a sequence of distinct vertices (v0 , w0 , v1 , w1 , v2 , w2 , v3 , w3 , v4 , w4 , v5 , w5 ) such that
• the edge {v0 , w0 } has multiplicity D in Q, where D ∈ {5, 6},
• each edge {vj , wj } is a simple edge in Q, with multiplicity 1, for j = 1, 2, 3, 4, 5,
• the edges {v0 , vj } and {w0 , wj } all have multiplicity 0 in Q for j = 1, 2, 3, 4, 5 (that is, they are non-edges).

16

The switching reduces the multiplicity of the edge {v0 , w0 } to D − 5, removes the edges
{vj , wj }, j = 1, 2, 3, 4, 5, and inserts the simple edges {v0 , vj }, {v0 , wj } for j = 1, 2, 3, 4, 5, as shown in Figure 9.
D−5

D

Figure 9: A switching of colour 12

Suppose that the multigraph R can be formed from Q by a switching of colour 12. The number of ways that a switching of colour 12 can be performed in Q is at least

2
2(e5 (Q) + e6 (Q)) [2e1 (Q)]5 − O(kmax e1 (Q)4 ) ≥ (e5 (Q) + e6 (Q)) M 5 , using Lemma 3.1, and the number of ways that R can be produced by a switching of colour
12 is at most M52 . Hence we can set a12 (Q) = (e5 (Q) + e6 (Q))M 5 and b12 (R) = M52 . This gives
 8 
 3 
kmax kmax
M52
=
O
=
o
.
α(Q, R) =
(e5 (Q) + e6 (Q))M 5
M3
M

3.11

Switchings of colour 13

Switchings of colour 13 are used to reduce the number of simple loops until this number is at most dN1 /2e. They are applied to multigraphs Q for which switchings of colours 1, . . . , 12
do not apply and `1 (Q) > dN1 /2e.
Let Q be such a multigraph. Then a switching of colour 13 is defined by a sequence of distinct vertices (v0 , v1 , v2 ) such that there is a simple loop on v0 in Q, the edge {v1 , v2 } is a simple edge in Q, and the edges {v0 , v1 }, {v0 , v2 } are both absent in Q (that is, they have multiplicity zero). The switching removes the simple loop at v0 and the simple edge {v1 , v2 }
and inserts the two simple edges {v0 , v1 }, {v0 , v2 }, as shown in Figure 10.
17

Figure 10: A switching of colour 13

Suppose that the multigraph R can be obtained from Q by performing a switching of colour 13. The number of ways that a switching of colour 13 can be performed in Q is at least

2
) ≥ 12 `1 (Q)M,
`1 (Q) 2e1 (Q) − O(kmax using Lemma 3.1, and the number of ways that a switching of colour 13 can produce R is at most M2 . Therefore we can define a13 (Q) = 12 `1 (Q)M and b13 (R) = M2 , leading to
α(Q, R) =

2 M2
4 M2
1
≤
≤
,
`1 (Q)M
N1 M
120

using the definition of N1 .

3.12

Switchings of colour 14

Switchings of colour 14 reduce the number of non-loop edges with multiplicity 2 until this number is at most dN2 /2e. This switching is applied to multigraphs Q such that switchings of colours 1, . . . , 13 do not apply and e2 (Q) > dN2 /2e.
Let Q be such a multigraph. A switching of colour 14 in Q is described by a sequence
(v0 , w0 , v1 , w1 , v2 , w2 ) of distinct vertices such that
• {v0 , w0 } is an edge of multiplicity 2 in Q,
• {v1 , w1 } and {v2 , w2 } are simple edges in Q (with multiplicity 1),
• none of the edges {v0 , vj } or {w0 , wj } are present in Q, for j = 1, 2 (these are all non-edges, with multiplicity zero).
The switching removes these 3 edges and replaces them with two copies of K1,2 , one on
{v0 , v1 , v2 } centred at v0 and the other on {w0 , w1 , w2 } centred at w0 . This operation is shown in Figure 11.
Suppose that the multigraph R can be produced from Q using a switching of colour 14.
The number of ways to perform a switching of colour 14 in Q is at least

2
2e2 (Q) [2e1 (Q)]2 − O(kmax e1 (Q)) ≥ e2 (Q)M 2 ,
18

2

Figure 11: A switching of colour 14

using Lemma 3.1, and the number of ways that R can be produced using a switching of colour 14 is at most M22 . Therefore we can take a14 (Q) = e2 (Q)M 2 and b14 (R) = M22 , leading to
M22
2M22
1
α(Q, R) =
<
≤
,
2
2
e2 (Q)M
N2 M
120
by the definition of N2 .

3.13

Switchings of colour 15

Switchings of colour 15 are used to reduce the number of non-loop edges with multiplicity 3
until this number is at most dN3 /2e. They are applied to multigraphs Q such that switchings of colours 1, . . . , 14 do not apply and e3 (Q) > dN3 /2e.
Let Q be such a multigraph. Then a switching of colour 15 is defined by a sequence of distinct vertices (v0 , w0 , v1 , w1 , v2 , w2 , v3 , w3 ) such that
• {v0 , w0 } has multiplicity 3 in Q,
• each of {vj , wj } is a simple edge in Q, for j = 1, 2, 3,
• the edges {v0 , vj } and {w0 , wj } are absent in Q for j = 1, 2, 3.
The switching removes the edges {vj , wj } for j = 0, 1, 2, 3 (setting the multiplicity of each to zero) and inserts the simple edges {v0 , vj }, {w0 , wj } for j = 1, 2, 3, as illustrated in Figure 8
for the case that D = 3.
Suppose that the multigraph R can be produced by performing a switching of colour 15
from Q. The number of ways to perform a switching of colour 15 in Q is at least

2
2e3 (Q) [2e1 (Q)]3 − O(kmax e1 (Q)2 ) ≥ e3 (Q)M 3 , using Lemma 3.1, while the number of ways that R could be produced using a switching of colour 15 is at most M32 . Therefore we can take a15 (Q) = e3 (Q)M 3 and b15 (R) = M32 ,
19

leading to
α(Q, R) =

M32
2 M32
1
,
≤
≤
3
3
e3 (Q)M
N3 M
120

by the definition of N3 .

3.14

Analysis of the switchings

We now explain how to apply Theorem 2.1 to analyse these switchings on G0 . (See the statement of Theorem 2.1 for the necessary notation.)
We now define a directed graph Γ with vertex set V (Γ ) = {vQ : Q ∈ G0 }, where vQ is associated with the set S(vQ ) = {Q} containing one object. These sets are certainly disjoint.
By a slight abuse of notation we will identify vQ and Q from now on, and write Q for both.
The edge set of Γ is defined as follows: there is an edge QR in Γ with colour c ∈ {1, . . . , 15}
if and only if R can be obtained from Q using a switching of colour c. Since a switching is used only where no switching with a lower-labelled colour applies, there is at most one edge from Q to R in Γ . Hence the endvertices of an edge uniquely determine the colour of the
1
edge. We take λc (v) = 15
for all c, v, and so for each edge QR in Γ we have
α̂(QR) =

α(QR)
= 15 α(QR).
λc(QR) (R)

Let Y, Z be as defined in (3.2), (3.3).
Lemma 3.2. With notation as established above, we have

3
G(k, J, J ∗ ) = 1 + O(kmax
/M ) |G0 − Y |.

1
Proof. It follows from the analysis of the previous sections that α(QR) ≤ 30
, and therefore
1
α̂(QR) ≤ 2 , for all edges QR in Γ . Moreover, we have provided at least one switching which can be performed from Q, for each graph Q in G0 − Z. Hence Y and Z satisfy the requirements of Theorem 2.1 and we can conclude that

|Y | ≤

α̂(Y, Z)
α̂(Y, Z)
|Z| ≤
|G0 |,
1 − α̂(Y, Y )
1 − α̂(Y, Y )

where
α̂(W, W 0 ) =

max

P ∈P(W,W 0 )

for all W, W 0 ⊆ G0 .
20

α̂(P )

Since P(Y, Y ) by definition has only non-trivial paths, and α̂(QR) ≤ 21 for all edges in Γ , we know that α̂(Y, Y ) ≤ 21 , and therefore
|Y | ≤ 2 α̂(Y, Z) |G0 |.
Now let P be a path in Γ from some Q ∈ Y to some element of Z, such that all internal vertices of P belong to G0 − (Y ∪ Z). Let QR be the first edge in P . Then QR cannot have colour in {1, . . . , 8}, since these switchings only produce graphs in Y . If QR is coloured with
3
3
/M ).
/M ), so α̂(P ) = O(kmax a colour in {9, 10, 11, 12} then α̂(QR) = O(kmax
The remaining possibility is that QR has colour 12+r for some r ∈ {1, 2, 3}, in which case
1
P must contain at least bNr /2c edges of colour 12 + r. Our analysis showed that α(e) ≤ 120
and hence that α̂(e) ≤ 18 , for all such edges e. By definition bNr /2c ≥ 12 (log M − 1) for r ∈ {1, 2, 3}. Therefore,
α̂(P ) ≤ 8−(log M −1)/2 = O(M −1 ),
3
which implies that α̂(Y, Z) = O(kmax
/M ). We conclude that


3
|G0 − Y | = 1 + O(kmax
/M ) |G0 |.
But G0 − Y ⊆ G(k, J, J ∗ ) ⊆ G0 , and hence

3
G(k, J, J ∗ ) = 1 + O(kmax
/M ) |G0 − Y |, completing the proof.
It remains to obtain an asymptotic expression for G0 −Y , which we do in the next section.

4

From pairings to multigraphs

In this section we work in the pairing model (also called configuration model ), which we now describe. This model is standard for working with random graphs of fixed degrees: see for example [11]. Consider a set of M points partitioned into cells c1 , . . . , cn , where cell ci contains ki points for i = 1, 2, . . . , n. Take a partition P (called a pairing) of the M points into M/2 pairs with each pair having the form {y, z} where y ∈ ci and z ∈ cj for some i, j.
The set of all such pairings, of which there are M !/(M/2)! 2M/2 , will be denoted by C(k).
A loop is a pair whose two points lie in the same cell, while a link is a pair involving two distinct cells. Two pairs are parallel if they involve the same cells. A parallel class is a maximal set of mutually parallel pairs. The multiplicity of a parallel class (and of the pairs
21

in the class) is the cardinality of the class. As important special cases, a simple pair is a parallel class of multiplicity one, a double pair is a parallel class of multiplicity two and a triple pair is a parallel class of multiplicity three.
Each pairing gives rise to a multigraph in G(k) by replacing each cell by a vertex, and letting the multiplicity of the edge {v, w} equal the multiplicity of the parallel class between the corresponding cells.
Let C`,d,t be the set of all pairings in C(k) with exactly ` simple loops, exactly d double pairs and exactly t triple pairs, but with no loops of multiplicity greater than one and no links of multiplicity greater than three. If G ∈ G0 −Y can be formed from a pairing P ∈ C`,d,t , then exactly n
Y
−(`+d) −t ki !
2
6
i=1

pairings in C(k) give rise to G. Now defining w(`, d, t) = 2`+d 6t |C`,d,t |, we can write
|G0 − Y | =

Y
n

ki !

−1 X
N1 X
N2 X
N3

w(`, d, t).

(4.1)

`=0 d=0 t=0

i=1

Hence it suffices to obtain an asymptotic expression for the above sum.
We will need the following two summation lemmas adapted from [8]:
Lemma 4.1 ([8, Corollary 4.3]). Let 0 ≤ A1 ≤ A2 and B1 ≤ B2 be real numbers. Suppose that there exist integers N , K with N ≥ 2 and 0 ≤ K ≤ N , and a real number c > 2e such that Ac < N − K + 1 and |BN | < 1 for all A ∈ [A1 , A2 ] and B ∈ [B1 , B2 ]. Further suppose that there are real numbers δi , for 1 ≤ i ≤ N , and γi ≥ 0, for 0 ≤ i ≤ K, such that
Pi
PK
1
j=1 |δj | ≤
j=0 γj [i]j < 5 for 1 ≤ i ≤ N .
Given A(1), . . . , A(N ) ∈ [A1 , A2 ] and B(1), . . . , B(N ) ∈ [B1 , B2 ], define n0 , n1 , . . . , nN by n0 = 1 and

1
ni = A(i) 1 − (i − 1)B(i) 1 + δi ) ni−1
i for 1 ≤ i ≤ N . Then
N
X
Σ1 ≤
ni ≤ Σ2 , i=0

22

where
K


X
1 2
Σ1 = exp A1 − 2 A1 B2 − 4
γj (3A1 )j − 41 (2e/c)N , j=0
K


X
j
1 3 2
1 2
γj (3A2 ) + 14 (2e/c)N .
Σ2 = exp A2 − 2 A2 B1 + 2 A2 B1 + 4
j=0

Lemma 4.2 ([8, Corollary 4.5]). Let N ≥ 2 be an integer and, for 1 ≤ i ≤ N , let real numbers A(i), C(i) be given such that A(i) ≥ 0 and A(i) − (i − 1)C(i) ≥ 0. Define A1 =
N
N
N
minN
i=1 A(i), A2 = maxi=1 A(i), C1 = mini=1 C(i) and C2 = maxi=1 C(i). Suppose that there exists a real number ĉ with 0 < ĉ < 13 such that max{A/N, |C|} ≤ ĉ for all A ∈ [A1 , A2 ],
C ∈ [C1 , C2 ]. Define n0 , . . . , nN by n0 = 1 and ni =


1
A(i) − (i − 1)C(i) ni−1
i

for 1 ≤ i ≤ N . Then
Σ1 ≤

N
X

ni ≤ Σ2 ,

i=0

where

Σ1 = exp A1 − 12 A1 C2 − (2eĉ)N ,

Σ2 = exp A2 − 21 A2 C1 + 12 A2 C12 + (2eĉ)N .
In the proofs of Lemmas 4.3–4.5, we will use several results which were proved in [17]
(specifically, Lemmas 4.1–4.4 of that paper and some details of their proofs). That paper uses values of N1 , N2 , N3 that differ from ours, but only by bounded factors, and examination of the proofs in [17] shows that the results we wish to apply remain valid when our values of N1 , N2 , N3 are used.
First we perform a summation over the number of edges of multiplicity three.
Lemma 4.3. Uniformly for 0 ≤ d ≤ N2 and 0 ≤ ` ≤ N1 , we have
N3
X



M32
3
w(`, d, t) = w(`, d, 0) exp
+ O kmax /M .
2M 3
t=0


Proof. We will apply the proof of [17, Lemma 4.1].
Let t0 be the first value of t ≤ N3 for which C`,d,t = ∅, or t0 = N3 + 1 if there is no such value. In [17, Lemma 4.1], a switching is described that converts any pairing in C`,d,t to at
23

least one in C`,d,t−1 , for 1 ≤ t ≤ N3 , so we know that w(`, d, t) = 0 for t0 ≤ t ≤ N3 . In particular, the present lemma is true when w(`, d, 0) = 0, so we assume that t0 ≥ 1.
Noting that
6 |C`,d,t |
w(`, d, t)
=
w(`, d, t − 1)
|C`,d,t−1 |
when the denominators are nonzero, the calculation in [17, Lemma 4.1] shows that there is some uniformly bounded function αt = αt (`, d) such that

1 w(`, d, t − 1)
w(`, d, t)
=
A(t) − (t − 1)C(t)
w(`, d, 0)
t w(`, d, 0)

(4.2)

for 1 ≤ t ≤ N3 , where
2
2
M32 − αt kmax
(kmax
+ ` + d)M3
,
2M 3
for 1 ≤ t < t0 and A(t) = C(t) = 0 for t ≥ t0 .

A(t) =

C(t) =

2
αt kmax
M3
2M 3

Now we can apply Lemma 4.2. It is clear that A(t) − (t − 1)C(t) ≥ 0 by (4.2). If αt ≥ 0
then A(t) ≥ A(t) − (t − 1)C(t) ≥ 0, while if αt < 0 then the definition of A(t) makes it evidently nonnegative. Now define A1 , A2 , C1 , C2 by taking the minimum and maximum of
1
. Since
A(t) and C(t) over 1 ≤ t ≤ N3 . Let A ∈ [A1 , A2 ] and C ∈ [C1 , C2 ], and set ĉ = 80
3
2
A = M3 /2M + o(1) and C = o(1), we have that max{A/N3 , |C|} < ĉ for M sufficiently large, by the definition of N3 .
Therefore Lemma 4.2 applies, and gives an upper bound

 2
N3
X


w(`, d, t)
M3
4
2
2
N3
≤ exp
+
O
k
(k
+
`
+
d)/M
+
O
(e/40)
.
max max
3
w(`, d,
0)
2M
t=0
2
Since ` + d ≤ N1 + N2 = O(kmax
+ log M ) and (e/40)N3 ≤ (e/40)log M ≤ M −2 ,
 2

N
3
X

M3
w(`, d, t)
3
≤ exp
+ O kmax /M .
3
w(`, d,
0)
2M
t=0

In the case that t0 = N3 + 1, the lower bound given by Lemma 4.2 is the same within the stated error term, so we are done.
This leaves the case 1 ≤ t0 ≤ N3 . By the counts of the second switching in the proof
2
2
of [17, Lemma 4.1], |C`,d,t | = 0 is only possible if M3 = O(kmax
(kmax
+ ` + d + t)). If this happens for t ≤ N3 we have
2
2
2
2
M3 = O(kmax
(kmax
+ N1 + N2 + N3 )) = O(kmax
(kmax
+ log M )).
3
However, this implies that M32 /M 3 = O(kmax
/M ) so the upper bound matches the trivial lower bound 1 within the error term. This completes the proof.

24

Next we perform a summation over the number of simple loops.
Lemma 4.4. Uniformly for 0 ≤ d ≤ N2 , we have



N
1
3
X
kmax d kmax
M2
+O
+
.
w(`, d, 0) = w(0, d, 0) exp
M
M
M
`=0
Proof. Let `0 be the first value of ` ≤ N1 for which C`,d,0 = ∅, or `0 = N1 + 1 if there is no such value. In the proof of [17, Lemma 4.2], a switching is described that converts any pairing in C`,d,0 to at least one in C`−1,d,0 , for 1 ≤ ` ≤ N1 , so we know that w(`, d, 0) = 0 for
`0 ≤ ` ≤ N1 . In particular, the present lemma is true when w(0, d, 0) = 0, so we assume that
`0 ≥ 1.
Noting that
2 |C`,d,0 |
w(`, d, 0)
=
w(` − 1, d, 0)
|C`−1,d,0 |
when the denominators are nonzero, the calculation in [17, Lemma 4.2] shows that there is some uniformly bounded function β` = β` (d) such that

w(`, d, 0)
1 w(` − 1, d, 0)
=
A(`) − (` − 1)C(`)
w(0, d, 0)
` w(0, d, 0)
for 1 ≤ t ≤ N1 , where
A(`) =

3
+ kmax d)
M2 − β` (kmax
,
M

C(`) =

2
β` kmax
,
M

for 1 ≤ ` < `0 and A(`) = C(`) = 0 for ` ≥ `0 .
1
We can now complete the proof using ĉ = 80
and following the argument used in the previous lemma. The treatment of the lower bound when `0 ≤ N1 needs some additional care. From the analysis of the second switching used in [17, Lemma 4.2], `0 ≤ N1 can only
2
happen if M2 = O(kmax d + kmax
`0 ). For `0 = 1, the trivial lower bound of 1 matches the upper bound within the stated error terms. If 2 ≤ `0 ≤ N1 then the first two terms of the summation give the lower bound



3
M2
kmax d kmax w(0, d, 0)(1 + A(1)) = w(0, d, 0) exp
+O
+
M
M
M

which matches the upper bound within the stated error terms. In either case, the proof is complete.
Next we perform a summation over the number of edges of multiplicity two. The exponential factor in the summand corresponds to the error term from Lemma 4.4 which depends on d.
25

Lemma 4.5. For any constant ρ have


 2

N2
X

ρkmax d
M2
M32
3
w(0, d, 0) exp
= w(0, 0, 0) exp
−
+ O kmax /M .
2
3
M
2M
2M
d=0
Proof. Let d0 be the first value of d ≤ N2 for which C0,d,0 = ∅, or d0 = N2 + 1 if no such value of d exists. As in the previous two lemmas, the switchings described in [17] (see also [16,
Lemma 4]) show that w(0, d, 0) = 0 for d0 ≤ d ≤ N2 . They also show that d0 ≤ N2 is only
3
+ kmax d). In particular, the lemma is true if w(0, 0, 0) = 0, so we possible if M2 = O(kmax
0
assume that d ≥ 1.
We divide the proof into two cases, following the division used in [17, Lemmas 4.3–4.4].
For 0 ≤ d ≤ N2 , define


ρkmax d
.
md = w(0, d, 0) exp
M
First suppose that M2 ≤ M . From [17, Lemma 4.3] we know that for 1 ≤ d < d0 ,


2
kmax (kmax
+ d)M2
M22
md
2 exp(ρkmax /M ) |C0,d,0 |
=
+O
=
.
md−1
|C0,d−1,0 |
2dM 2
dM 2
The current lemma follows from this, arguing as in the proofs of the previous two lemmas.
(Note that the term M32 /2M 3 in the answer is absorbed into the error term, by the assump3
tion that M2 ≤ M .) In the case that d0 ≤ N2 , the condition M2 = O(kmax
+ kmax d) implies that 1 is a sufficient lower bound.
3
Now suppose that M2 > M . In this case M2 = O(kmax
+kmax d) is not possible for d ≤ N2 ,
0
so d = N2 + 1 and the series contains only positive terms. By [17, Lemma 4.4] we have for
1 ≤ d ≤ N2 ,

A(d)
md = md−1
1 − (d − 1)B(d) (1 + δd ), d
where

2M22 M3
M32
M24
M22
3
+
−
−
+ O(kmax
/M ),
2M 2
M4
2M 3 M 5
8
16M3
B(d) = B = − +
,
M
M22

δd = O (d − 1)/M2 uniformly for 1 ≤ d ≤ N2 .
A(d) =

(Note that A(d) exp(ρkmax /M ) equals A(d) within the precision afforded by the error term,
3
since kmax A(d)/M = O(kmax M22 /M 3 ) = O(kmax
/M ).)
P
Now we will apply Lemma 4.1 to d md . Let A1 = mind A(d) and A2 = maxd A(d), with the minimum and maximum taken over 1 ≤ d ≤ N2 , and let B1 = B2 = B. Define c = 80
26

and K = 2. Then the conditions of Lemma 4.1 apply with γ0 = γ1 = 0 and some value of γ2
which satisfies γ2 = O(1/M2 ). Application of that lemma now gives the desired result.
Recall the definition of y1 , x2 , x3 ∈ {0, 1} given just before the statement of Theorem 1.1.
By combining the last three summations we obtain the following.
3
= o(M ), we have
Lemma 4.6. As M → ∞ and kmax xX
1 N1 x
2 N2 y
3 N3
X
X
d=0

w(`, d, t)

t=0

`=0




M2
M22
M32
3
= w(0, 0, 0) exp y1
+ x2
+ (x3 − x2 )
+ O kmax /M .
M
2M 2
2M 3
Proof. From Lemmas 4.3 and 4.4, we have y1 N1 x3 N3




3
M2
M32
kmax d kmax w(`, d, t) = w(0, d, 0) exp y1
+ x3
+O
+
3
M
2M
M
M
t=0

X X
`=0

(4.3)

uniformly over d.
If x2 = 0, we are finished. If x2 = 1, choose two constants ρ1 , ρ2 such that the actual value of the error term O(kmax d/M ) in (4.3) lies in [ρ1 kmax d/M, ρ2 kmax d/M ] for all d ∈ {1, . . . , N2 }.
Applying Lemma 4.5 with ρ ∈ {ρ1 , ρ2 } and noting that the result does not depend on ρ within the precision given by the error term, we are done.
Finally we can prove our main result.
Proof of Theorem 1.1. From Lemma 3.2 and Lemma 4.6 together with (4.1), we obtain

3
G(k, J, J ∗ ) = 1 + O(kmax
/M ) |G0 − Y |
 x2 N2 y1 N2 x3 N3
3
X X X
1 + O kmax
/M
=
w(`, d, t)
k1 ! · · · kn !
t=0
 d=0 `=0


M2
M22
M32
w(0, 0, 0)
3
exp y1
+ x2
+ (x3 − x2 )
+ O kmax /M .
=
k1 ! · · · kn !
M
2M 2
2M 3
Now w(0, 0, 0) = |C0,0,0 |, and it follows from [17, Lemma 5.1] that


M!
M2
M22
M22 M3
M24
M32
3
|C0,0,0 | =
exp −
−
+
+
+ O(kmax /M ) .
−
(M/2)! 2M/2
2M
4M 2
2M 4
4M 5 6M 3
Combining these two expressions completes the proof.

27

5

Comparison to a naı̈ve model

Let p ∈ (0, 1) be a probability which we will define later. Abusing notation slightly, we define the functions
X
X
J(z) =
pj z j , J ∗ (z) =
pj z j j∈J ∗

j∈J

and the probability generating functions f (z) =

J(z)
,
J(1)

g(z) =

J ∗ (z)
.
J ∗ (1)

Consider a random symmetric nonnegative integer matrix A = (aij ) which is created as follows:
• All entries on and above the diagonal are independent;
• For i = 1, . . . , n, let aii be a randomly chosen element of J ∗ , with
Pr(aii = b) = pb /J ∗ (1) for all b ∈ J ∗ ;
• For 1 ≤ i < j ≤ n let aij be a randomly chosen element of J, with
Pr(aij = b) = pb /J(1) for all b ∈ J;
• Finally, let aji = aij for 1 ≤ i < j ≤ n.
We write Pr(·) to mean probabilities generated by the above procedure. If A0 is a fixed matrix which corresponds to an element of G(k, J, J ∗ ) then the probability that A0 is produced by the above procedure is pM/2
Pr(A0 ) =
.
(5.1)
n
J(1)( 2 ) J ∗ (1)n
This follows as the probability of A0 depends only on the sum of the diagonal and abovediagonal entries (that is, on the number of edges of the corresponding multigraph).
For i = 1, . . . , n, let Ei denote the event that the sum of row i equals ki , recalling that diagonal entries are weighted by a factor of 2 as in (1.1). Now
G(k, J, J ∗ ) =

Pr(E1 ∧ E2 ∧ · · · ∧ En )
Pr(A0 )

since Pr(·) is uniform on (the set of matrices corresponding to) G(k, J, J ∗ ). By (incorrectly)
assuming that the events E1 , . . . , En are independent, we obtain the following naı̈ve estimate

28

of G(k, J, J ∗ ), using (5.1):
Qn

∗

Gp (k, J, J ) =
=

i=1 Pr(Ei )

Pr(A0 )
n n
J(1)( 2 ) J ∗ (1)n Y
pM/2
n

= p−M/2 J(1)−( 2 )

[z ki ] f (z)n−1 g(z 2 )

i=1
n
Y

[z ki ] J(z)n−1 J ∗ (z 2 ).

(5.2)

i=1

Let k = M/n denote the target average row sum. The value p0 of p which makes the expected row sum equal to k satisfies p0 =

k (1 − 2x2 )k 2
+
+ O(k/n2 ).
2
n n

(5.3)

We write Gnaive (k, J, J ∗ ) for Gp0 (k, J, J ∗ ) from now on. (As we shall see, the exact value of the O(k/n2 ) term does not affect Theorem 5.1 below, within the stated error bound, even though some of the intermediate formulae we give in the proof are affected.)
We now compare the expression given in Theorem 1.1 with the naı̈ve estimate Gnaive (k, J, J ∗ ).
For future applications, it will be convenient to express the result in terms of the scaled central moments µ2 , µ3 defined by n

1 X
(ki − k)r
µr =
M i=1
for r = 2, 3.
Theorem 5.1.

√

∗
G(k,J, J ) = 2 Gnaive (k, J, J ) exp 14 (1 − µ2 ) 1 + 2x2 + µ2 (1 − 2x2 )
∗

6µ2 µ3 (x3 − x2 ) − µ32 3µ22 (µ22 − 2µ3 ) + 2µ23 (3x3 − 3x2 + 1)
+
2n
 12M
µ22 M
3
+
(9x3 − 9x2 − 1) + O(kmax
/M ) .
2
2n
+

(5.4)

Proof. Suppose that k (1 − 2x2 )k 2 ck
+
+ 2, n
n2
n where c = c(n) = O(1). By direct computation we find that
 M/2


k k3
ck
M/2
2
3
1
exp 2 k (1 − 2x2 ) −
+
+ O(kmax /M )
p
=
n
4n
2
p=

29

(5.5)

and
 

n n
(1 − 2x2 )p2 n2 (1 − 3x2 + 3x3 )p3 n2
3
)
(
2
p−
J(1) = exp
+
+ O(kmax /M )
2
4
6


ck k 3 (2 + 3x2 − 3x3 )
3
1
1
= exp 2 M − 4 k(2x2 k + 2 − k) +
−
+ O(kmax /M ) . (5.6)
2
6n
To calculate the product in (5.2) we consider two cases, depending on the value of x2 .
First assume that x2 = 0 (that is, the value 2 is not permitted off the diagonal). Then
J(z)n−1 J ∗ (z 2 ) = (1 + pz)n−1 H0 (z), where
H0 (z) =

i i n−1 
i≥3 xi p z

P


1+

1 + pz

1+

X

i 2i

yi p z



.

i≥1

Consequently, for any integer r with 0 ≤ r ≤ kmax we have

r 
X
n − 1 r−j j r
n−1 ∗ 2
[z ] J(z) J (z ) =
p [z ]H0 (z)
r−j j=0








n−1 r n−1
n−1
n−1 r r−1
r
=
p +
y1 p
+
x3 (n − 1)p +
p ∆0 , r
r−2
r−3
r where
∆0 =


−1
r 
X
n−1 n−1
r−j

j=4

r

(5.7)

p−j [z j ]H0 (z).

Now define
H0+ (z) =

P


1+

i i n−1 
i≥3 p z

1 − pz

1+

X

i 2i

pz




= 1+

i≥1

p3 z 3
(1 − pz)2

n−1

(1 − pz 2 )−1 .

Notice that the coefficients of H0+ (z), when expanded as a Taylor series in z, are nonnegative
 n−1−1
and dominate those

<!-- PDF text truncated by scrapem max_pdf_chars. -->

## Notes

- 自動収集された未処理ノート。正式ノート化する前に内容と出典を確認する。
