---
source: "https://arxiv.org/abs/1208.3637v3"
title: "Constructing spoke subfactors using the jellyfish algorithm"
author: "Kim Morrison, David Penneys"
year: "2012"
publication: "arXiv preprint / math.OA"
download: "https://arxiv.org/pdf/1208.3637v3"
pdf: "https://arxiv.org/pdf/1208.3637v3"
captured_at: "2026-12-03T06:51:32Z"
updated_at: "2026-12-03T06:51:32Z"
capture_tool: "scrapem"
source_name: "arxiv"
keyword: "ニーチェ"
query: "Nietzsche Thus Spoke Zarathustra"
tags:
  - "近代哲学"
  - "実存主義"
  - "ニヒリズム"
status: raw
---

# Constructing spoke subfactors using the jellyfish algorithm

- 著者: Kim Morrison, David Penneys
- 年: 2012
- 掲載情報: arXiv preprint / math.OA
- 情報源: [arxiv](https://arxiv.org/abs/1208.3637v3)
- ダウンロード: https://arxiv.org/pdf/1208.3637v3
- PDF: https://arxiv.org/pdf/1208.3637v3

## Obsidian Links

- 研究動向: [[ニーチェ-現代研究動向]]
- キーワード: [[ニーチェ]]
- 関連分野: [[近代哲学]]
- 関連分野: [[実存主義]]
- 関連分野: [[ニヒリズム]]
- 関連タグ: #近代哲学 #実存主義 #ニヒリズム

## Abstract

Using Jones' quadratic tangles formulas, we automate the construction of the 4442, 3333, 3311, and 2221 spoke subfactors by finding sets of 1-strand jellyfish generators. The 4442 spoke subfactor is new, and the 3333, 3311, and 2221 spoke subfactors were previously known.

## PDF Text

CONSTRUCTING SPOKE SUBFACTORS USING THE
JELLYFISH ALGORITHM

arXiv:1208.3637v3 [math.OA] 2 Dec 2026

KIM MORRISON AND DAVID PENNEYS

Abstract. Using Jones’ quadratic tangles formulas, we automate the construction of the 4442, 3333, 3311, and 2221 spoke subfactors by finding sets of 1-strand jellyfish generators. The 4442 spoke subfactor is new, and the
3333, 3311, and 2221 spoke subfactors were previously known.

1. Introduction
In this paper, we construct a number of subfactors by giving explicit generators and relations for the corresponding planar algebras. In particular, we use Jones’ analysis of quadratic tangles to systematically derive ‘jellyfish relations’, which are straightforward to analyze. We construct one new subfactor as well as three previously known subfactors. The main result of the paper is:
√
Theorem 1.1. There is a ‘4442’ subfactor at index 3 + 5 with principal graphs


,
.
At this point, there are very strong number theoretic and combinatorial constraints on the possible principal graphs of subfactors. Indeed, when we find a graph that satisfies all these constraints, we reasonably suspect that there are actually subfactors with that principal graph. Nevertheless, the final step of actually constructing such subfactors remains very difficult.
It is known that every subfactor planar algebra embeds in the graph planar algebra of its principal graph [JP11, MW]. Thus, a standard approach to constructing a planar algebra is to identify some candidate elements in the appropriate graph planar algebra, then prove that the subalgebra they generate is a subfactor planar algebra with the desired principal graph. In many cases, it is not that difficult to obtain the candidate elements, for example, by solving certain polynomial equations in the graph planar algebra, or finding flat elements in the graph planar algebra with respect to some connection.
Note that the existence of flat elements does not imply the connection itself is flat; the flat elements could generate a subfactor planar algebra with different principal graphs.
Thus, given some candidate generators, the challenge is to show that these elements generate the desired planar algebra. An initial difficult step is to show that they generate an evaluable planar algebra; that is, every closed diagram is a multiple of the empty diagram (equivalently, the zero box space is 1-dimensional). Of course, if we obtained our elements as flat elements with respect to a connection, this step is automatic. Once we have established
1

2

KIM MORRISON AND DAVID PENNEYS

the planar algebra is evaluable, we have some subfactor planar algebra. We need to identify its combinatorial invariants. Often, the analysis of some small projections in the subalgebra and some combinatorial arguments suffice to determine the principal graph.
In [BMPS12], Bigelow-Morrison-Peters-Snyder constructed the extended Haagerup planar algebra, which had long been expected to exist, with principal graphs


,
.
The essential insight was the jellyfish algorithm, introduced therein, which provides a powerful framework for proving a planar algebra is evaluable and has the desired supertransitivity (the length of the initial arm of the principal graph).
Suppose we have a set of elements in a planar algebra, each a lowest weight rotational eigenvector, which we are thinking of as generators. A ‘jellyfish relation’ is an identity in which the left hand side is simply a single generator with some number of strands between it and the starred point on the boundary, and the right hand side is some linear combination, in every term of which every generator is adjacent to the starred point on the boundary. In [BMPS12], there were two jellyfish relations (here n = 4 corresponds to the Haagerup planar algebra, and n = 8 corresponds to the extended Haagerup planar algebra):
Š
⋆ 2n
⋆

f

(2n+2)

S
⋆ 2n
⋆

f (2n+4)

⋆
S
p
[n][n + 2]
=
[n + 1] ⋆

=

[2][2n + 4]
[n + 1][n + 2] ⋆

⋆
S

n−1

n+1

n+1

f

(2n+2)

⋆
S

n−1

n+1

⋆
S

n−1
2

⋆
S
n+1

f (2n+4)

These are actually box jellyfish relations; it is easy enough to see that by expanding out the Jones-Wenzl idempotent on the left hand side in terms of
Temperley-Lieb diagrams, and moving all non-identity terms to the right, that these relations become jellyfish relations as described above. See Subsection
2.5 for more details.
In a k-strand jellyfish relation, the left hand side has k strands above the generator. Above, we have a one-strand jellyfish relation for Š, the Fourier transform, and a two-strand jellyfish relation for S.
A complete set of jellyfish relations is one such that by repeated application, we can rewrite any diagram as a linear combination of diagrams in which every generator is adjacent to the ‘outside’ starred region. We picturesquely refer to this process as ‘the jellyfish algorithm’: we gradually float all the jellyfish to the surface of the ocean, possibly creating new jellyfish along the way. The pair of relations above is a complete set: the one-strand relation removes all the

CONSTRUCTING SPOKE SUBFACTORS USING THE JELLYFISH ALGORITHM

3

instances of Š, then the two-strand relation allows us to float all the instances of S to the surface.
It is typically easy to see that any closed diagram with all generators adjacent to the boundary is evaluable by iteratively finding an adjacent pair of generators which are connected by sufficiently many strands. The entire jellyfish algorithm is somewhat unusual amongst algorithms for simplifying a planar diagram; at intermediate steps, it requires making the diagram much more complicated.
In this paper, we present a systematic approach to identifying jellyfish relations using Jones’ paper analyzing quadratic tangles [Jon03]. In particular, we show how to find all 1-strand jellyfish relations for which the right hand side involves at most two generators in each term. We find that for quite a number of potential principal graphs, the jellyfish relations obtained in this way constitute a complete set. This assures us that we have constructed some subfactor planar algebra, and a little separate work in each case identifies the principal graph as the intended graph.
It is worth noting, however, that this approach is far from uniformly successful! In [BMPS12], the authors needed 2-strand jellyfish relations. Indeed, a result of Bigelow and Penneys [BP12] shows that having a complete set of 1-strand jellyfish relations implies that both the principal and dual principal graphs are spoke graphs. Thus by the triple point obstruction
[Haa94, MPPS12], any subfactor with principal graphs beginning with a triple point cannot have a complete set of 1-strand jellyfish relations. We anticipate the results of [BP12] giving strong constraints on subfactors whose principal graphs are not both spokes.
Even with these limitations, we do have a number of interesting examples.
We give a jellyfish presentation of the new 4442 subfactor along with the 3311
subfactor [GdlHJ89], the 2221 subfactor constructed in [Izu01] (reproducing all the work of Han’s thesis [Han10], in an entirely automated fashion!), and one of the 3333 subfactors previously constructed by Izumi in unpublished work. These graphs appear in Figure 1.
,

,

.

Figure 1. The principal graphs of the four subfactors we construct in this paper. In each case, the dual principal graph is the same as the principal graph.
Immediately after hearing about our construction of a 4442 subfactor, Izumi noticed that a 4442 subfactor can be constructed using a Z/3Z quotient of the
3333 subfactor. This will appear in one of his forthcoming papers. Conversely, we constructed the 3333 subfactor only after hearing Izumi’s construction.
In addition to giving a generators and jellyfish relations presentation of each of these four subfactor planar algebras, we show that the 4442, 3333, and 2221 subfactors are each self-dual, and moreover symmetrically self-dual.
This essentially means that one can ignore the shading in the planar algebras,

4

KIM MORRISON AND DAVID PENNEYS

and thus there exist fusion categories with the same principal graphs. We will investigate this further in a future paper [MPP12].
Acknowledgements. The authors would like to thank Vaughan Jones and
Masaki Izumi for many helpful conversations. We appreciated the referee’s careful reading of the manuscript and many helpful criticisms. Both authors were supported by DOD-DARPA grants HR0011-11-1-0001 and HR0011-121-0009. Kim Morrison was at the Miller Institute for Basic Research and the
Australian National University while writing this paper, and in part supported by the ARC DECRA grant DE120100232. David Penneys was also supported by NSF grant DMS-0856316.
1.1. The FusionAtlas. This paper relies on some substantial calculations.
In particular, our efforts to find the generators in the various graph planar algebras made use of a variety of techniques, some ad-hoc, some approximate, and some computationally expensive. This paper essentially does not address that work. Instead, we merely present the discovered generators and verify some relatively easy facts about them. In particular, the proofs presented in this paper rely on the computer in a much weaker sense. We need to calculate certain numbers of the form Tr(ST R), where S, T , and R are rather large martrices, and the computer does this for us. We also entered all the formulas derived in this paper into Mathematica, and had the computer automatically evaluate the various quantities which appear in our derivation of jellyfish relations. As a reader may be interested in seeing these programs, we include a brief instruction on finding and running these programs.
The arXiv sources of this article contain in the code subdirectory a number of files, including:
• Generators.nb, which reconstructs the generators from our terse descriptions of them in Appendix A.
• QuadraticTangles.nb, which calculates the requisite moments of these generators, and performs the linear algebra necessary to derive the jellyfish relations.
• GenerateLaTeX.nb, which typesets each subsection of Section 4 for each planar algebra, and many mathematical expressions in Appendices
A and B.
The Mathematica notebook Generators.nb can be run by itself. The final cells of that notebook write the full generators to the disk; this must be done before running QuadraticTangles.nb. The QuadraticTangles.nb notebook relies on the FusionAtlas, a substantial body of code the authors have developed along with Emily Peters, Noah Snyder and James Tener to perform calculations with subfactors and fusion categories. To obtain a local copy, you first need to ensure that you have Mercurial, the distributed version control system, installed on your machine. With that, the command hg clone https://bitbucket.org/fusionatlas/fusionatlas will create a local directory called fusionatlas containing the latest version.
In the QuadraticTangles.nb notebook, you will then need to adjust the paths appearing in the first input cell to ensure that your local copy is included. After

CONSTRUCTING SPOKE SUBFACTORS USING THE JELLYFISH ALGORITHM

5

that, running the entire notebook reproduces all the calculations described below.
We invite any interested readers to contact us with questions or queries about the use of these notebooks or the FusionAtlas package.
2. Background
2.1. Graph planar algebra embedding. A finite depth subfactor planar algebra embeds in the graph planar algebra of its principal graph [JP11, MW].
We begin by assuming that the desired planar algebra is n − 1 supertransitive, so Pk,+ = T Lk,+ for k = 0, . . . , n − 1 and is generated by the orthogonal complement Pn,+ ⊖ T Ln,+ of the Temperley-Lieb algebra in the n-box space.
If this orthogonal complement has dimension k, we say that the planar algebra is n−1 supertransitive of excess k. The excess can be read off from the principal graph; it’s the sum of the squares of the multiplicities of the edges immediately beyond the branch point, minus one (or simply two less than the valence of the branch point, in the simply laced case).
To construct the subfactor planar algebras in these papers, we first find a connection on the desired pair of principal graphs (Γ, Γ′ ). We do so by first computing a numerical approximation to high precision, then guessing the exact solution using Mathematica’s RootApproximant function, and finally verifying using exact arithmetic in a number field that the candidate exact solution satisfies the necessary equations. As we use this numerical method, we cannot say with certainty how many connections exist on these graphs.
However, Izumi has determined all such connections, and we believe our list of possible connections coincides with his. As the main goal of this paper is to construct the new 4442 subfactor by the development of methods for deriving jellyfish relations, rather than proving uniqueness, we restrict our attention to a single connection.
Using this connection, it is possible to discover the rotational eigenvalues of the desired
P generators via [IJMS11, Theorem 1.7]; in a certain gauge, tr(U U t ) = 2 + ω, where U is the ‘branch matrix’ of connection entries going through the branch point, and the sum is over the k rotational eigenvalues ω, with multiplicity, of the lowest weight vectors in the n-box space. We then compute the equations for flatness and find k flat n-boxes with respect to the connection. (Note that these flat elements are not necessarily self-adjoint as in [Jon03].)
However, merely having flat elements for a connection does not imply that the connection itself is flat. The planar algebra generated by the flat n-boxes is necessarily evaluable, and indeed a subfactor planar algebra, which we denote by P•Γ . Thus we have constructed some subfactor by [Ocn88, EK98, Jon11,
MW]. This subfactor, however, need not have the principal graphs we started with; indeed, it could have smaller supertransitivity. Determining even the supertransitivity of the principal graph of the subfactor planar algebra generated by the flat n-boxes requires some knowledge of the skein theory of the planar algebra, which is of comparable difficulty with directly computing jellyfish relations. In fact, by Lemma 5.1, having jellyfish relations ensures the

6

KIM MORRISON AND DAVID PENNEYS

supertransitivity is correct. One could attempt to verify the connection itself is flat, which would also ensure the supertransitivity is correct, but this is extremely computationally expensive. The point of this paper is to avoid this work using planar algebras and the jellyfish algorithm.
Hence, we still need to analyze the subfactor planar algebra P•Γ . In the analysis which follows, we never rely on the fact that we obtained these elements as flat elements with respect to some connection. In particular, nothing that follows relies on the correctness of the method described above for guessing the generators!
First, we need to calculate the principal graphs of P•Γ (which we are hoping are the graphs we started with, (Γ, Γ′ )). Second, we would like to know how to evaluate closed diagrams in the generators.
For the spoke graphs we consider in this paper, Γ and Γ′ always coincide, and are drawn from the set {4442, 3333, 3311, 2221} (see Figure 1), where the numbers refer to the length of the spokes emanating from the central vertex.
By [BP12], if such subfactor planar algebras were to exist with the desired principal graphs, they would have 1-strand jellyfish generators at depth n. We use Jones’ quadratic tangles techniques [Jon03] to find these 1-strand jellyfish relations in P•Γ . We then use the generators to determine that P•Γ has the correct principal graph.
2.2. Quadratic tangles. In [Jon03], Jones uses quadratic tangles techniques to prove a number of formulas about planar generators in a subfactor planar algebra. In fact, many of the formulas there hold in more generality.
Notation 2.1. Recall that the Fourier transform F is given by
⋆ ⋆
F=

.
···

For a rotational eigenvector S ∈ Pn,± corresponding to an eigenvalue ωS = σS2 , we define another rotational eigenvector Š ∈ Pn,∓ by Š = σS−1 F(S). Note that
F(Š) = σS S, so Šˇ = S.
Definition 2.2. Suppose P• is a not necessarily evaluable ∗-planar algebra, i.e., we don’t know if dim(Pn,± ) < ∞ or if dim(P0,± ) = 1. We call P• unitary if for all n ≥ 0, the P0,± -valued sesquilinear form on Pn,± given by ⟨x, y⟩ =
Tr(y ∗ x) is positive definite (in the operator-valued sense).
Definition 2.3. Suppose P• is a unitary, spherical, shaded planar algebra with modulus δ > 2 which is not necessarily evaluable. A finite set B ⊂ Pn,+
is called a set of generators if the elements of B are linearly independent, self-adjoint, low-weight eigenvectors for the rotation, i.e, for all S ∈ B,
• S = S ∗,
• S is uncappable, and
• ρ(S) = ωS S for some n-th root of unity ωS .

CONSTRUCTING SPOKE SUBFACTORS USING THE JELLYFISH ALGORITHM

7


Given a set of generators B, we get a set of dual generators B̌ = Š S ∈ B .
We say a set of generators B has scalar moments if Tr(R), Tr(RS), Tr(RST )
and Tr(Ř), Tr(ŘŠ), Tr(ŘŠ Ť ) are scalar multiples of the empty diagram in P0,+
and P0,− respectively for each R, S, T ∈ B.
If a set of generators B has scalar moments, we say it is orthonormal if for all S, T ∈ B, ⟨S, T ⟩ = Tr(ST ) = δS,T .
Notation 2.4. Since δ > 2, given a generator R ∈ B, the annular tangles
⋆
⋆
Ř
···
∪0 (R)

⋆
,

⋆
R
···

∪1 (R)

⋆
,

⋆
Ř
···
∪2 (R)

, ⋆

⋆
R
···

,...

∪3 (R)

are a basis for An+1 (R), the annular consequences of R inside Pn+1,+ [Jon01,

b
Jon03]. One calculates the dual annular basis ∪i (R) i = 0, . . . , 2n + 1 from b i (R), ∪j (R)⟩ = δi,j , where the inner product is linear on the right. See
⟨∪
Definition 4.2.6 of [Jon03] for an explicit formula.
Theorem 2.5. All the formulas of §4 of [Jon03] hold in any unitary, spherical, shaded planar algebra with modulus δ > 2 for any orthonormal set of generators
B with scalar moments.
Proof. Jones explicitly restricts to an evaluable planar algebra (in fact, he says
‘subfactor,’ but evaluable is the only condition we’re now leaving off) before proving these formulas, but upon reading through the proofs, it is clear that the generators having scalar moments is sufficient to work in the generality we need here.
□
2.3. Spherical and lopsided planar algebras. In [MP12], Morrison and
Peters describe the spherical and lopsided conventions for planar algebras.
In the spherical convention, both shaded and unshaded contractible closed loops count for a multiplicative factor of δ; however, in the lopsided convention, shaded contractible closed loops count for 1 while unshaded contractible closed loops count for δ 2 . The main advantage of working in the lopsided planar algebra is that there are fewer square roots, so arithmetic is easier. In particular the number field in which we calculate is much smaller. Hence we use the lopsided planar algebra to compute the moments of our generators.
The map ♮: P•spherical → P•lopsided from [MP12] is not a planar algebra map, but it commutes with the action of the planar operad up to certain scalars.
When we draw our tangles in the standard form where each input and output disk is a rectangle with the distinguished interval on the left and the same number of strings attach to the top and bottom of each rectangle, then there is a power of δ ±1 for each critical point which is shaded above, and the power of δ corresponds to the sign of the critical point:
←→ δ

←→ δ −1 .

8

KIM MORRISON AND DAVID PENNEYS

Example 2.6. We will work out the correction factor arising when commuting
♮ and F. Note that

···




if n is even

S




⋆ ⋆
···

F(S) =
=
S


···


···


if n is odd.

S



···
Hence we have
(
F♮
if n is even
♮F =
−1
δ F♮ if n is odd.
Example 2.7. Similarly one can calculate that
(
Tr(♮S)
if n is even
Tr(S) = ♮ Tr(S) =
δ Tr(♮S) if n is odd
(
Tr(♮Š)
if n is even
Tr(Š) = ♮ Tr(Š) =
−1
δ Tr(♮Š) if n is odd.
Hence if S1 , . . . , Sk ∈ B, we compute the moment
(
δ −k Tr(F(♮S1 ) · · · F(♮Sk ))
Tr(F(S1 ) · · · F(Sk )) =
δ −1 Tr(F(♮S1 ) · · · F(♮Sk ))

if n is even if n is odd

which implies
(
δ −k Tr(♮Sˇ1 · · · ♮Sˇk )
ˇ
ˇ
Tr(S1 · · · Sk ) =
δ −1 Tr(♮Sˇ1 · · · ♮Sˇk )

if n is even if n is odd.

2.4. The jellyfish algorithm. The jellyfish algorithm was invented in [BMPS12]
to construct the extended Haagerup subfactor planar algebra with principal graphs


,
.
One uses the jellyfish algorithm to evaluate closed diagrams on a set of generators. There are two ingredients:
(1) The generators in Pn,± satisfy jellyfish relations, i.e., for each generator
S, T , j(Š) =

Š
, j 2 (S ′ ) =
⋆ 2n

T
⋆ 2n

can be written as linear combinations of trains, which are diagrams where any region meeting the distinguished interval of a generator

CONSTRUCTING SPOKE SUBFACTORS USING THE JELLYFISH ALGORITHM

9

meets the distinguished interval of the external disk, e.g.,
⋆
⋆
S1 S2
⋆ 2n

···

2n

⋆
Sℓ
2n

T

k

k

where S1 , . . . , Sℓ are generators, and T is a single Temperley-Lieb diagram.
(Note that j(S), j(Š) means the same thing as ∪0 (S), ∪0 (Š), but we will use the j notation to emphasize its importance to the jellyfish algorithm.)
(2) The generators in Pn,± are uncappable and together with the JonesWenzl projection f (n) form an algebra under the usual multiplication n

⋆ T
ST =

n

n

=

⋆ S

X

R
⋆ R .
αS,T

R

n

n

(Note that the Mathematica package FusionAtlas multiplies in this order; reading from left to right in products corresponds to reading from bottom to top in planar composites.)
Given these two ingredients, one can evaluate any closed diagram using the following two step process.
(1) Pull all generators S to the outside of the diagram using the jellyfish relations, possibly getting diagrams with more S’s.
(2) Use uncappability and the algebra property to iteratively reduce the number of generators. Any non-zero train which is a closed diagram is either a Temperley-Lieb diagram, has a capped generator, or has two generators S, T connected by at least n strings, giving ST .
Section 3 is devoted to our procedure for computing the jellyfish relations necessary for the first part of the jellyfish algorithm, while the second part is rather easy.
One can see that if {A, B, f (n) } span a subalgebra of Pn,+ , their structure coefficients must be given by
R
=
αS,T

Tr(ST R)
,
Tr(R2 )

and thus determined by the moments given in Appendix B. We check that the algebra generated by {A, B, f (n) } is closed under multiplication directly in the graph planar algebra, in Lemma 4.1.
Note that if we have an orthonormal set of generators, then in the noR
tation of [Jon03], αS,T
= Tr(ST R) = aST
R . There are similar easy calculaR
tions to determine the structure coefficients βS,T
of the algebra generated by
(n)
R
{Ǎ, B̌, fˇ } ⊂ Pn,− , and in the orthonormal case, βS,T
= bST
R .

10

KIM MORRISON AND DAVID PENNEYS

In [BMPS12], they found 2-strand jellyfish relations, i.e., j(Š) and j 2 (S)
lie in the span of the trains of S. For spoke subfactors, we can find 1-strand jellyfish relations by [BP12], i.e., for each S ∈ B and Š ∈ B̌, j(Š) lies in the span of the trains from B, and j(S) lies in the span of the trains from B̌.
These 1-strand jellyfish relations are sufficient to evaluate all closed diagrams from our generators, and thus B generates some subfactor planar algebra.
We need further arguments to prove that the resulting subfactor planar algebra has the desired principal graphs. It turns out that at the relatively
√
low index of 3 + 5 these arguments are easy.
2.5. Jellyfish to box jellyfish and back again. Given a set of jellyfish relations, we may write them in a more compact form in which we multiply the diagrams by a Jones-Wenzl idempotent to get rid of simpler diagrams. We present the arguments back and forth in the case of one generator, and it is clear how to generalize to the multi-generator case.
If we know
⋆
⋆
2n+1
X
n
−
1
Š
S
S
j(Š) =
= γS,S
+
γS,i ∪′i (S) + X
⋆ 2n n+1
n+1
i=1
where X ∈ T Ln+1,+ with all strings turned down, and
∪′1 (S) =

⋆
S
2n

, ∪′i (S) =

⋆
S
i−1

2n − i + 1

, and ∪′2n+1 (S) =

⋆
S
2n

(note that the ∪′i (S)’s for i = 1, . . . , 2n+1 can be obtained from the ∪j (S)’s for j = 1, . . . , 2n + 1 by applying suitable powers of the rotation and multiplying by suitable powers of σS ), applying the Jones-Wenzl f (2n+2) to the bottom of the diagram gives the simpler box jellyfish relation
⋆
⋆
n−1
S
S
Š
⋆ 2n n+1
n+1
f · j(Š) =
= γS,S
.
(2n+2)
(2n+2)
⋆ f
⋆
f
Conversely, given a box jellyfish relation of the above form, we get a jellyfish relation by expanding the Jones-Wenzl idempotents.
(1) First, note that the coefficient of the identity in the Jones-Wenzl idempotent f (2n+2) is 1. This term gives us a j(Š) on the left hand side and an S ◦ S on the right hand side.
(2) On the left hand side, all other terms of the Jones-Wenzl either cap off the Š, giving zero, or there is exactly one cup on the top and one cap on the bottom, and the cup on the top is between the 1-st and
2-nd strings or the (2n + 1)-th and (2n + 2)-th strings. In this case, we get a scalar multiple of an annular consequence of S (which is not j(Š)), and these terms can be subtracted off to the right hand side of the equation.

CONSTRUCTING SPOKE SUBFACTORS USING THE JELLYFISH ALGORITHM

11

(3) On the right hand side, there are a few more options. First, if any S is capped off, we get zero. Otherwise there is a cup between the (n + 1)th and (n + 2)-th strings, and we get an an S 2 which can be written as a linear combination of S and Temperley-Lieb diagrams. Now if there are more cups on top of the term in the Jones-Wenzl, the S term vanishes, and we get a Temperley-Lieb diagram. If there are no extra cups, then we are left with some Temperley-Lieb diagrams and some scalar multiple of an annular consequence of S (which is not j(Š)).
Hence we get a jellyfish relation.
3. Computing jellyfish relations with quadratic tangles
In Subsection 2.1, we explained how we obtained the subfactor planar algebra P•Γ generated by the flat elements at depth n with respect to some connection in the graph planar algebra of Γ. We now describe how to calculate
1-strand jellyfish relations.
The calculations in these subsections, based on the techniques from [Jon03], rely on knowing the cubic moments of the generators and the structure coefficients for the algebra generated by {A, B, f (n) }. This requires a computer calculation, but it is no more difficult than multiplying some large matrices, with entries in a fixed number field, then taking a trace. These moments are given in Appendix B.
We perform three calculations to derive the jellyfish relations. In Subsection 3.1, we find those linear combinations of the quadratic tangles which lie in annular consequences of the generators. In Subsection 3.2, we express these quadratic tangles in the basis of annular consequences of our generators. Finally in Subsection 3.3, we invert the relations found in Subsection 3.2
to express the relevant annular consequences back in terms of the quadratic tangles.
Remark 3.1. In Subsections 3.1 through 3.3, our formulas are for orthonormal sets of self-adjoint generators. However, the programs in the Mathematica notebook QuadraticTangles.nb are slightly more general and include the necessary correction factors allowing us to work with orthogonal generators with arbitrary norms as well.
In Subsection 3.4, we describe two ways that we verify our formulas. Since the computer is doing the arithmetic, we like to verify our calculations in as many ways that we can think of.
3.1. Identify quadratic tangles in annular consequences. Given our set of generators B = {A, B} ⊂ Pn,+ , we have the dual generators B̌ = {Ǎ, B̌} ⊂
Pn,− , and B and B̌ each give 4 quadratic tangles:
{A ◦ A, A ◦ B, B ◦ A, B ◦ B} ⊂ Pn+1,+
and
{Ǎ ◦ Ǎ, Ǎ ◦ B̌, B̌ ◦ Ǎ, B̌ ◦ B̌} ⊂ Pn+1,− ,

12

KIM MORRISON AND DAVID PENNEYS

where
S◦T =

⋆
S

n−1

n+1

⋆
T

.

n+1

Since we expect these generators to give a subfactor planar algebra with the principal graph being the underlying graph of the graph planar algebra in which they were found, we hope that some linear combinations of these quadratic tangles lie in the space A(A, B, ∅) of annular consequences of A, B, and the empty diagram (the annular consequences of the empty diagram are the diagrams in Temperley-Lieb), and the same for the checked generators:
QTAC = A(A, B, ∅) ∩ span({A ◦ A, A ◦ B, B ◦ A, B ◦ B})
QTAC ∨ = A(Ǎ, B̌, ∅) ∩ span({Ǎ ◦ Ǎ, Ǎ ◦ B̌, B̌ ◦ Ǎ, B̌ ◦ B̌})
(QTAC stands for “quadratic tangles in annular consequences”).
Remark 3.2. In our notation A(A, B, ∅) includes Temperley-Lieb. When we refer to the annular consequences of A, B only, we will call this space A(A, B)
(which is what is referred to simply by A in [Jon03]).
Example 3.3. Starting with our 2 generators found in the graph planar algebras of the 4442 or 3333 principal graphs, since 4442 and 3333 each have annular multiplicites ∗22, we hope that dim(QTAC) = dim(QTAC ∨ ) = 2, i.e., the quadratic tangles are as linearly independent as possible.
Example 3.4. Starting with our 2 generators found in the graph planar algebra of the 3311 principal graph, since 3311 has annular multiplicites ∗20, we hope that dim(QTAC) = dim(QTAC ∨ ) = 4.
Example 3.5. Starting with our 2 generators found in the graph planar algebra of the 2221 principal graph, since 2221 has annular multiplicites ∗21, we hope that dim(QTAC) = dim(QTAC ∨ ) = 3.
We use formulas from [Jon03] to calculate bases for QTAC and QTAC ∨ . We first describe how to find a basis for QTAC.
First, we calculate the 4 × 4 matrix of inner products modulo the annular consequences of A, B:


⟨[S ◦ T − PA(A,B) (S ◦ T )], P ◦ Q⟩
.
(S,T ),(P,Q)∈B2

The inner products are given by the following formulas, where the second comes from Proposition 4.4.2 of [Jon03]:
1
Tr(QT ) Tr(SP )
[n]

X 1 

PQ
ST P Q
⟨PA(A,B) S ◦ T, P ◦ Q⟩ =
aST
a
+
σ
σ
σ
σ
b b
ωR−1 + [2n + 2]
T S Q P R R
R
R
WR
R∈B




−1
n+1
ST P Q
ST P Q
+ (−1) σR σQ σP aR bR + σT σS bR aR
2ωR [n + 1] ,
⟨S ◦ T, P ◦ Q⟩ =

CONSTRUCTING SPOKE SUBFACTORS USING THE JELLYFISH ALGORITHM

13

ST
2n+2
where aST
+ q −2n+2 − ωR − ωR−1 .
R = Tr(RST ), bR = Tr(ŘŠ Ť ), and WR = q
Here, q > 1 such that δ = [2] = q + q −1 .
Taking a basis for the nullspace of this matrix gives us a basis for QTAC.

Remark 3.6. To calculate a basis for QTAC ∨ , one passes to the dual planar algebra of the graph planar algebra (the same planar algebra, but with the shading reversed), and uses the same formulas above. This amounts to switchST
ing aST
R and bR , since S and Š have the same chirality for each S ∈ B.
3.2. Find the jellyfish matrices. Now we want to write each basis element of QTAC or QTAC ∨ as a linear combination of the ∪i (R), ∪i (Ř)’s for R ∈
B, Ř ∈ B̌ respectively. We describe the process for the basis elements of
QTAC, and the checked versions are again computed by passing to the dual as in Remark 3.6. Using Proposition 4.4.1.i in [Jon03], we have
X
−1
ST b b
σRn aST
(3.1)
PA(A,B) (S ◦ T ) =
R ∪n+1 (R) + σT σS bR ∪0 (R).
R∈B

b 0 (R) (in the dual annular basis) in terms of the
We can express b
∪n+1 (R), ∪
annular basis ∪i (R) for R ∈ B, using the formulas from Proposition 4.2.9 of
[Jon03]:

1
[2n + 2] ∪0 (R) + ((−σ)n+1 + (−σ)−n−1 )[n + 1] ∪n+1 (R) + X
WR

1
b
∪n+1 (R) =
[2n + 2] ∪n+1 (R) + ((−σ)n+1 + (−σ)−n−1 )[n + 1] ∪0 (R) + Y
WR
b
∪0 (R) =

where X, Y ∈ A(R) = span {∪i (R)|i ̸= 0, n + 1}.
Remark 3.7. Our calculations, available bundled with the arXiv sources for this paper in the Mathematica notebook QuadraticTangles.nb, are slightly more complicated; we don’t actually use the formulas from Proposition 4.2.9
above, but instead directly compute the change of basis matrix from the dual annular basis to the annular basis as an extra check of these formulas. The change of basis matrix is computed as follows.
b be the column vectors corresponding to the basis
First, letting U and U
elements ∪i (R) and b
∪i (R), there is some matrix V ∈ M2n+2 (C) such that b . From the formulas ⟨∪
b i (R), ∪j (R)⟩ = δi,j and
VU =U


if i = j
δ
±1
Wi,j = ⟨∪i (R), ∪j (R)⟩ = σR if j = i ± 1

0
else, we have V = W −1 (remember that the inner product is linear on the right).
Putting it all together, we can express v in our basis of QTAC as a linear combination of ∪0 (A), ∪0 (B), ∪n+1 (A), ∪n+1 (B), plus another element in

14

KIM MORRISON AND DAVID PENNEYS

A(A, B, ∅) = T Ln+1,± ⊕ span({∪i (R)|R ∈ B and i ̸= 0, n + 1}).
v=

X

⋆
S

γS,T

n+1

S,T ∈B

n+1

∨n
∨n
B̌
+ νA A
+ νB B
+ Z, n ⋆ n n ⋆ n
⋆ 2n

Ǎ
+ µB
⋆ 2n

= µA

⋆
T

n−1

where Z ∈ A(A, B, ∅) and
(
S if n is even
∨n
S =
Š if n is odd

Š

∨n

(
Š
=
S

if n is even if n is odd.

Given such an equation, we can multiply by a Jones-Wenzl idempotent in two ways to find the following relations, from which we will derive the desired box jellyfish relations:
(1) We can multiply by f (2n+2) on the bottom to isolate the ∪0 (A), ∪0 (B):
⋆
S
X
S,T ∈B

γS,T

⋆
T

n−1

n+1

⋆

f

n+1

(2n+2)

= µA

Ǎ
⋆ 2n
⋆

f (2n+2)

+ µB

B̌
⋆ 2n
⋆

f (2n+2)

as any cap on top of f (2n+2) gives zero.
(2) We can bend f (2n+2) around the top to isolate the ∪n+1 (A), ∪n+1 (B): f (2n+2)
X

γS,T

S,T ∈B

⋆
S

f (2n+2)

⋆
n−1
T

A∨n n ⋆ n

= νA

n + 1n + 1

f (2n+2)
B ∨n n ⋆ n

+ νB

which is equivalent to
⋆
Š
X
S,T ∈B

γS,T σS1−n σTn−1

⋆

∨n n − 1

n+1

⋆

f

A∨n
⋆ 2n

Ť ∨n

(2n+2)

n+1

= νA

⋆

f (2n+2)

+ νB

B ∨n
⋆ 2n
⋆

f (2n+2)

.

Remark 3.8. The second relation above is actually superfluous. It suffices to consider the relations above of the first type for both B and B̌. On the other hand, the computer is doing the arithmetic, so we prefer to get a nice consistency check on all our formulas with little extra work.

CONSTRUCTING SPOKE SUBFACTORS USING THE JELLYFISH ALGORITHM

15

Notation 3.9. For S, T ∈ B, B̌, we use the notation

j(S) =

S
⋆ 2n

, f · j(S) =

S
⋆ 2n
⋆

f

(2n+2)

⋆
S
, and f (S ◦ T ) =

n−1

n+1

⋆

f

(2n+2)

⋆
T
n+1

.

Definition 3.10. Suppose {v1 , . . . , vk } ⊂ QTAC, {v̌1 , . . . , v̌k } ⊂ QTAC ∨ are bases (in our examples, 2 ≤ k ≤ 4). First, we use the above method to calculate coefficients µiA , µiB , µ̌iA , µ̌iB so that
X
i vi =
γS,T
f (S ◦ T ) = µiA [f · j(Ǎ)] + µiB [f · j(B̌)] and
S,T ∈B

v̌i =

X

i
γ̌S,T
f (Š ◦ Ť ) = µ̌iA [f · j(A)] + µ̌iB [f · j(B)].

Š,Ť ∈B̌


ˇ whose i-th rows are µiA µiB ,
The jellyfish matrices are the matrices
J,
J

µ̌iA µ̌iB respectively.
The quadratic tangles matrices are the matrices
 K, Ǩ whose i-th rows are i
i i
i i
i i
i
γ̌A,B
, γ̌B,A
, γ̌B,B
γA,A
γA,B
, γB,A
, γB,B
respectively.
, γ̌A,A
Note that


f (A ◦ A)


 f (A ◦ B)
f
·
j(
Ǎ)

K
 f (B ◦ A) = J f · j(B̌) , f (B ◦ B)
and similarly for the checked version.
3.3. Invert the jellyfish matrices to get box jellyfish relations. Given
ˇ we check if they have rank 2. If they do (and we the jellyfish matrices J, J, know they should by [BP12]), then we find a left inverse by the formula
J L = (J ∗ J)−1 J ∗
ˇ since J ∗ J ∈ M2 (C) has rank 2. We then use J L , JˇL to
(and similarly for J), get the box jellyfish relations


f
(A
◦
A)


 f (A ◦ B)
f · j(Ǎ)

= J LK 
 f (B ◦ A)
f · j(B̌)
f (B ◦ B)
which express f · j(Ǎ), f · j(B̌) as linear combinations of quadratic tangles, and similarly for the checked versions.
3.4. Checking our formulas. As emphasized in Remarks 3.7 and 3.8, since the computer is doing the arithmetic, we like to check our formulas in as many ways as we can think of. We perform two extra checks of the formulas obtained from the above calculations.

16

KIM MORRISON AND DAVID PENNEYS

(1) Given our set of generators B in the graph planar algebra, we can compute the annular bases for A(A), A(B) and the quadratic tangles
S ◦ T for S, T ∈ B directly from the graph planar algebra. We can then use numerical linear algebra to compute an approximate basis for QTAC, and we can compare these results with those obtained in
Subsection 3.1. We do a similar check for B̌ and QTAC ∨ .
Similarly, we can compute numerical approximations for the coefficients of the quadratic tangles in annular consequences with respect to the annular basis directly in the graph planar algebra. We compare these numbers with those computed from Equation (3.1) using Remark
3.7.
Finally, we can numerically find the jellyfish formulas J L K, JˇL Ǩ
directly from the generators in the graph planar algebra and compare them with the J L K, JˇL Ǩ computed in Subsection 3.2.
All of these checks are carried out in QuadraticTangles.nb, in the
“QT Direct” sections for the graphs 3333, 3311, and 2221.
(2) It would be beneficial to check the actual jellyfish formulas directly in the graph planar algebra. Since the Jones-Wenzl idempotent, written in the graph planar algebra, is expensive to compute, this is only feasible for the smallest graph 2221, and even then, we need a clever trick introduced in [BMPS12] by Stephen Bigelow. First, note that
⋆ n−1
f (n+1)
n+1

⋆

f

n+1

(2n+2)

= 0,

which implies that for S, T ∈ B and all γ,
⋆
⋆
⋆
⋆
n−1
n−1
S
T
S
T
f (S ◦ T ) =

n+1

⋆

f

n+1

(2n+2)

=

n+1

⋆

f

(2n+2)

n+1

⋆ n−1
f (n+1)
−γ

n+1

⋆

f

n+1

(2n+2)

.

) (n)
Note that ST − Tr(ST
f is uncappable as it lies in span{A, B}. Hence
[n+1]2
Tr(ST )
applying any two caps which do not enclose ⋆ to S ◦ T − [n+1][n+2]
f (n+1)
gives zero, and therefore f (S ◦ T ) is equal to

⋆
S

n−1

n+1

⋆
T

⋆
S
+

n+1
(2n+2)

n−1

n+1

⋆

(2n+2)
f1−cup

⋆
T
n+1

⋆ n−1
f (n+1)
−

Tr(ST )
[n + 1][n + 2] ⋆

n+1

n+1

(2n+2)
f1−cup

where f1−cup is the sum of all terms in the Jones-Wenzl f (2n+2) with exactly one cup on the top and one cup on the bottom. A formula for the 1-cup Jones-Wenzl in terms of Temperley-Lieb diagrams can be

CONSTRUCTING SPOKE SUBFACTORS USING THE JELLYFISH ALGORITHM

17

deduced easily from [Rez07, Mor]:
(k)
f1−cup = −

k−2
X
[a + 1][k − a − 1]

[k]

a=0

···
|{z}

···

a


+

X

(−1)c+1

a+b+c=k−2
c>0



[a + 1][b + 1] 
···
···
··· + ···
···
··· .
|{z}
|{z}
|{z}
|{z}
|{z} |{z}
[k]
a

c

b

a

c

b

Note that the number of terms in the 1-cup Jones-Wenzl grows linearly, whereas the number of terms in the Jones-Wenzl idempotent, given by Catalan numbers, grows exponentially.
Using this trick, we numerically check the jellyfish formulas calculated in Section 4.4 in the graph planar algebra of 2221.
4. Generators and relations
We now have a subsection for each of our subfactor planar algebras. The three lemmas in each section show the results of the calculations described above. The proofs are simply substituting the appropriate quantities (moments, chiralities, etc.) into the formulas above. You can verify all these calculations using the Mathematica notebooks included with the arXiv sources of this paper.
P
(z)
Throughout, the notation λan ,...,a0 denotes the root of the polynomial i ai xi which is closest to the approximate real number z. (The digits of precision of z are in each case chosen so that this unambiguously identifies the root.) Thus
(0.3278)
for example λ1024,0,−864,0,81 denotes the root of 1024x4 − 864x2 + 81 which is closest to 0.3278.
In this section, A, B denote the specific generators denoted by A, B given in the appendix for each respective graph.
Lemma 4.1. For each of the graphs Γ = 4442, 3333, 3311 or 2221, the elements A, B and f (n) in the (n, +)-box space of the graph planar algebra are closed under multiplication, and their structure coefficients f
A
B
ST = αS,T
A + αS,T
B + αS,T
f (n)

are given the following ratio of moments:
R
αS,T
=

Tr(ST R)
.
Tr(R2 )

A similar result holds for the elements Ǎ, B̌ and f (n) in the (n, −)-box space.
Proof. The program VerifyClosedUnderMultiplication in the Mathematica notebook QuadraticTangles.nb verifies that the algebra generated by the set
{f (n) , A, B} is closed under multiplication directly in the graph planar algebra.
Once we know this, the formula claimed for the structure coefficients follows by taking inner products.
□

18

KIM MORRISON AND DAVID PENNEYS

4.1. 4442.
Lemma 4.2. The linear combinations




Ǎ ◦ Ǎ
A◦A

A ◦ B 

 and Ǩ  Ǎ ◦ B̌ 
K
 B̌ ◦ Ǎ 
B ◦ A
B◦B
B̌ ◦ B̌
lie in annular consequences, where
0

−1

0 1 λ1,−1,1,−1,1

(0.809+0.588i)

0

1 0

0

−1

(0.809+0.588i)

0

1 0
K=

!

and
Ǩ =

0 1 λ1,−1,1,−1,1

!
.

Lemma 4.3. In particular, we have




f (Ǎ ◦ Ǎ)
f (A ◦ A)




 f (A ◦ B)
 f (Ǎ ◦ B̌) 
f
·
j(
Ǎ)
f
·
j(A)
ˇ



K
 f (B ◦ A) = J f · j(B̌) and Ǩ  f (B̌ ◦ Ǎ)  = J f · j(B) , f (B ◦ B)
f (B̌ ◦ B̌)
where


(7.275)
λ109,0,−5770,0,25


 (6.745+2.191i)
 λ11881,
 0,

J =  −966285,
 0,
 30007665,
 0,
 1366875,
0,

(−7.275)
λ109,0,−5770,0,25












(6.745+2.191i) 

λ11881,

164025

0,
−966285,
0,
30007665,
0,
1366875,
0,
164025

(7.275)

(−7.275)

and


λ109,0,−5770,0,25 λ109,0,−5770,0,25


 (6.745+2.191i)
 λ11881,
 0,

ˇ
J =  −966285,
 0,
 30007665,
 0,
 1366875,
0,
164025






.





(6.745+2.191i) 

λ11881,

0,
−966285,
0,
30007665,
0,
1366875,
0,
164025

CONSTRUCTING SPOKE SUBFACTORS USING THE JELLYFISH ALGORITHM

19

Lemma 4.4. The elements A and B satisfy the box jellyfish relations




f
(
Ǎ
◦
Ǎ)
f
(A
◦
A)




 f (A ◦ B)


f · j(Ǎ)
f · j(A)
L
ˇL Ǩ  f (Ǎ ◦ B̌) 


=J K
and
=
J
 f (B̌ ◦ Ǎ) 
f (B ◦ A)
f · j(B)
f · j(B̌)
f (B ◦ B)
f (B̌ ◦ B̌)
where

 (0.06872)
(−0.06872)
(0.067054+0.021787i)
(0.067054−0.021787i)
λ400,0,−23080,0,109
λ41990400,
λ400,0,−23080,0,109 λ41990400,
0,
0,




87480000,
87480000,


0,
0,


480122640,
480122640,


0,
0,


−3865140,
−3865140,


0,
0,


11881
11881


J L K =  (−0.06872)

(0.067054−0.021787i)
(0.067054+0.021787i)
(0.06872)

λ400,0,−23080,0,109 λ41990400,
λ
λ
41990400,
400,0,−23080,0,109


0,
0,


87480000,
87480000,


0,
0,


480122640,
480122640,




0,
0,


−3865140,
−3865140,
0,
11881

0,
11881

and

 (0.06872)
(0.067054−0.021787i)
(0.067054+0.021787i)
(−0.06872)
λ400,0,−23080,0,109 λ41990400,
λ41990400,
λ400,0,−23080,0,109
0,
0,




87480000,
87480000,


0,
0,


480122640,
480122640,


0,
0,


−3865140,
−3865140,


0,
0,


11881
11881


L
ˇ
J Ǩ =  (−0.06872)
.
(0.067054+0.021787i)
(0.06872)
(0.067054−0.021787i)

λ400,0,−23080,0,109 λ41990400,
λ
λ
41990400,
400,0,−23080,0,109


0,
0,


87480000,
87480000,


0,
0,


480122640,
480122640,




0,
0,


−3865140,
−3865140,
0,
11881

0,
11881

4.2. 3333.
Lemma 4.5. The linear combinations




Ǎ ◦ Ǎ
A◦A
A ◦ B 
 Ǎ ◦ B̌ 



K
 B ◦ A  and Ǩ  B̌ ◦ Ǎ 
B◦B
B̌ ◦ B̌
lie in annular consequences, where

1 0 0
K=
0 1 1

1
6

−3 −
0

√ 
5

20

KIM MORRISON AND DAVID PENNEYS

and

Ǩ =

1 0 0
0 1 1

1
6

−3 −
0

√ 
5

.

Lemma 4.6. In particular, we have




f
(
Ǎ
◦
Ǎ)
f (A ◦ A)




 f (A ◦ B)
 f (Ǎ ◦ B̌) 
f · j(Ǎ)
f · j(A)
ˇ




K
=J
and Ǩ 
=J
, f (B ◦ A)
f · j(B)
f · j(B̌)
f (B̌ ◦ Ǎ) 
f (B ◦ B)
f (B̌ ◦ B̌)
where

J=

1
8

1
8

√


5 −√
1 
−3 − 3 5

1
4

√ 
−2 −√ 5
1
1− 5
8

and
Jˇ =

!
(−1.102)
(−0.2860)
λ1024,0,−1344,0,121
λ1024,0,−96,0,1
.
(−0.3278)
(1.102)
λ1024,0,−864,0,81 λ1024,0,−1344,0,121

Lemma 4.7. The elements A and B satisfy the box jellyfish relations




f
(
Ǎ
◦
Ǎ)
f
(A
◦
A)




 f (A ◦ B)


f · j(Ǎ)
f · j(A)
L
ˇL Ǩ  f (Ǎ ◦ B̌) 


=J K
and
=
J
 f (B̌ ◦ Ǎ) 
f (B ◦ A)
f · j(B)
f · j(B̌)
f (B ◦ B)
f (B̌ ◦ B̌)
where
L

1 √

J K=

2
1
4


5 −√2 
3−3 5

1
4

√ 
−1 −√ 5
1
2− 5
2

1
4

√ 
−1 −√ 5
1
2− 5
2

1
12
1
4

√ 
1 − √ 5
1+ 5

and
JˇL Ǩ =

!
(−0.8422)
(−0.2185)
(−0.2185)
(0.7349)
λ64,0,−216,0,121 λ64,0,−24,0,1
λ64,0,−24,0,1 λ5184,0,−3024,0,121
.
(−0.2504)
(0.8422)
(0.8422)
(0.2185)
λ64,0,−1296,0,81 λ64,0,−216,0,121 λ64,0,−216,0,121
λ64,0,−24,0,1

4.3. 3311.
Lemma 4.8. The linear combinations




Ǎ ◦ Ǎ
A◦A
A ◦ B 
 Ǎ ◦ B̌ 



K
 B ◦ A and Ǩ  B̌ ◦ Ǎ 
B◦B
B̌ ◦ B̌

CONSTRUCTING SPOKE SUBFACTORS USING THE JELLYFISH ALGORITHM

lie in annular consequences, where



1 0 0 0


0 1 0 0

K=
0 0 1 0


0 0 0 1

and



1 0 0 0


0 1 0 0

.
Ǩ = 

0
0
1
0


0 0 0 1

Lemma 4.9. In particular, we have




f (Ǎ ◦ Ǎ)
f (A ◦ A)




 f (A ◦ B)
 f (Ǎ ◦ B̌) 
f
·
j(
Ǎ)
f
·
j(A)
ˇ



K
 f (B ◦ A) = J f · j(B̌) and Ǩ  f (B̌ ◦ Ǎ)  = J f · j(B) , f (B ◦ B)
f (B̌ ◦ B̌)
where


0

 (−0.7113i)
λ
 144,0,312,0,121
J =
λ(0.7113i)
 144,0,312,0,121
0

√ 
−7 − 3 3
√  
1
1
−
3 

6
√  
1
1− 3 

6
√

1
7 3−9
12

1
33

and
(−0.1888)

λ58806,0,−486,0,1

(−0.0621864)



(−0.2832i)

λ864,0,216,0,1

(0.4953i)

(0.2832i)

λ864,0,216,0,1




.





λ7776,0,−3672,0,121




Jˇ = 



λ1536,0,1632,0,121
λ1536,0,1632,0,121
(0.860)

(−0.4953i)

(0.2832)

λ24576,0,−2414976,0,1771561 λ1536,0,−1632,0,121
Lemma 4.10. The elements A and B satisfy the box jellyfish relations




f
(
Ǎ
◦
Ǎ)
f
(A
◦
A)




 f (Ǎ ◦ B̌) 
 f (A ◦ B)
f · j(Ǎ)
f · j(A)
L



=J K
and
= JˇL Ǩ 

 f (B̌ ◦ Ǎ) 
f · j(B)
f (B ◦ A)
f · j(B̌)
f (B ◦ B)
f (B̌ ◦ B̌)

21

22

KIM MORRISON AND DAVID PENNEYS

where

L

J K=

0

λ121,0,78,0,9

(0.7029i)

λ121,0,78,0,9

(−0.7029i)

0

√
−137208−77672 3
172163

√
−33708−32332 3
172163

√
−33708−32332 3
172163

√
52626+80142 3
172163

!

and


(0.27984i)
(−0.27984i)
(0.93378)
(−0.205052)
λ3872,0,648,0,27 λ1559184260929,
λ1559184260929, λ3872,0,648,0,27

 0,
0,
 −65569974336,
−1362157739172, 

 0,
0,

 497664
2305430424


L
ˇ
J Ǩ =  (−0.11725)
.
(−0.850i)
(0.850i)
(0.53393)
λ1559184260929, λ512,0,4896,0,3267 λ512,0,4896,0,3267 λ3118368521858, 

 0,
0,

 −23898282768,
−1989820501362, 
 0,
0,
33872256

313826716467

4.4. 2221.
Lemma 4.11. The linear combinations



Ǎ ◦ Ǎ
A◦A
 Ǎ ◦ B̌ 
A ◦ B 



K
 B ◦ A  and Ǩ  B̌ ◦ Ǎ 
B◦B
B̌ ◦ B̌


lie in annular consequences, where


1 0 0


0 1 0








K=


0 0 1








1
50

√ 
−23 − 7 21

(1.050−1.818i)

λ625,

0,


2300,

0,

10464,

0,

−7360,

0,

6400


(1.050+1.818i)

λ625,

0,

2300,

0,

10464,

0,

−7360,

0,
6400

CONSTRUCTING SPOKE SUBFACTORS USING THE JELLYFISH ALGORITHM

and



1 0 0

1
50


0 1 0








Ǩ = 


0 0 1








√ 
−23 − 7 21

(1.050−1.818i)

λ625,

0,


2300,

0,

10464,

0,

−7360,

0,
.
6400


(1.050+1.818i)

λ625,

0,

2300,

0,

10464,

0,

−7360,

0,
6400

Lemma 4.12. In particular, we have




f (Ǎ ◦ Ǎ)
f (A ◦ A)




 f (Ǎ ◦ B̌) 
 f (A ◦ B)
f
·
j(
Ǎ)
f
·
j(A)
ˇ



K
 f (B ◦ A) = J f · j(B̌) and Ǩ  f (B̌ ◦ Ǎ)  = J f · j(B) , f (B ◦ B)
f (B̌ ◦ B̌)


where

1
3

−6 −

√ 
21

 (1.680−4.996i)
λ
 2025,
 0,
 90855,
 0,
 1616571,
 0,
 931200,
 0,
J =
 160000
 (1.680+4.996i)
 λ2025,
 0,
 90855,

 0,
 1616571,
 0,
 931200,
0,
160000

(1.326)

λ225,0,−393,0,−5



(−0.6319−1.0945i) 












(−0.6319+1.0945i) 

λ9,9,12,−3,1







λ9,9,12,−3,1

23

24

KIM MORRISON AND DAVID PENNEYS

and
1
3

−6 −

√ 
21

 (1.680−4.996i)
λ
 2025,
 0,
 90855,
 0,
 1616571,
 0,
 931200,
 0,
Jˇ = 
 160000
 (1.680+4.996i)
 λ2025,
 0,
 90855,

 0,
 1616571,
 0,
 931200,
0,
160000

(1.326)

λ225,0,−393,0,−5



(−0.6319−1.0945i) 










.

(−0.6319+1.0945i) 

λ9,9,12,−3,1







λ9,9,12,−3,1

Lemma 4.13. The elements A and B satisfy the box jellyfish relations




f
(
Ǎ
◦
Ǎ)
f
(A
◦
A)






 f (A ◦ B)
f · j(Ǎ)
f · j(A)
L
ˇL Ǩ  f (Ǎ ◦ B̌) 


and
=
J
=J K
 f (B̌ ◦ Ǎ) 
f · j(B)
f (B ◦ A)
f · j(B̌)
f (B ◦ B)
f (B̌ ◦ B̌)
where





J LK = 





1
51

√ 
33 − 8 21

(0.3277)

λ2601,0,885,0,−125

(0.034194+0.063236i)

(0.034194−0.063236i)

λ4228250625,

λ4228250625,

0,
18810887175,
0,
36065983311,
0,
203997780,
0,
960400

0,
18810887175,
0,
36065983311,
0,
203997780,
0,
960400

(−0.1561+0.1682i)

(−0.1561−0.1682i)

√
659 21−2049
2550

(−0.07717)












λ2601,4896,18981,5700,925 λ2601,4896,18981,5700,925 λ65025,0,1149168,0,−6845

and





L
Jˇ Ǩ = 





1
51

√ 
33 − 8 21

(0.3277)

λ2601,0,885,0,−125

(0.034194+0.063236i)

(0.034194−0.063236i)

λ4228250625,

λ4228250625,

0,
18810887175,
0,
36065983311,
0,
203997780,
0,
960400

0,
18810887175,
0,
36065983311,
0,
203997780,
0,
960400

(−0.1561+0.1682i)

(−0.1561−0.1682i)

√
659 21−2049
2550

(−0.07717)

λ2601,4896,18981,5700,925 λ2601,4896,18981,5700,925 λ65025,0,1149168,0,−6845

5. Self-duality and calculating principal graphs
We now know that our elements A, B ∈ PA(Γ) generate an evaluable planar subalgebra P•Γ , and hence a subfactor planar algebra. By the next lemma, we






.





CONSTRUCTING SPOKE SUBFACTORS USING THE JELLYFISH ALGORITHM

25

know that the principal graphs have the desired supertransitivity since we have
1-strand jellyfish relations.
Lemma 5.1. Suppose a planar algebra P• is generated by uncappable elements
A1 , . . . , Ak ∈ Pn,+ such that
(1) the Aj ’s satisfy 1-strand jellyfish relations, and
(2) the complex span of {A1 , . . . , Ak , f (n) } forms an algebra under the usual multiplication.
Then P• is (n − 1) supertransitive.
Proof. Suppose x ∈ Pn−1,+ . Use the jellyfish relations to get a linear combination of diagrams in jellyfish form. Use the facts that the Aj ’s are uncappable and that the Aj ’s and f (n) form an algebra to reduce the linear combination of diagrams so that no two generators are connected by more than n strands, and no generator is connected to itself. Since there are only 2n − 2 external boundary points, it is easy to see that the diagrams in the resulting linear combination have no generators, i.e., x ∈ T Ln−1,+ .
□
We now show that the principal graphs of the P•Γ planar algebra are, in fact,
(Γ, Γ).
5.1. Self duality. In this subsection, we show that P•4442 , P•3333 and P•2221 are self-dual, i.e., there is a planar algebra isomorphism Φ: P• → P•∨ whe

<!-- PDF text truncated by scrapem max_pdf_chars. -->

## Notes

- 自動収集された未処理ノート。正式ノート化する前に内容と出典を確認する。
