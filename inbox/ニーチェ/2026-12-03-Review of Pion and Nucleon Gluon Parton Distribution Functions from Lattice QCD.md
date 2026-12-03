---
source: "https://arxiv.org/abs/2611.26443v1"
title: "Review of Pion and Nucleon Gluon Parton Distribution Functions from Lattice QCD"
author: "William Good, Huey-Wen Lin"
year: "2026"
publication: "arXiv preprint / hep-lat"
download: "https://arxiv.org/pdf/2611.26443v1"
pdf: "https://arxiv.org/pdf/2611.26443v1"
captured_at: "2026-12-03T06:51:42Z"
updated_at: "2026-12-03T06:51:42Z"
capture_tool: "scrapem"
source_name: "arxiv"
keyword: "ニーチェ"
query: "Nietzsche Beyond Good and Evil"
tags:
  - "近代哲学"
  - "実存主義"
  - "ニヒリズム"
status: raw
---

# Review of Pion and Nucleon Gluon Parton Distribution Functions from Lattice QCD

- 著者: William Good, Huey-Wen Lin
- 年: 2026
- 掲載情報: arXiv preprint / hep-lat
- 情報源: [arxiv](https://arxiv.org/abs/2611.26443v1)
- ダウンロード: https://arxiv.org/pdf/2611.26443v1
- PDF: https://arxiv.org/pdf/2611.26443v1

## Obsidian Links

- 研究動向: [[ニーチェ-現代研究動向]]
- キーワード: [[ニーチェ]]
- 関連分野: [[近代哲学]]
- 関連分野: [[実存主義]]
- 関連分野: [[ニヒリズム]]
- 関連タグ: #近代哲学 #実存主義 #ニヒリズム

## Abstract

Gluons play an essential role in the strong interaction that binds quarks into hadrons, as described by quantum chromodynamics (QCD). Understanding how the fundamental dynamics of QCD give rise to hadron structure remains one of the outstanding challenges in nuclear and particle physics. Parton distribution functions (PDFs) provide a successful framework for describing high-energy scattering processes involving hadrons. However, our knowledge of gluon PDFs remains comparatively limited because of the experimental challenges associated with directly constraining the gluon structure of hadrons. In recent years, a major breakthrough has enabled the calculation of the Bjorken-$x$ dependence of PDFs directly from lattice QCD. Among the available approaches, the large-momentum effective theory (LaMET) and pseudo-PDF frameworks have emerged as the most widely used methods and have produced the majority of lattice determinations of parton distributions. These developments have sparked rapid progress in first-principles studies of the $x$-dependent structure of hadrons, including gluon PDFs of the nucleon and pseudoscalar mesons. In this review, we summarize recent advances in lattice QCD calculations of gluon PDFs {using the LaMET and pseudo-PDF methods}, discuss the current status and impacts of these developments, and highlight the remaining challenges and future opportunities.

## PDF Text

Review

Review of Pion and Nucleon Gluon Parton Distribution
Functions from Lattice QCD
William Good 1,2, *

and Huey-Wen Lin 1
1

arXiv:2611.26443v1 [hep-lat] 19 Nov 2026

2

*

Department of Physics and Astronomy, Michigan State University, East Lansing, MI 48824, USA; hueywen@msu.edu
Department of Computational Mathematics, Science and Engineering, Michigan State University,
East Lansing, MI 48824, USA
Correspondence: goodwil9@msu.edu

Abstract
Gluons play an essential role in the strong interaction that binds quarks into hadrons, as described by quantum chromodynamics (QCD). Understanding how the fundamental dynamics of QCD give rise to hadron structure remains one of the outstanding challenges in nuclear and particle physics. Parton distribution functions (PDFs) provide a successful framework for describing high-energy scattering processes involving hadrons. However, our knowledge of gluon PDFs remains comparatively limited because of the experimental challenges associated with directly constraining the gluon structure of hadrons. In recent years, a major breakthrough has enabled the calculation of the Bjorken-x dependence of
PDFs directly from lattice QCD. Among the available approaches, the large-momentum effective theory (LaMET) and pseudo-PDF frameworks have emerged as the most widely used methods and have produced the majority of lattice determinations of parton distributions. These developments have sparked rapid progress in ﬁrst-principles studies of the x-dependent structure of hadrons, including gluon PDFs of the nucleon and pseudoscalar mesons. In this review, we summarize recent advances in lattice QCD calculations of gluon PDFs using the LaMET and pseudo-PDF methods, discuss the current status and impacts of these developments, and highlight the remaining challenges and future opportunities.
Keywords: hadron structure; parton distribution functions; gluons; large-momentum effective theory; lattice QCD

1. Introduction

Received:
Revised:
Accepted:
Published:
Copyright: © 2026 by the authors.
Submitted to Particles for possible open access publication under the terms and conditions of the Creative
Commons Attribution (CC BY) license.

Quantum chromodynamics (QCD) describes the strong interaction as a non-Abelian gauge theory of quarks and gluons, and it is the gluons, the self-interacting carriers of the color force, that make the theory both rich and difﬁcult. Although gluons are absent from the naive valence picture of hadrons, they dominate much of their internal structure: gluons carry roughly half of the momentum of a fast-moving nucleon, they proliferate at small momentum fraction x through gluon radiation and recombination, and their dynamics are responsible for conﬁnement and for the bulk of the visible mass in the universe [1,2].
A quantitative, x-resolved knowledge of the gluon content of hadrons is therefore central to two of the most fundamental open questions in hadronic physics: the decomposition of the nucleon mass and spin in terms of the matrix elements of the QCD energy–momentum tensor [3,4]. Because the gluon ﬁeld strength does not couple directly to the electroweak

Version November 20, 2026 submitted to Particles

https://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

2 of 28

probes used in deep-inelastic scattering (DIS), the gluon distributions are among the least well-determined properties of hadrons, and improving them for the nucleon and even more so for the pion has become a deﬁning goal of the next generation of experimental facilities and theoretical tools [1,5–7].
At leading twist, the unpolarized gluon parton distribution function (PDF) g( x, Q2 )
encodes the probability of ﬁnding a gluon carrying a longitudinal momentum fraction x of the parent hadron. In the nucleon, the gluon PDF is constrained only indirectly through the Q2 evolution (scaling violations) of the quark structure functions and through gluoninitiated processes such as jet, heavy-quark, and prompt-photon production, so it remains poorly known at both large x, where it falls steeply, and small x, where it rises rapidly and may ultimately saturate [5,8–12]. The situation is far more severe for the pion. As the pseudo-Goldstone boson of dynamical chiral symmetry breaking, the pion is a keystone of emergent hadronic mass, yet its gluon content is almost unmapped: there are no free-pion targets, and the available information stems from a handful of pion-induced Drell–Yan measurements and from leading-neutron electroproduction via the Sullivan process [10,
13,14]. The planned Electron-Ion Collider (EIC), together with COMPASS++/AMBER at
CERN and a proposed electron-ion collider in China, is projected to reduce the pion seaquark and gluon PDF uncertainties by factors of ∼5–10 over most of the x range and settle how the gluon content of the pion compares with that of the nucleon [1,5–7,15,16].
When the nucleon is longitudinally polarized, the gluon helicity distribution ∆g( x, Q2 )
measures the net gluon polarization along the nucleon spin. Determining this is a central objective in hadron structure physics because it quantiﬁes the contribution of gluon spin to the overall spin of the proton. Although decades of polarized deep-inelastic scattering and polarized proton–proton collision experiments have established that quark spins account for only a fraction of the proton spin, the gluon helicity distribution remains incompletely determined, particularly in the large-x region, where experimental constraints are scarce. Similar to the broader challenge of unraveling the nucleon’s internal structure in terms of its quark and gluon constituents, precise measurements over an extended kinematic range are essential for developing a quantitative understanding of QCD and the origin of nucleon spin. The central difﬁculty is kinematic: existing data reach only x ≳ 0.01–0.05, so that the integral ∆G carries large uncertainties from the unmeasured small-x region, leaving the resolution of the spin decomposition open [5,17]. The EIC, as the ﬁrst polarized lepton–hadron collider, is designed to extend the coverage of ∆g( x )
down to x ∼ 10−4 and thereby to pin down ∆G and, by inference, the orbital angular momentum contribution [5,18]. In particular, the planned LHCspin experiment will uniquely probe the gluon helicity PDF in the large-x region, where existing constraints are weakest, through spin-dependent measurements of heavy-ﬂavor and quarkonium production in polarized ﬁxed-target collisions, providing information that is complementary to both
RHIC and the future EIC [19].
Because PDFs are deﬁned through light-cone correlation functions, they are not directly accessible in the Euclidean formulation of lattice QCD. For decades, lattice calculations were therefore limited to the lowest few Mellin moments of PDFs before powerdivergent operator mixing and the rapidly deteriorating signal-to-noise ratio became prohibitive [2,20–24]. This longstanding limitation was overcome with the realization that matrix elements of highly boosted hadrons connected by spatially separated (nonlocal) operators can be factorized and matched onto the corresponding light-cone distributions. In this review, we focus on two complementary approaches that have emerged from this framework: the large-momentum effective theory (LaMET), or “quasi-PDF” approach [21,25,26], and the “pseudo-PDF” method [27]. These methods provide direct access to the full
Bjorken-x dependence of parton distributions from ﬁrst principles. Early applications

https://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

3 of 28

at the physical pion mass successfully determined the isovector unpolarized, helicity, and transversity quark PDFs, with independent lattice formulations and methodologies yielding encouraging agreement with global ﬁts [28–30]. More recently, these techniques have been extended to the gluon sector. Exploratory calculations of gluon PDFs using the pseudo-PDF approach have been carried out for both the nucleon [31–34] and pseudoscalar mesons [35–37], followed by physical-point and continuum-extrapolated studies [38–40]. On the LaMET side, the ﬁrst determinations of the nucleon gluon PDFs were only recently explored [41] and subsequently achieved [42]. Furthermore, calculations using multiple lattice spacings and ensembles, together with the self-renormalization framework in the hybrid scheme [43,44], have recently been reported by the MSULat and LPC
collaborations [45–47]. In parallel, promising studies have demonstrated that incorporating LaMET and pseudo-PDF lattice inputs into global QCD analyses can signiﬁcantly improve the determination of gluon PDFs by combining ﬁrst-principles calculations with experimental cross-section data [40,48,49]. These rapid developments have transformed lattice QCD from a tool capable of computing only a few PDF moments into one that can directly determine the x dependence of gluon distributions, establishing lattice calculations as an increasingly important component of modern global PDF analyses and motivating the comprehensive review presented in this article.
The remainder of this review is organized as follows. In Section 2, we introduce the theoretical foundations of the two leading approaches for computing x-dependent parton distributions from lattice QCD, namely, the LaMET and pseudo-PDF formalisms.
We discuss how each approach reconstructs the light-cone PDFs from Euclidean lattice observables, highlighting their conceptual differences, underlying connections, and complementary features. In Section 3, we summarize representative lattice QCD calculations of gluon PDFs obtained using these methods, followed by a discussion of their impact on global PDF analyses in Section 4. We then review ongoing developments and future directions in lattice QCD calculations of gluon PDFs, including applications of machine learning and theoretical advances aimed at substantially improving the signal-to-noise ratio of matrix elements at large Wilson-line separations. Finally, we conclude in Section 6
with an outlook on future opportunities and challenges in the ﬁeld.

2. Methodology
2.1. Theoretical Framework
The unpolarized gluon PDF g( x ) and polarized gluon PDF ∆g( x ) for a hadron H are deﬁned by the Fourier transform of light-front correlators [50–52], g( x, µ2 ) =

1
2xP+

Z ∞

dξ − −ixP+ ξ −
+µ
+
(0)| H ( P)⟩,
⟨ H ( P)| Fa (ξ − )W ab (ξ − , 0) Fb,µ
e
2π
−∞

(1)

and
∆g( x, µ2 ) =

1
2xP+

Z ∞

dξ − −ixP+ ξ −
+µ
+
(0)| H ( P, S)⟩, (2)
e
⟨ H ( P, S)| Fa (ξ − )W ab (ξ − , 0) Feb,µ
2π
−∞

where | H ( P)⟩ denotes an unpolarized hadron with momentum P, and | H ( P, S)⟩ is a poµν
µ
µ
larized hadron with polarization S. Fa = ∂µ Aνa − ∂ν A a − gs f abc Ab Aνc is the gluon ﬁeld
αβ
µ
µν
strength tensor, with A a being the gluon ﬁeld, and Fea = 21 ϵµναβ Fa is the dual ﬁeld
√
strength tensor. Light-front coordinates are given by ξ ± = (ξ t ± ξ z )/ 2. Here, x is the longitudinal momentum fraction carried by the gluons. We consider the PDFs to be renorhttps://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

4 of 28

malized in the MS scheme, with a scale µ. Finally, gauge invariance is preserved by the insertion of a Wilson line,
Z ξ−


− c
W ab (ξ − , 0) = P exp − ig dη − A+
c ( η ) t ab ,
0

(3)

where the indices { a, b} are the color components in the adjoint representation of SU(3)
and tc are the generators of the gauge group. P denotes path ordering.
The obvious problem with these deﬁnitions of PDFs for lattice QCD comes from the light-cone separation ξ − . This issue can be addressed by recognizing that Euclidean correlators approach their light-cone counterparts in the short-distance or large-momentum limits. These two limits motivate the pseudo-PDF [27] and LaMET [21,25,26] methods, respectively. The short-distance and large-momentum limits do not commute with taking the ultraviolet (UV) cutoff of the theory to inﬁnity, so both methods involve some perturbative matching between the Euclidean objects and the light-cone PDFs. In particular, for the unpolarized gluon PDF, there are several different multiplicatively renormalizable gluonic correlators which go to the same light-cone limit [53,54]; however, all recent studies have focused on the operator unpol.

Og

(z) = F ti (z)W (z, 0) F ti (0) − Fij (z)W (z, 0) Fij (0),

(4)

as it has a better signal-to-noise ratio and seems to converge to the light-cone PDF more quickly compared to others [41]. Here, the indices i and j sum over only the transverse
(x, y) directions, and z is a spatial separation in the z direction. The preferred helicity gluon operator is structured similarly [55]: ti ij et e
Ohel.
g ( z ) = F ( z )W ( z, 0) F i (0) − F ( z )W ( z, 0) Fij (0).

(5)

This operator, however, has some undesired but removable contamination away from the light-cone limit, which will be discussed more later in this section. Both the pseudo-PDF
and LaMET methods start with lattice matrix elements of these operators, sandwiched between hadron states, with momentum Pz in the z direction: h B (z, Pz ) = ⟨ H ( Pz , S)|Og (z)| H ( Pz , S)⟩,

(6)

where Og (z) denotes either the unpolarized or helicity operator. For the unpolarized matrix elements, we take a spin average, and for the helicity, spin is taken in the z direction.
There are several different ways to extract these matrix elements from lattice data, as will be discussed in the next subsection. The bare matrix elements are multiplicatively renormalizable as [53]
h B (z, Pz ) = ZL (1/a)e−|z|δm h R (z, Pz ),
(7)
where ZL (1/a) renormalizes the logarithmic UV divergences associated with the ﬁnite lattice spacing a, and the exponential term renormalizes the linear divergence associated with the Wilson-line self-energy, δm.
Focusing ﬁrst on the unpolarized gluon PDF in the pseudo-PDF method, the bare matrix elements are typically renormalized via the double ratio scheme to construct the reduced pseudo-Ioffe-time distribution (RpITD):

M(ν = zPz , z2 ) =

h B (0, 0) h B (z, Pz )
, h B (0, Pz ) h B (z, 0)

(8)

https://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

5 of 28

where division by h B (z, 0) removes the renormalization factor, and the h B (0, 0)/h B (z, 0)
term removes the kinematic factors. Here, ν = zPz is the dimensionless and Lorentzinvariant Ioffe time. The RpITD can be matched perturbatively to the MS scheme gluon and quark singlet Ioffe-time distributions (ITDs) via

M(ν, z2 ) =

Z 1

I g (uν, µ2 )
Bgg (uν, z2 µ2 ) +
I g (0, µ2 )
0
#
"
Z 1
IΣ (uν, µ2 ) IΣ (0, µ2 )I g (ν, µ2 )
Bgq (uν, z2 µ2 ) + O(z2 M2H , z2 Λ2QCD ), du
−
I g (0, µ2 )
I g (0, µ2 )2
0
du

(9)

where Bgg and Bgq are the perturbative next-to-leading order (NLO) gluon–gluon and gluon–quark matching kernels described in Refs. [54,56]. We note that some terms were neglected in Ref. [54] and were corrected in the more complete calculation provided in
Ref. [56]. Here, µ2 is the MS scheme renormalization scale, and the ITDs are deﬁned by the Fourier transform of the gluon and quark singlet PDFs

I g (ν, µ2 ) =

1
2

IΣ (ν, µ2 ) =

1
2

and

Z 1
−1

Z 1
−1

dx eixν xg( x, µ2 )

(10)

dx eixν xΣ( x, µ2 ).

(11)

It should be noted that the ITDs at zero are equal to the PDF moments: Ii (0, µ2 ) = ⟨ xi ⟩(µ2 ).
Mixing with the quark arises from operator mixing in the MS scheme. The complicated non-perturbative structure in front of Bgq is due to the normalization M(0, z2 ) = 1 in the ratio scheme. Both Bgg (0, µ2 ) = Bgq (0, µ2 ) = 1, which makes it clear that the perturbative matching relation is consistent with this normalization. In many cases mixing is ignored, as its effect has been found to be negligible compared to current statistical uncertainties in pseudo-PDF studies [33,35,38]. This matching relation has higher-twist effects that come in at O(z2 M2H , z2 Λ2QCD ), which means that only short-distance data should be used in the matching expression to obtain the PDF. It is worth mentioning that normalization of the RpITD means that only xg( x )/⟨ x g ⟩ can be extracted from the methodology as laid out. The momentum fractions can be extracted from independent studies of local operators on the same lattice ensembles. The extracted gluon momentum fractions still exhibit substantial variation across studies, and the uncertainties are much larger than those of phenomenological determinations, which are constrained by the sum rule ∑i ⟨ xi ⟩ = 1.
To obtain a light-cone PDF from lattice data via the pseudo-PDF method, one takes the lattice matrix elements described by Equation (6) at discrete values of the lattice momentum Pz ∈ [0, Pzmax ] at z = 0 and one or more discrete values of z > 0. The RpITD,
M(ν = zPz , z2 ), is constructed via the deﬁnition in Equation (8) at discrete values of ν up to some νmax for each z. In some studies [32,33], Equation (9) is inverted to obtain the ITD
directly at the same discrete values of ν, which also requires some interpolation of the
RpITD between values of ν. Because data for the ITD exist only up to some value νmax , there is an inverse problem in completing the inverse Fourier transform of the gluon ITD
to obtain xg( x, µ2 ). The common solution for gluon PDFs is to constrain parameters for a simple phenomenological model of the PDF, such as x α (1 − x ) β , using a χ2 ﬁt between the ITD produced from the Fourier transform of the model PDF and the lattice ITD. For quark PDFs obtained via the pseudo-PDF method, more sophisticated methods, including
Bayesian and machine learning extractions, have been developed and applied [57–59]. On the other hand, if we consider the cosine transform of the Bgg and Bgq kernels, we can construct matching relations directly between the RpITD and PDFs, as described in Ref. [54],

https://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

6 of 28

sidestepping the need for interpolation. A similar ﬁt can be performed by comparing the
RpITDs produced by the model with the lattice RpITDs, as is performed by the MSULat group [31,35–38]. Bayesian and machine learning methodologies have not been widely explored for this direct-matching relation, as the direct matching is more computationally expensive than evaluating the Fourier transforms. The one- and two-step matching methods are mathematically equivalent, but with real lattice data the interpolation step may introduce some bias. The tradeoff between these two methods could be further explored.
It is important to appreciate that the pseudo-PDF method does not intrinsically impose an unreliable range of x; rather, the reliability and proper estimation of the reliability depend on the method used to solve the inverse problem. Recent studies using Bayesian methods and synthetic data out to values of νmax = 4 suggest that the factorization provides constraints throughout the entire x ≳ 0.2 region of the PDF [60].
The process for the helicity gluon PDF is similar overall but includes a few caveats.
The RpITD is written e
M2
h B (z, Pz )
f
M(ν, z2 ) = H B
,
(12)
Pz Pt h (z, 0) ZL (z/a)
where M H is the mass of the hadron in question, Pt is the temporal momentum, and ZL (z/a) is an extra factor introduced to cancel UV logarithms; it is described in more detail in Ref. [55]. This RpITD contains a known O( M2H /Pz2 ) contamination term, which can be seen by comparing Lorentz decompositions of the Euclidean and light-cone matrix elements [55]. Several methods have been proposed and applied to subtract this contamination [34,57,61], allowing the use of the cleaner, low-momentum data. From the contamination-subtracted RpITD, the rest of the analysis is analogous to that described for the unpolarized PDF, where the kernels for matching described in Equation (9) are replaced by the expressions provided in Ref. [55]; however, current extractions are still too noisy to obtain PDFs directly from the lattice RpITD.
The process in LaMET is somewhat different. At large separations, double-ratio renormalization can introduce non-perturbative effects [43]. This is not an issue in the pseudoPDF method because only short-distance matrix elements should be used; however, longdistance data are required in the LaMET method, so a more sophisticated renormalization scheme is necessary. In particular, hybrid-ratio renormalization is typically used in LaMET
calculations of the gluon PDF; this is deﬁned as follows: h R (z, Pz ) = N

h B (z, Pz , 1/a)
h B (z, Pz , 1/a)
θ
(
z
−
|
z
|)
+
T
θ (|z| − zs ), s
s
ZR (z, 1/a)
h B (z, Pz = 0, 1/a)

(13)

Here, zs is a cutoff length chosen below approximately 0.3 − 0.4 fm, beyond which perturbation theory becomes unreliable. The factors N and Ts are for normalizing, which we usually choose to ﬁx the matrix elements to 1 at z = 0 and to ensure continuity at z = zs , respectively. At short distances, ratio renormalization is used, as can be seen by the division by the zero-momentum matrix elements. When only one lattice spacing is available, the ZR (z, 1/a) factor is taken just to be e−(δm+m0 )|z| , where m0 is the renormalon ambiguity.
This arises in the perturbative calculation for the zero-momentum matrix elements, called the Wilson coefﬁcients, which are deﬁned by
αs C A
C0 (z, µ) = 1 +
2π




 2 2 2γ 
5
z µ e E
3
ln
+
.
6
4
2

(14)

https://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

7 of 28

With one lattice spacing, only the sum δm + m0 can be extracted. The sum, δm + m0 , is then calculated by ﬁtting the natural log of the ratio between the zero-momentum lattice matrix elements and the Wilson coefﬁcient


C0 (z, µ)
(δm + m0 )z + I0 ≈ ln B
,
(15)
h (z, 0)
where I0 denotes a z-independent constant. In more recent studies with multiple lattice spacings, the self-renormalization scheme [44] has been used, which involves the extraction of δm and m0 independently, along with logarithmic terms, lattice spacing dependence, and residual non-perturbative effects from the zero-momentum matrix elements on different ensembles. More details on the exact process are given in recent gluon LaMET
papers [45–47].
The Fourier transform of the renormalized matrix elements deﬁnes what is called the quasi-PDF:
Z
Pz dz izxPz R
xe g( x, Pz ) =
e h (z, Pz ).
(16)
2
2π
( Pt )
In practice, the lattice data at large separation distances are too noisy to perform a direct
Fourier transform. However, it is expected that the matrix elements decay exponentially at long distance, so in modern calculations, physically inspired ﬁt forms [43,62,63] are used to extrapolate the matrix elements out to inﬁnity. Theoretical bounds on the systematic uncertainty associated with these extrapolations have been derived as well [62,63]. The quasiPDF can be matched to the light-cone PDF via a double Fourier transform of Equation (9)
plus a correction term to match between the hybrid-ratio or self-renormalization schemes and the MS renormalization scheme. This is typically written as




dy x µ
x µ
2
x g̃( x, Pz ) =
Cgg
,
, yg(y, µ ) + Cgq
Σ(y, µ2 ) + O
y yPz y yPz
−1 | y |
Z 1

Λ2QCD
x2 (1 − x )2 Pz2

!
.

(17)

The exact kernel for Cgg is written in Refs. [42], while the mixing terms have been ignored so far. It has not been explored whether this term is negligible in the LaMET case given current uncertainties. Similar to the pseudo-PDF methodology, the normalization of the matrix elements also constrains this method to only being able to calculate xg( x )/⟨ x g ⟩.
The LaMET method has the advantage that when the long-distance behavior of the matrix elements can be reliably extrapolated, it provides a fully x-dependent PDF. However,
ΛQCD
the expansion breaks down at large- and small-x when x(1−
> 1. Because of the poor x ) Pz signal-to-noise ratio at large separations and the additional contamination term, the helicity gluon PDF has not yet been extracted via the LaMET method, but the main methodological ﬂow will be analogous when these two issues are resolved.
2.2. Extraction of Lattice Matrix Elements
In lattice QCD, the extraction of the nonlocal hadronic matrix elements deﬁned by
Equation (6) typically comes from the analysis of two-point and three-point correlators.
The two-point correlators are deﬁned as
2pt

CH ( Pz ; tsep ) =

Z

d3 y e−iyPz ⟨0|χ H (⃗y, tsep )χ†H (⃗0, 0)|0⟩,

(18)

where tsep is the Euclidean separation time, Pz is the hadron boost momentum in the z-direction, and χ† (y) is the interpolating operator for the given hadron. These interpolators create and annihilate a tower of states with the same quantum numbers as the hadron of interest. The textbook choices for the nucleon and pion interpolators are
χ†N = ϵabc (d Ta Cγ5 ub )P+ uc and χ†π = uγt γ5 d. Here, C denotes the charge-conjugation

https://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

8 of 28

matrix and P+ projects onto positive-parity states New interpolators with better signalto-noise ratios have been proposed recently in Refs. [64,65], but not yet widely applied to the gluon PDF calculations. Another technique commonly used to improve the signal at large momentum is Gaussian momentum smearing [66]. The three-point correlators are deﬁned by the insertion of the nonlocal gluon operator:
Z

3pt

CH ( Pz , z; tsep , t) =

d3 ye−iyPz ⟨0|χ H (⃗y, tsep )Og (z, t)χ†H (⃗0, 0)|0⟩,

(19)

where tsep is the separation time, and t is the insertion time of the operator. The gluon operator only couples to the quarks via disconnected diagrams, meaning that the threepoint correlators can be constructed explicitly by measuring many two-point correlators and combining them with the vacuum measurements of Og (z, t):
3pt

2pt

2pt

⟨CH ( Pz , z; tsep , t)⟩ = ⟨CH ( Pz ; tsep )Og (z, t)⟩ − ⟨CH ( Pz ; tsep )⟩⟨Og (z, t)⟩.

(20)

This is in contrast to connected quark diagrams, where the quark operators have to be constructed with explicit contractions with the propagators between the source and sink. Disconnected contributions have substantially poorer signal-to-noise ratios than connected contributions, as they are more sensitive to UV ﬂuctuations.
The two-point correlator has an eigenvalue expansion as follows:
∞

CH ( Pz ; tsep ) = ∑ | An |2 e− En tsep ,
2pt

(21)

n =0

where An represents overlap factors between the nth state of the hadron and the interpolators and En is the energy of the nth state. The three-point correlator has a similar expansion:
3pt

CH ( Pz , z; tsep , t) =

∞

∑ An A∗m ⟨ H (m) ( Pz )|Og (z)| H (n) ( Pz )⟩e−Em (tsep −t) e−En t ,

(22)

n,m=0

where | H (n) ( Pz )⟩ is the nth excited state of the hadron. At large values of tsep , assuming that excited-state contamination is small, Equations (21) and (22) can be truncated to only include the ﬁrst one or two states. The simplest methodology to extract matrix elements is by ﬁtting a plateau of the ratio between the three-point and two-point correlators at large tsep , as
C3pt ( Pz , z; tsep , t)
R( Pz , z; tsep , t) =
= h(z, Pz ) + O(e−(E1 −E0 )tsep ).
(23)
C2pt ( Pz ; tsep )
In calculations of the gluon, excited-state contamination causes this ratio to converge slowly, and in certain pathological cases this can give incorrect results at ﬁnite values of tsep [67]. An obvious method to handle this is to truncate the spectral expression in Equations (21) and (22) to n, m = 2 or 3 and ﬁt the resulting models. An,m , En,m , and ⟨ H (m) ( Pz )|Og (z)| H (n) ( Pz )⟩ are taken as parameters, ﬁtted by minimizing the χ2 between lattice correlator data and the models. This can be performed one at a time, starting with the two-point ﬁt, using the overlaps and energies as priors or ﬁxed values for the three-point ﬁt, or one can simultaneously ﬁt the two-point and three-point data. Another method involves constructing summed operators or simply summing the ratios in Equation (23) over the insertion time t. The slope of this sum will approach the desired matrix element at large tsep [68–70]. Finally, the extraction of matrix elements can be recast as a question of extracting eigenvalues and eigenvectors. The most well-known treatment is the aptly named generalized eigenvalue problem (GEVP) [71]. This method can also

https://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

9 of 28

be combined with the summed operators method described before [70,72]. A more recent proposal is the use of the Lanczos algorithm [67,73–75]. Reference [76] explores the relation of Lanczos and GEVP with many other proposed eigenvalue methods for spectroscopy and matrix-element extraction and serves as a good source to explore a variety of these methods.
Three-point correlators of gluonic operators suffer from signiﬁcant excited-state contamination, so two- or multi-state ﬁts and carefully handled eigenvalue methods should be regarded as more reliable than plateau ﬁts. For example, we show a ﬁgure visualizing the two-state-ﬁt quality from an MSULat study of the unpolarized nucleon gluon PDF [38]
in Figure 1. On the leftmost panel, the ratio deﬁned in Equation (23) is plotted for both the lattice data and the bands reconstructed from the two-state ﬁt of the lattice data in tsep /a ∈ [6, 10] to the models deﬁned by truncating Equations (21) and (22) to n, m = 2.
The gray band represents the extracted value of h(z, Pz ) = ⟨ N (0) ( Pz )|Og (z)| N (0) ( Pz )⟩. As one can see, the ratio converges slowly to the extracted matrix elements, so a plateau ﬁt to the ratio at any single value tsep would underestimate the matrix element. In the center and right plots, the ﬁts are recomputed with data in varying ranges: tsep /a ∈ [tmin sep , 10] and max
[6, tsep ], respectively. This demonstrates control of excited-state contamination, as there is max convergence as tmin sep and tsep increase. That is, neglecting the contributions from higherorder states with n, m ≥ 3 at ﬁnite tsep does not affect the extraction of the matrix elements.
a09m310

two-sim fit

RRatio (z  2, Pz= 2)

0.8

two-sim fit

0.6
0.4
0.2
0.0
-0.2

tsep=6

tsep=8

tsep=7

tsep=9

tsep=10
two-sim

-0.4
-4

-2

0

2

4

t - tsep/2

two-sim
4

5

6
tmin sep

7

two-sim
7

8

9

10

11

tmax sep

Figure 1. Example of stability and ﬁt-quality plots for two-state matrix-element ﬁts from Ref. [38].
The gray band shows the extracted value for the ground-state matrix element. The left plot shows the ratio from Equation (23) as a function of t − tsep /2, together with the reconstruction obtained from the ﬁt to the data with tsep /a ∈ [6, 10]. The middle and right plots show extracted matrix max elements when varying the ranges: tsep /a ∈ [tmin sep , 10] and [6, tsep ], respectively. z and Pz in the label are in integer lattice units.

2.3. Discussion of Sources of Uncertainty
Uncertainty in LaMET and pseudo-PDF calculations comes from a variety of sources, which can be separated into statistical and systematic uncertainties. Statistical uncertainty arises from the fact that lattice calculations involve Monte Carlo sampling of observables on top of vacuum gauge conﬁgurations. This is worse in the gluon case due to the fact that gluonic contributions come only from noisy disconnected diagrams, as discussed in the previous section. Systematic uncertainties can be subdivided into multiple categories, including lattice uncertainties, matching (perturbative and higher-twist) uncertainties, and epistemic uncertainties associated with the various choices made in the analysis process. The independent variables associated with the lattice ensembles and kinematics of the initial matrix elements interact in ways that affect both statistical precision and systematic uncertainties. It is important not to conﬂate how various independent variables and analysis choices increase and decrease different statistical and systematic uncertainties depending on the methodology.
Lattice artifacts arise inherently from the discretization of QCD in a ﬁnite box of volume V = L3 × T with lattice spacing a. Lattice-spacing dependence is often taken to be

https://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

10 of 28

O( an ) with n = 1 or 2. This choice of n comes from the fact that most modern lattice actions are “O( a)-improved”, meaning that the discretized action differs from the continuum starting at O( a2 ); however, this only limits measured quantities to a maximum expected accuracy of O( a2 ). Discretized operators and discrete operations (e.g., Fourier transforms) on those quantities may be accurate only up to O( a). The coefﬁcient will depend on the choice of lattice action. Finite-volume effects are often ignored in gluon
PDF calculations as chiral effective theory demonstrates that they are exponentially suppressed by a factor of exp[− Mπ L] [77]. Most modern lattice calculations have Mπ L ≳ 3
and often Mπ L ≳ 4, so uncertainties here are at the percent level. Although not strictly required, lattice calculations are often performed at non-physical quark masses, which reduces statistical noise and speeds up the computation at the cost of some potential bias in the physics. Extrapolations to remove the quark mass dependence are usually paramlat. − Mphys. )n , with n = 1 or 2 [38,47]. Additionally, the effects associated eterized by ( Mπ
π
with setting the number of ﬂavors of sea quarks to at least N f = 2 + 1 should be small in the gluon compared to other sources of uncertainty. One more important lattice-related systematic is gauge link smearing, utilized heavily in gluon calculations to smooth out
UV ﬂuctuations, reducing statistical noise. Too much smearing can bias the results. Different studies use different smearing methods, including hypercubic (HYP) [78], stout [79], and Wilson ﬂow [81]. Wilson ﬂow is also called gradient ﬂow when used as a renormalization scheme [80]. We will use the former throughout this review. HYP and stout smearing are implemented as a ﬁnite number of discrete steps, while Wilson ﬂow is implemented as a continuous “ﬂow-time” variable τ, which has units of length squared. There have not been any detailed comparisons between the different smearing methods and different amounts of smearing. The kinematic variables of hadron momentum, Pz , and operator separation distance, z, both represented in Equation (6), give rise to unique systematics.
Both kinematic variables interact with lattice-spacing effects, as discretization effects are expected to grow at large momentum and shrink at longer distances. These effects can be parameterized by aPz and a/z, respectively [47,82,83]. Most of the traditional lattice artifacts are reasonably understood. Ref. [84] gives many details about these artifacts and lattice actions, for example. Smearing effects and the interplay of discretization effects with kinematic variables still need to be understood better.
Of course, the kinematic variables are well known to contribute to the higher-twist efΛ2

fects in the LaMET and pseudo-PDF methods, as mentioned before with the O( x2 (1−QCD
)
x )2 P2
z

and O(z2 Λ2QCD , z2 M2H ) errors in the matching. The treatment of higher-twist effects as a systematic uncertainty depends on the factorization framework used to relate Euclidean observables to light-cone PDFs. That is, the effects are introduced because the matching relations in Equations (9) and (17) are only accurate up to leading twist. Some quark and phenomenological studies have attempted to remove higher-twist effects in the pseudoPDF method by parameterization [47,82,83,85], but this remains to be explored in latticeonly gluon studies. On the other hand, state-of-the-art LaMET studies are limited to boost momenta of 3 GeV or less. Conservatively, results are considered reliable within
ΛQCD
> 1. These estimates are subjective, x ∈ [0.2, 0.8] or smaller via the criteria x(1−
x ) Pz as ΛQCD is a parameter typically chosen to be in the range of 300 − 500 MeV. Much more work could be performed here to better quantify the reliable region with considerations of higher-twist effects. Truncation of the perturbative matching calculation to ﬁnite order introduces an additional systematic uncertainty. Gluon LaMET and pseudo-PDF matching has only reached NLO accuracy [54–56,86–92]; this could be improved by completing higher loop calculations. Another direction for improvement in perturbative matching is to handle renormalization group resummation [93], leading renormalon resummation [94], and threshold resummation [95–97], as has been performed in the quark case.

https://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

11 of 28

These improvements together act to reduce uncertainty due to scale dependence in the perturbative matching for LaMET. Similar improvements have not been discussed widely in the pseudo-PDF case. Matching systematics, as a whole, are controllable and are incrementally improved as more studies reach higher momentum and smaller lattice spacings; however, they could be better quantiﬁed in both LaMET and pseudo-PDF studies.
Finally, epistemic uncertainties arise due to a variety of methodological choices in the analysis pipeline, which makes these uncertainties difﬁcult to quantify in the ﬁnal results. The sources of epistemic uncertainties discussed most often include the method used to solve the inverse problem in the pseudo-PDF case and the extrapolation models in the LaMET case. Both uncertainties arise because inverse Fourier transforms (or inverse matching) must be computed from a limited set of data. As discussed in Section 2.1, gluon pseudo-PDF studies have been limited to quite simple models and, as such, more sophisticated methods need to be explored [57–59]. Obtaining larger-momentum data also reduces this uncertainty, as the large-ν constraints make the inverse problem less illposed. In the LaMET case, the recent asymptotic forms should only introduce uncertainty at the level of “just a few percent” [63], but large-z data is quite noisy, and these new extrapolation forms have not been widely explored yet. The choice to ignore quark mixing, which is made in many of the gluon PDF studies, also brings uncertainty. Mixing comes in only at NLO and is smaller than the purely gluonic NLO matching contribution because of the color factor CF versus C A , so it is generally small compared to other sources of statistical and systematic error. Future precision studies must address this, though.
Another potential source of epistemic uncertainty comes from matrix-element extraction.
As discussed in the previous section, extraction of the matrix elements from correlators is non-trivial and, if treated improperly, can give rise to excited-state contamination in the results. However, carefully checked two-state ﬁts and eigenvalue methods [67,70–76]
are regarded as quite reliable. Aside from these widely discussed sources of epistemic uncertainty, the different renormalization methods covered in Section 2.1 have not been compared directly, and the two-step versus one-step matching methods in the pseudoPDF method may cause differences in the results. The one-step method may be preferable because it avoids interpolation-related bias. Finally, the choice of how the O( M2H /Pz2 ) contamination is handled in the helicity gluon PDF could be a source of epistemic uncertainty and is a major hurdle that has not been fully tackled. Overall, although epistemic uncertainties are difﬁcult to quantify, the two most concerning sources in the two methods have been tackled in the quark case and, as such, should be tacked in the gluon case in upcoming studies as large-z and large-Pz precision increases and helps to rule out poor model choices. Other sources are regarded as small or under control.
To summarize, statistical and systematic uncertainties need to be carefully separated.
The independent variables associated with the lattice setup and kinematics give rise to uncertainties in multiple categories. It is perhaps most informative to give a concrete example. The lattice momentum, Pz , is associated with poorer statistical precision and O( aPz )
“momentum discretization” effects. However, Pz suppresses higher-twist effects in LaMET, increasing the reliable range of LaMET PDFs. Pseudo-PDF factorization is reliable at all values of Pz , but having more precise large-Pz improves the precision of inverse-problem solutions [59]. Finally, large-Pz lattice correlator data often have more excited-state contributions, which can contaminate the extracted matrix elements if not handled carefully.
This exempliﬁes the challenges faced in attempting to simultaneously improve the statistical and systematic precision in both methodologies. Despite these challenges, considerable effort has been devoted to understanding and reducing statistical and systematic uncertainties in lattice determinations of gluon PDFs from the lattice, as will be discussed in the next section.

https://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

12 of 28

3. Gluon PDF Results
In this section, we will cover the history of unpolarized and polarized gluon PDFs extracted from the Euclidean correlators deﬁned in Equations (4)–(6). The main challenge in extracting gluon PDFs is the poor signal-to-noise ratio in the disconnected diagrams needed to extract the ground-state hadronic matrix elements of the operators. Considerable effort has been devoted to obtaining the ﬁrst gluon-PDF results and subsequently reducing their systematic uncertainties. Table 1 summarizes all the full calculations of unpolarized gluon PDFs for the pion and proton, along with the ﬁrst published work toward obtaining a helicity gluon PDF in the proton. These gluon PDF studies use a variety of different lattice spacings, pion masses, fermion actions, and number of ﬂavors, which give rise to many different competing statistical and systematic effects, which need to be considered when comparing the results of these studies. Many of the studies use relatively coarse lattice spacings compared to state-of-the-art quark calculations [62,98–100], and the pion masses are nearly all heavier than physical. Only a handful of studies [38,45,47]
have attempted continuum extrapolations, and only two studies have extrapolated to the physical pion mass [38,47]. All studies use a signiﬁcant amount of gauge link smearing compared to quark studies, which commonly only have one step of HYP. Refs. [32,61] attempt to remove the smearing effects with a zero-ﬂow-time extrapolation, and in Ref. [46]
it is suggested that self-renormalization seems to remove the effects of Wilson ﬂow comfortably within one standard deviation when either τ or τ/a2 is taken to be a constant. In the next subsection, we will cover the unpolarized gluon PDF studies in more detail.
Table 1. Summary of lattice calculations of gluon PDFs. The ﬁrst column gives the reference number for each study. The PDF column describes which PDF (unpolarized or polarized) and which hadron is being studied. The lattice-details column provides four pieces of information for each study, describing the fermion action, number of ﬂavors N f , approximate lattice spacing(s) a, and approximate pion mass(es) Mπ . The method column states whether the pseudo-PDF or LaMET method was used and which renormalization scheme is used. The ﬁnal column describes the type of gauge link smearing used and the number of steps or ﬂow times.

PDF

Lattice Details

Method

Link Smearing

MSULat’20 [31]

g p ( x )/⟨ x p ⟩

Clover-to-HISQ
Nf = 2 + 1 + 1
a ≈ 0.12 fm
Mπ ≈ 310–690 MeV

Pseudo-PDF
Double ratio

HYP
5 steps

MSULat’21 [35]

gπ ( x )/⟨ x π ⟩

Clover-to-HISQ
Nf = 2 + 1 + 1
a ≈ 0.12–0.15 fm
Mπ ≈ 220–690 MeV

Pseudo-PDF
Double ratio

HYP
5 steps

HadStruc’21 [32]

g p ( x )⟨ x p ⟩

Wilson-clover
Nf = 2 + 1
a ≈ 0.09 fm
Mπ ≈ 360 MeV

Pseudo-PDF
Double ratio

Wilson ﬂow
τ/a2 = 1–3.8

Clover-to-HISQ
Nf = 2 + 1 + 1
a ≈ 0.09–0.15 fm
Mπ ≈ 220–690 MeV

Pseudo-PDF
Double ratio

HYP
5 steps

Pseudo-PDF
Modiﬁed single ratio

Wilson ﬂow
τ/a2 = 1–3.8

Reference

MSULat’22 [38]

HadStruc’22 [61]

g p (x)

f ν, z2 )
⟨ x p ⟩M(

Wilson-clover
Nf = 2 + 1
a ≈ 0.09 fm
Mπ ≈ 360 MeV

https://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

13 of 28

Table 1. Cont.

Reference

PDF

ETMC’23 [33]

g p (x)

Lattice Details

Method

Link Smearing

Twisted-mass
Nf = 2 + 1 + 1
a ≈ 0.09 fm
Mπ ≈ 260 MeV

Pseudo-PDF
Double ratio

Stout
10–20 steps

MSULat’24a [40]

gπ ( x )

Clover-to-HISQ
Nf = 2 + 1 + 1
a ≈ 0.12–0.15 fm
Mπ ≈ 220–690 MeV

Pseudo-PDF
Double ratio

HYP
5 steps

MSULat’24b [41]

g p ( x )/⟨ x p ⟩

Clover-to-HISQ
Nf = 2 + 1 + 1
a ≈ 0.12 fm
Mπ ≈ 310–690 MeV

LaMET
Ansatz hybrid ratio

HYP and Wilson
5 steps and τ/a2 = 3

g p ( x )/⟨ x p ⟩

Clover-to-HISQ
Nf = 2 + 1 + 1
a ≈ 0.12 fm
Mπ ≈ 310–690 MeV

LaMET
Hybrid-ratio

HYP and Wilson
5 steps and τ/a2 = 3

g p ( x )/⟨ x p ⟩

Clover-to-HISQ
Nf = 2 + 1 + 1
a ≈ 0.09–0.15 fm
Mπ ≈ 310 MeV

LaMET
Hybrid-Self

Wilson ﬂow
τ/a2 = 3

LPC’25 [47]

g p ( x )/⟨ x p ⟩

Wilson-clover
Nf = 2 + 1
a ≈ 0.05–0.11 fm
Mπ ≈ 135–320 MeV

LaMET
Hybrid-Self

HYP
10 steps

MSULat’25c [46]

g p ( x )/⟨ x p ⟩

Clover-to-HISQ
Nf = 2 + 1 + 1
a ≈ 0.09–0.15 fm
Mπ ≈ 310–690 MeV

LaMET
Hybrid-Self

Wilson ﬂow
τ/a2 = 1–5

MSULat’25a [42]

MSULat’25b [45]

3.1. Unpolarized
The ﬁrst attempt to study nonlocal gluon operators with the goal of extracting a gluon
PDF was Ref. [101]; however, this was extremely preliminary and demonstrated that the signal-to-noise ratio of the operator was very poor. Additionally, they used a nonlocal generalization of the gluonic energy–momentum tensor, which turned out not to be multiplicatively renormalizable [88]. Calculations using either LaMET or the pseudo-PDF
method were not feasible until the authors of Ref. [54] deﬁned the new operator in Equation (4), which has a much better signal-to-noise ratio [41] and fewer higher-twist effects than other previously proposed operators. The ﬁrst pseudo-PDF studies using this operator began to appear soon after for both the proton [31–33,38] and the pion [35]. Starting with the pion, the study in [35] was performed with the typical MSULat setup, shown in
Table 1, focusing on the two larger lattice spacings a ≈ 0.12 and 0.15 fm. The main results for this study are shown in Figure 2. The left plot shows that the results from different lattice spacings and pion masses are all statistically consistent, possibly indicating that the extracted PDF depends more strongly on lattice spacing than on pion mass. On the right, it can be seen that the lattice result is consistent with results from the Dyson–Schwinger equation (DSE) [102] and JAM [103] at x ≳ 0.2, while xFitter [104] is in some tension with the other results. Different phenomenological extractions likely differ because of the

https://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

14 of 28

lack of gluon data in the pion, and although early lattice results favor the JAM and DSE
determinations, the coarse lattice spacing and non-physical pion mass prevent strong conclusions from being made. There have not been substantial updates on the gluon PDF
in the pion since this early work, aside from the inclusion of lattice data into global ﬁts, which will be discussed in Section 4. Additional studies at higher statistical and systematic precision are certainly needed in the pion case.

Figure 2. (Left) Comparison of the extracted pion gluon PDF across several lattice spacings and
(right) of the a ≈ 0.12 fm, Mπ ≈ 220 MeV PDF with phenomenological results from JAM [103], xFitter [104], and an extraction based on the DysonSchwinger equation [102]. Figure taken from
MSULat’21 [35].

Focusing on the three most recent nucleon studies, which correspond to the most upto-date analyses from the HadStruc [32], Extended Twisted Mass (ETMC) [33], and MSULat [38] collaborations, it is important to note that the three different studies each involve choices which affect the systematics of the ﬁnal PDFs. Each group uses different fermion actions, numbers of ﬂavors, lattice spacings, and pion masses, as described in the third column of Table 1. Each study uses a different matrix-element extraction method, with ETMC
opting for the older plateau ﬁt methodology, MSULat using two-state ﬁts, and HadStruc using the summed GEVP method. HadStruc and ETMC match the RpITD to the ITD, then
ﬁt a parameterization of the PDF using the ITD data, while MSULat ﬁts the PDF parameters directly from the matching between the PDF and RpITD. It is unknown whether this distinction has a signiﬁcant effect on the results. The fermion actions and number of ﬂavors likely make a small impact on the results of gluonic quantities, but the pion mass and lattice spacing could still affect the results. An important note is that MSULat uses three lattice spacings and three pion masses to complete a physical-continuum extrapolation. Additionally, each group uses different gauge link smearing techniques, which are not directly comparable. HadStruc attempts to extrapolate to zero ﬂow time, which should remove the effects. The ETMC study is also the only study to use lattice data to handle the quark mixing terms in the matching, shown in Equation (9), but Figure 16 of
Ref. [33] shows the effect of mixing to be much smaller than statistical uncertainties. With

https://doi.org/10.3390/particles0000000

Version November 20, 2026 submitted to Particles

15 of 28

all of these systematics in mind, we compare the pseudo-PDF studies alongside several phenomenological ﬁts on the left side of Figure 3. Here, the MSULat physical continuum and a ≈ 0.09 fm Mπ ≈ 310 MeV PDFs are both shown. From this plot, it can be seen that the HadStruc and ETMC gluon PDFs are highly consistent with each other, while the
MSULat PDFs are slightly larger above x ≳ 0.5. A possible

<!-- PDF text truncated by scrapem max_pdf_chars. -->

## Notes

- 自動収集された未処理ノート。正式ノート化する前に内容と出典を確認する。
