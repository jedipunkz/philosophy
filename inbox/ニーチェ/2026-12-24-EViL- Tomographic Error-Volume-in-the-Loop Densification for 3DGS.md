---
source: "https://arxiv.org/abs/2612.39566v1"
title: "EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS"
author: "Florian Hahlbohm, Linus Franke, Lukas Radl, Darius Rückert, Tim Weyrich, Martin Eisemann, Marcus Magnor"
year: "2026"
publication: "arXiv preprint / cs.CV"
download: "https://arxiv.org/pdf/2612.39566v1"
pdf: "https://arxiv.org/pdf/2612.39566v1"
captured_at: "2026-12-24T05:45:57Z"
updated_at: "2026-12-24T05:45:57Z"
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

# EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS

- 著者: Florian Hahlbohm, Linus Franke, Lukas Radl, Darius Rückert, Tim Weyrich, Martin Eisemann, Marcus Magnor
- 年: 2026
- 掲載情報: arXiv preprint / cs.CV
- 情報源: [arxiv](https://arxiv.org/abs/2612.39566v1)
- ダウンロード: https://arxiv.org/pdf/2612.39566v1
- PDF: https://arxiv.org/pdf/2612.39566v1

## Obsidian Links

- 研究動向: [[ニーチェ-現代研究動向]]
- キーワード: [[ニーチェ]]
- 関連分野: [[近代哲学]]
- 関連分野: [[実存主義]]
- 関連分野: [[ニヒリズム]]
- 関連タグ: #近代哲学 #実存主義 #ニヒリズム

## Abstract

Densification decides where the primitives of a radiance field are spent, yet 3D Gaussian Splatting (3DGS) still places them by heuristics on existing primitives. Error maps show where a reconstruction is wrong, but not at what depth along the pixel rays. Computed tomography (CT) resolves the same ambiguity for X-ray projections by reconstructing a volume from many views. We introduce EViL, a densification method that follows this idea by maintaining a tomographically reconstructed 3D error volume in the loop. The error volume is fitted to the per-pixel training loss of every iteration. Gaussians are then densified according to the error the volume projects onto them and their positional gradients. At equal primitive budgets, EViL improves over 3DGS-MCMC and per-pixel error-aware densification. This in-the-loop reconstruction is enabled by Lagrangian-CT, a new cone-beam CT framework with exact ray integration of ellipsoidal primitives, a sorting-free tile-based differentiable renderer, and a physically-plausible detector model for real scanners. Lagrangian-CT improves on the state of the art on synthetic sparse-view scans in about two minutes per volume. On real scans, it outperforms NeAT by more than 1 dB with sparse views at a quarter of its training time and matches it with limited angles.

## PDF Text

EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS
Florian Hahlbohm1
Linus Franke2
Lukas Radl3
Darius Rückert4
5,6
1
Tim Weyrich
Martin Eisemann
Marcus Magnor1,7
1 TU Braunschweig

2 University of Würzburg

5 FAU Erlangen-Nürnberg

3 Graz University of Technology

6 University College London

4 Voxray

7 University of New Mexico

arXiv:2612.39566v1 [cs.CV] 23 Dec 2026

https://fhahlbohm.github.io/evil

Figure 1. EViL keeps an error volume in the loop of a 3D Gaussian Splatting [28] optimization. Left: the error map of each rendered view, i.e., its per-pixel training loss, serves as a projection of a 3D error density, which Lagrangian-CT reconstructs online. Densification then copies the Gaussians onto which the error volume projects the most error. Right: Lagrangian-CT integrates its primitives exactly along rays, calibrates the geometry and photometry of real scanners automatically, and reconstructs a volume within minutes. It reaches state-of-the-art quality on the real scans of NeAT [51] (top, held-out projection) and the synthetic benchmark of R2 -Gaussian [67] (bottom, volume slice).

Abstract

sparse-view scans in about two minutes per volume. On real scans, it outperforms NeAT by more than 1 dB with sparse views at a quarter of its training time and matches it with limited angles.

Densification decides where the primitives of a radiance field are spent, yet 3D Gaussian Splatting (3DGS) still places them by heuristics on existing primitives. Error maps show where a reconstruction is wrong, but not at what depth along the pixel rays. Computed tomography (CT) resolves the same ambiguity for X-ray projections by reconstructing a volume from many views. We introduce EViL, a densification method that follows this idea by maintaining a tomographically reconstructed 3D error volume in the loop. The error volume is fitted to the per-pixel training loss of every iteration.
Gaussians are then densified according to the error the volume projects onto them and their positional gradients. At equal primitive budgets, EViL improves over 3DGS-MCMC
and per-pixel error-aware densification. This in-the-loop reconstruction is enabled by Lagrangian-CT, a new conebeam CT framework with exact ray integration of ellipsoidal primitives, a sorting-free tile-based differentiable renderer, and a physically-plausible detector model for real scanners.
Lagrangian-CT improves on the state of the art on synthetic

1. Introduction
Explicit primitive-based radiance fields such as 3D Gaussian
Splatting (3DGS) [28] reconstruct a scene from posed images by optimizing a set of primitives with a differentiable rasterizer. Since the structure-from-motion points used for initialization are typically too sparse, the set of primitives must grow during optimization. The densification strategy decides where the available primitives are spent and thus which parts of the scene are reconstructed well. The adaptive density control of 3DGS clones and splits primitives with large screen-space positional gradients [28], and 3DGSMCMC [29] relocates low-opacity primitives to the positions of high-opacity ones. Both criteria are heuristics on existing primitives and only loosely tied to where the reconstruction is wrong. Recent work shows that a fixed primitive budget is
1

spent better when the image error guides placement [3, 26].
We instead reconstruct the image error as an explicit 3D
volume in every optimization iteration and let it decide which
Gaussians are densified (Fig. 1).
The image error is the most direct evidence of where a reconstruction is wrong, but an error map is two-dimensional and leaves open where along its pixel rays the error lies.
Prior work resolves this ambiguity with an external depth estimate for the rays of a single view [3], by triangulating error regions from two views [40, 59], or by attributing the error to the primitives that rendered the pixels [26, 41, 48, 49].
Computed tomography (CT) resolves the same ambiguity for X-ray projections by reconstructing a volume from many views. Franke et al. [19] pioneered the transfer of this principle to rendering errors for completing point clouds, with the error volume reconstructed in a separate stage by a neural tomography method [51].
We address two obstacles that stand between such an error volume and the densification of 3DGS. First, an error map is not a true projection. An X-ray accumulates attenuation along its entire path, whereas 3DGS, despite compositing its primitives like a volume, mostly reconstructs opaque surfaces, so the error of a pixel typically originates at the surface it sees. Second, to be used in the loop, i.e., in every iteration of a 3DGS optimization that takes only minutes [24], the tomographic reconstruction must be as fast as the rasterizer.
We present EViL, which keeps an error volume in the loop of a 3DGS optimization by treating the per-pixel training loss of every iteration as its projection, at the cost of one additional rendering and backward pass (Fig. 1, left). Since an error map is not a true projection, a surface weighting concentrates the reconstructed error around the rendered surface. Within a fixed budget, Gaussians that no longer contribute are relocated next to Gaussians selected by the error the volume projects onto them and by their positional gradient, replacing the opacity of 3DGS-MCMC [29] and the learned per-Gaussian confidence of Hofer et al. [26]. As a separate model with its own capacity, the error volume adds no parameters to the Gaussians and leaves their training loss unchanged. Reconstructed from all training views, it projects onto each Gaussian the error of every view that sees it. At equal primitive budgets on Mip-NeRF 360 and Zip-NeRF,
EViL clearly improves on 3DGS-MCMC and is ahead of or tied with the concurrent work of Hofer et al. on every metric.
We thus see error volumes as a promising direction toward heuristics-free densification, in which a reconstruction of the error decides where primitives are needed.
For the second obstacle, Gaussian-based tomography methods come closest to the required speed, but none is both fast and exact, as the error volume during reconstruction requires. Most CT approaches [8, 45, 67] use the local affine approximation of EWA splatting [69], which treats the diverging rays through a primitive as parallel. Closed-form

integration along rays relies either on ray tracing [10, 14], which is slower than rasterization, or on rasterizers [54, 56,
58] with approximate bounding, culling, and clipping. We therefore propose Lagrangian-CT, to our knowledge the first
Gaussian-based cone-beam CT framework whose renderer is fast and exact in all of these steps.
Named after the Lagrangian view of particle methods,
Lagrangian-CT represents the volume with ellipsoidal primitives of constant, Epanechnikov, or truncated Gaussian density falloff and integrates each in closed form within its support. Since optical depth is additive, a tailored tile-based rasterizer renders them without depth sorting. Primitives are initialized inside the object’s visual hull with backprojected densities, so unlike R2 -Gaussian [67] and its successors,
Lagrangian-CT requires no analytical reconstruction. For robustness on real scans, which deviate from the ideal projection model, we extend the learned camera models of
NeAT [51] and PPISP [16] to learn source intensity drift, flat-field offsets, beam hardening, and the detector pose jointly with the volume (Fig. 1, right). Beyond error volumes,
Lagrangian-CT reconstructs a volume within minutes, improves on the state of the art on synthetic sparse-view scans, and on real scans outperforms NeAT with sparse views and matches it with limited angles. We contribute:
• the tomographic reconstruction of a 3D error volume from the per-pixel training loss of 3DGS, with a surface weighting for mostly opaque scenes,
• EViL, which reconstructs this error volume online, i.e., in the loop of the 3DGS optimization, and uses it as the error signal of a budgeted, relocation-based densification,
• Lagrangian-CT, a cone-beam CT framework that integrates ellipsoidal primitives with three density falloffs exactly along rays in a tile-based differentiable renderer,
• a physically-plausible detector model that calibrates the geometry and photometry of real scanners jointly with the volume, for state-of-the-art CT reconstruction.
The code of EViL and Lagrangian-CT is on our project page.

2. Related Work
Tomographic Reconstruction Cone-beam CT recovers a volume of attenuation coefficients from X-ray projections.
Analytical methods such as FDK [18] degrade quickly with sparse or limited-angle acquisitions, which iterative methods address with algebraic reconstruction [2] and regularization [52]. Following Neural Radiance Fields [42], neural methods represent the volume implicitly and optimize it by differentiable rendering [9, 51, 65, 66]. Among primitivebased methods, X-Gaussian [8] renders view-independent
Gaussians for X-ray view synthesis, R2 -Gaussian [67] corrects the integration bias of splatting while keeping its affine approximation, FaCT-GS [45] speeds up its kernels, and further variants add priors for very sparse views [34, 36].
Vol3DGS [54] and Exact-GS [58] instead integrate untrun2

cated Gaussians along rays in closed form, and X-Field [56]
uses constant-density ellipsoids as EVER [39] does for emissive media, but their rasterizers keep the screen-space bounds and culling of splatting and do not clip the integrals along rays. Radioactive 3DGRT [10] evaluates the closed form of the Gaussian with ray tracing, and Condor et al. [14] ray trace compactly supported kernels for scattering and emissive media. Lagrangian-CT integrates primitives of three compactly supported density falloffs in closed form and bounds, culls, and clips them exactly in a rasterizer, so every projection is that of a single consistent 3D density. It also starts from a visual hull instead of an analytical reconstruction.

ance Meshes [40] inserts a vertex where the rays through a tetrahedron from its two highest-error views approximately intersect. ConeGS [3] inserts Gaussians along the viewing cones of high-error pixels at the depth of a pre-trained InstantNGP [43] proxy, and the Augmented Radiance Field [61]
fits supplementary Gaussians to the residual of each view after training and lifts them with the rendered depth. Eulerian GS [46] samples Gaussians from a learned placement density whose gradient is estimated through the radiance field. Closest to our work, VET [19] reconstructs an error volume tomographically from the error images of a neural point-based renderer [50] to complete its point cloud, running NeAT [51] in a separate stage up to three times a scene.
EViL instead fits a primitive-based error volume jointly with the radiance field in every iteration, which the speed of
Lagrangian-CT makes possible. A surface weighting adapts the reconstruction to mostly opaque scenes, whose error maps are not true projections. Unlike the placement density of Eulerian GS, the error volume is a tomographic reconstruction of the per-pixel loss itself and needs no gradient through the radiance field. Unlike LPM and Radiance Meshes, it aggregates the error maps of all views instead of pairs, and unlike ConeGS, it needs no pre-trained proxy.

Calibration of Real Scans As real scans deviate from the ideal projection model, NeAT [51] refines the projection geometry and learns a tone mapper jointly with its neural volume. Thies et al. [55] compensate patient motion by gradient-based optimization with analytical derivatives of the backprojection, and Choi et al. [11] attribute the streak artifacts of splat-based CT to pose errors rather than to view sparsity and refine per-projection poses jointly with the
Gaussians. To reduce metal artifacts, splat-based methods further add a polychromatic forward model [13] and encode the energy-dependent attenuation of each Gaussian in a compact material parameter [12]. Lagrangian-CT calibrates the scanner rather than the materials, with one physicallyplausible component each for a single rigid detector pose, source intensity drift, flat-field offsets, and beam hardening.

3. Preliminaries
We recall the image formation of 3DGS and cone-beam CT, on which Lagrangian-CT (Sec. 4) and EViL (Sec. 5) build.
Gaussian Splatting 3DGS [28] represents a scene with a set of anisotropic 3D Gaussians, each with a mean 𝝁, a covariance 𝚺 = RSS⊤ R⊤ parametrized by a rotation R and scales S = diag(s), an opacity 𝑜, and a view-dependent color c. A tile-based rasterizer projects the Gaussians to the image plane [69] and alpha-composites them front to back,

Densification in Gaussian Splatting The adaptive density control (ADC) of 3DGS [28] clones and splits Gaussians by their accumulated screen-space positional gradients. Subsequent work revisits this criterion with absolute per-pixel gradients [62, 64], pixel-aware weighting [17, 21, 68], per-pixel error attribution [49], error counts or importance aggregated over several views [30, 48], edge or color cues [15, 31], importance scores for a fixed budget [41], or the saddle-point structure of the loss [57]. EDGS [32] reduces densification by triangulating dense matches for a better initialization.
Pruning removes Gaussians that contribute little, scored by their blending weights [17, 44], by the sensitivity of the loss to their parameters [25], or by multi-view consistency [48].
3DGS-MCMC [29] works at a fixed budget and relocates
Gaussians to positions sampled from existing ones proportional to their opacity. The concurrent work of Hofer et al. [26] keeps this budget but relocates Gaussians by their maximum blending weight and samples sources by absolute gradients and a learned per-Gaussian confidence. EViL is closest to Hofer et al. and adopts their relocation and color initialization, but takes its error signal from the error volume.

C=

𝑁
∑︁
𝑖=1

𝛼𝑖 𝑇𝑖 c𝑖 ,

𝑇𝑖 =

𝑖−1
∏︂

(1 − 𝛼 𝑗 ),

(1)

𝑗=1

where 𝛼𝑖 is the opacity of the 𝑖 th of the 𝑁 depth-sorted
Gaussians multiplied by its projected 2D Gaussian evaluated at the pixel, and 𝑇𝑖 is the transmittance in front of it. The
Gaussians are optimized by minimizing the loss
L = (1 − 𝜆) L1 + 𝜆 LD-SSIM

(2)

between rendered and training images, with 𝜆 = 0.2. During optimization, adaptive density control (ADC) [28] clones and splits Gaussians with large positional gradients and prunes those with low opacity. 3DGS-MCMC [29] instead bounds the number of Gaussians by a budget 𝑁max . Gaussians whose opacity has fallen below a threshold are not pruned but relocated to the positions of Gaussians sampled proportional to their opacity, and the model grows by 5% toward the budget in the same way. Position noise and regularizers on opacity and scale keep the Gaussians exploring.

Lifting the Error to 3D Instead of scoring existing primitives, a second line of work estimates in 3D where primitives are needed. LPM [59] intersects the viewing cones of matched high-error regions in pairs of views, and Radi3

line integral L

density falloff f

1.0
0.5
0.0

0

1

2

3

1
0

0

distance to the center (σ of the Gaussian)
(︁
)︁
Falloff
𝑓 ∥x′ ∥ 2
𝑐
Constant
Epanechnikov
Gaussian

1
1 − ∥x′ ∥ 2 /7
(︁
)︁
exp − ∥x′ ∥ 2 /2

Exact Line Integrals Inserting Eq. (4) into Eq. (3), the optical depth of a ray is the sum of the line integrals through all primitives it intersects. In local coordinates, the ray is x′ (𝑡) = o𝑖′ + 𝑡d𝑖′ with d𝑖′ = S𝑖−1 R⊤𝑖 d, and we parametrize it by the local arc length 𝑠 measured from its point closest to the origin, at squared distance 𝑟 2 . Since √
∥x′ ∥ 2 = 𝑟 2 + 𝑠2 , the ray leaves the support at ±ℎ with ℎ = 𝑐 − 𝑟 2 , and the contribution of the primitive is
∫ ℎ
𝜎𝑖
2
2
𝜏𝑖 (r) = ′ 𝐿 (𝑟 ), 𝐿 (𝑟 ) =
𝑓 (𝑟 2 + 𝑠2 ) d𝑠, (5)
∥d𝑖 ∥
−ℎ

2

1
7
2 ln 255

1

2

3

closest ray distance r
𝐿 (𝑟 2 )
2ℎ
4ℎ3 /(3𝑐)(︂
√ )︂
√
2
2 𝜋 𝑒 −𝑟 /2 erf ℎ/ 2

Figure 2. Lagrangian-CT primitives of equal covariance and total mass. Top: density falloffs 𝑓 (Eq. (4), left) and their exact line integrals 𝐿 over the closest distance 𝑟 between ray and center
(Eq. (5), right). The Gaussian concentrates the most optical depth at the center, the constant √
falloff the least. Bottom: definitions with support cutoff 𝑐 and ℎ = 𝑐 − 𝑟 2 .

where 𝐿 has a closed form for each falloff (Fig. 2). Note that the truncated Gaussian is integrated only inside its cutoff ellipsoid, so the rendered optical depth is the exact projection of a consistent 3D density, in contrast to the image-space truncation of 3DGS. We also clip each ray to the depth range
[𝑧 near , 𝑧far ] of the camera and, on the synthetic benchmark, to the bounding box of the reconstruction volume, so that no density is placed where the metric cannot see it. The clipped arc lengths become the integration bounds of Eq. (5), and the segment integrals and their derivatives with respect to 𝑟 2
and both bounds are given in Sec. A.

Cone-Beam CT An X-ray source and a flat detector rotate around an object, and each projection measures the intensity 𝐼
that reaches a detector pixel. Following the Beer-Lambert law, the measured intensity relates to the attenuation coefficients
𝜌(x) of the volume along the ray r(𝑡) = o + 𝑡d from the source o to the pixel as
∫
𝐼
𝜏(r) = − log =
𝜌(r(𝑡)) d𝑡,
(3)
𝐼0

Rendering Lagrangian-CT renders with a tile-based rasterizer whose pipeline follows Faster-GS [24] but, owing to the additivity of Eq. (3), requires no depth sorting. Since optical depth accumulates without early termination, every emitted instance has to be processed, which makes the exact per-tile culling of StopThePop [47] more important than in alpha blending. We test tiles against the exact silhouette ellipse of each cutoff ellipsoid, computed as in Gumhold [22].
Following Mip-Splatting [63], we dilate every primitive by the pixel footprint at its depth while preserving its total mass, and the same filter bounds the scales from below during optimization. The rasterizer is described in full in Sec. A.2.

where 𝐼0 is the intensity without any object and 𝜏 the optical depth of the ray. In a pinhole camera model, the source is the camera center and the detector the image plane, so a projection is an image of optical depths. Unlike Eq. (1),
Eq. (3) is a sum of independent contributions, so the order in which primitives are processed does not matter.

4. Lagrangian Cone-Beam CT
Lagrangian-CT reconstructs the attenuation volume with ellipsoidal primitives by gradient descent on the difference between rendered and measured optical depths, and renders them exactly and fast enough for the loop of Sec. 5.

4.2. Optimization
We minimize the loss of Eq. (2) between rendered and measured optical depths of a random training projection per iteration. The D-SSIM term helps the early placement of primitives but blurs fine density variations later, so we disable it after densification. To suppress streak artifacts in sparse-view settings, we add the 3D total variation regularizer of R2 -Gaussian [67] on the density field, which we evaluate on a random 323 voxel patch of a 2563 grid over the scene’s bounding box. A CUDA kernel voxelizes the primitives into the patch and back-propagates through it. Densification follows ADC [28], with the densities of splits adjusted to preserve the optical depth through their centers. Primitives are pruned by their opacity equivalent 1 − exp(−𝜎𝑖 ℓ𝑖 ), with
ℓ𝑖 the line integral of 𝑓 along the largest axis, which makes the thresholds independent of the falloff. Learning rates of the primitives decay exponentially by one order of magnitude over the 30k iterations (see Sec. A).

4.1. Ellipsoidal Primitives
Representation Each primitive 𝑖 has a mean 𝝁𝑖 , a rotation
R𝑖 stored as a quaternion, scales s𝑖 stored as their logarithms, and a density 𝜎𝑖 stored as its logarithm. With the local coordinates x′ = S𝑖−1 R⊤𝑖 (x − 𝝁𝑖 ), its density is
(︂
)︂
𝜌𝑖 (x) = 𝜎𝑖 𝑓 ∥x′ ∥ 2 ,
(4)
where the density falloff 𝑓 has compact support ∥x′ ∥ 2 ≤ 𝑐
(Fig. 2), with constant density inside the ellipsoid as in
EVER [39], an Epanechnikov kernel [14] with unit covariance, or a Gaussian of the same covariance truncated at 1/255
as in 3DGS. Scales are the semi-axes of the ellipsoid for the constant falloff and standard deviations otherwise.
4

1
0

0

1

2

rendered optical depth τ

3

5
0

in the preprocess backward kernel. Both the photometric and the geometric calibration are fused into the renderer’s
CUDA kernels at little measurable cost (see Sec. A).

q (10−3 )

identity learned

2

detector v

g(τ )

3

5. Error Volumes in the Loop

detector u

Figure 3. Detector model (Eq. (6)) learned on the pepper scan of
NeAT [51]. Left: the beam hardening response 𝑔 from rendered to measured optical depth. Its unit slope at 𝜏 = 0 keeps the density scale calibrated, and it falls below the identity for strongly attenuating rays. Right: the flat-field offset 𝑞.

EViL optimizes two models concurrently: the 3DGS model and an error volume, a Lagrangian-CT model with the truncated Gaussian falloff that is fitted to the per-pixel errors of the 3DGS model in the training views (Fig. 1). In every iteration, the rendered image is compared with its training image, and the resulting error map updates the error volume
(Sec. 5.1). Both models are densified in the same steps, the error volume by a relocation scheme of its own and the 3DGS
model by the error volume (Sec. 5.2).

Initialization We draw points from a scrambled Sobol sequence inside the bounding box and keep those inside the visual hull [33], i.e., points that project onto the object in every training view after an air-offset and noise threshold, until
50k survive. Their densities are set to the unfiltered backprojection of the measurements, scaled so that the volume holds the measured mass times the overlap factor of 0.15 of
R2 -Gaussian’s FDK initialization [67]. Unlike R2 -Gaussian and its successors, this requires no analytical reconstruction for initialization, and the visual hull places no mass in the air around the object.

5.1. Error Volume
Let I be the rendered and I∗ the training image of the current view. We define the error map 𝑒 as the detached per-pixel training loss,
𝑒 = (1 − 𝜆) |I − I∗ | + 𝜆 (1 − SSIM(I, I∗ )) ,

evaluated per pixel and averaged over the color channels, with
𝜆 as in Eq. (2), so that the error map costs nothing beyond the per-pixel maps the loss computes anyway. We interpret 𝑒
as the optical depth of an unknown 3D error density along the pixel rays, i.e., as a noisy projection of the error volume.
The error volume is fitted to it by minimizing
]︁
1 ∑︁ [︁
(𝜏𝑒 (p) − 𝑒(p)) 2 + 𝜆 mass 𝜏𝑒 (p)
LEV =
(8)
|P | p∈ P

4.3. Physically-Plausible Detector Model
Real scans deviate from Eq. (3): the source intensity drifts during the acquisition, the detector response varies across the sensor, the polychromatic spectrum causes beam hardening
(Fig. 3), and the detector pose differs from the nominal geometry. Where NeAT [51] absorbs some of these effects with a learned tone mapper, we adapt PPISP [16] to the attenuation domain, since its physically-plausible components model one effect each and thus cannot absorb the attenuation of the object. Our model maps the rendered optical depth 𝜏 of a pixel (𝑢, 𝑣) in projection 𝑘 to the measured one as
𝜏ˆ = 𝑔(𝜏) + 𝑏 𝑘 + 𝑞(𝑢, 𝑣),

(7)

over the pixels P of the view, where 𝜏𝑒 is the rendered optical depth of the error volume and the second term with
𝜆 mass = 0.01 regularizes its mass. This corresponds to a least-squares tomographic reconstruction from all training views with a sparsity prior. The error volume is updated once per iteration with the same view as the 3DGS model, so its reconstruction interleaves with the optimization it diagnoses.

(6)

where 𝑏 𝑘 is a per-projection offset modeling the source intensity, 𝑞 a quadratic flat-field offset over
∑︁ the detector without constant term, and 𝑔(𝜏) = − log 𝑚 𝑤 𝑚 𝑒 −𝑎𝑚 𝜏 a monotone, concave beam-hardening response with softmax weights 𝑤 𝑚 and attenuations 𝑎 𝑚 normalized such that 𝑔 ′ (0) =
1, which keeps the density scale calibrated. These parameters are optimized jointly with the volume and initialized close to the identity, and the offsets of test projections are interpolated from the neighboring training projections in acquisition order, since the drift is temporal.

Surface Weighting A pixel’s error is caused by the surface the pixel sees, not by the empty space in front of it. We therefore let the rasterizer output the expected depth 𝐸, the depth variance 𝑉, and the final transmittance 𝑇 = 𝑇𝑁 +1 of the 3DGS model per pixel and weight the contribution of each error primitive to a ray by
√︄
(︄
)︄
𝑉𝛽
(𝑧 ∗ − 𝐸) 2
𝑤 = (1 − 𝑇)
exp − (︁ 2
)︁ + 𝑇, (9)
𝜎𝑧2 + 𝑉𝛽
2 𝜎𝑧 + 𝑉𝛽
where 𝑉𝛽 = 𝑉 + (𝛽𝐸) 2 , 𝑧∗ is the depth of the error primitive’s point closest to the ray, 𝜎𝑧 its standard deviation along the ray, and 𝛽 = 0.02 a relative depth band. Where the 3DGS model is opaque and confident, error mass is attributed near its surface. Where it is transparent or uncertain, the weighting relaxes and error mass may lie anywhere along the ray.

Detector Pose Correction Instead of refining a pose per projection [11], we model geometric deviations as a single rigid 6-DoF correction of the detector pose in camera space, which is applied to the view transform before rendering, initialized to the identity, and optimized jointly with the volume. Its gradient is reduced from the per-primitive gradients
5

Table 1. Sparse-view CT on the 15 synthetic scenes of R2 Gaussian [67]: 3D PSNR, mean slice SSIM, and time (min).
Exact-GS uses its exact rasterizer in the pipeline of R2 -Gaussian.
The rows below the line replace our default Gaussian falloff and are not color coded. The best and second best are color coded.

Error-Volume Optimization The error volume starts from the same sparse points as the 3DGS model, with its own budget of 1M error primitives. It is densified in the same steps as the 3DGS model by a relocation scheme of its own, relocating the error primitives that explained the least error to copies of those with the largest mean positional gradient. Its scales are bounded below by the 3D filter of Lagrangian-CT
and above by 3% of the camera extent, as larger primitives smear the error along the rays of under-observed regions. As the error volume only serves the densification of the 3DGS
model, we omit position noise and regularizers and stop updating it once that densification ends.

25 views
Method

5.2. Error-Driven Densification
The 3DGS model is densified in the relocation framework of 3DGS-MCMC [29] with a fixed budget 𝑁max . 3DGS
primitives that no longer contribute are relocated, and the model grows toward the budget. Both operations copy existing primitives (the sources), which EViL selects with the error volume.

50 views

3D PSNR↑ 3D SSIM↑ Time↓ 3D PSNR↑ 3D SSIM↑ Time↓

NeAT [51]
R2 -Gaussian [67]
Vol3DGS [54]
Exact-GS [58]
FaCT-GS [45]
Ours (Gaussian)

33.53
35.38
34.91
35.39
35.15
36.30

0.878
0.926
0.920
0.926
0.927
0.935

18.8
9.5
13.1
29.2
0.9
1.9

35.56
38.05
37.86
38.08
37.78
38.79

0.902
0.953
0.952
0.954
0.951
0.953

39.2
9.5
13.3
29.5
1.9
2.1

Ours (Constant)
Ours (Epanechnikov)

34.09
35.97

0.903
0.933

1.9
1.9

36.21
38.32

0.928
0.950

2.1
1.8

Loss EViL trains the 3DGS model with the plain loss of
Eq. (2), the opacity and scale regularizers of 3DGS-MCMC
while densifying, and no position noise. The error signal comes entirely from the error volume, which aggregates the loss of all views in 3D and is a separate model. The 3DGS
model therefore keeps its standard parametrization and color loss. In contrast, Hofer et al. learn a confidence per primitive and weight the color loss with it.

Error Score For every 3DGS primitive 𝑖, we accumulate the optical depth of the error volume at the pixels it contributed to, weighted by its blending weight,
∑︁ ∑︁
𝜀𝑖 =
𝛼𝑖 (p) 𝑇𝑖 (p) 𝜏𝑒 (p),
(10)

6. Evaluation

𝑣 ∈ V p∈ P𝑣

where V are the views rendered since the last densification step and P𝑣 the pixels of view 𝑣. The error score 𝜀 𝑖 is thus the projection of the error volume onto the footprint of the primitive, and the backward pass of the 3DGS rasterizer accumulates it alongside the gradients.

We evaluate Lagrangian-CT on synthetic and real data
(Sec. 6.1) and EViL on Mip-NeRF 360 and Zip-NeRF
(Sec. 6.2). We ran all CT methods on one RTX 4090
and all EViL experiments on one RTX 5090.

We sample 80% of the sources with

Synthetic Data We follow the protocol of R2 Gaussian [67]: 15 synthetic volumes at 2563 voxels from medical, biological, and synthetic sources, projected with
TIGRE [7] to 5122 cone-beam projections with detector and photon noise, of which 25 or 50 views spanning 360◦ are used for reconstruction.1 Quality is measured on the reconstructed volume as 3D PSNR and the mean SSIM over its 2D
slices, using the metric code of R2 -Gaussian. Tab. 1 compares Lagrangian-CT with the three density falloffs against
NeAT [51] and the Gaussian-based methods R2 -Gaussian,
Vol3DGS [54], Exact-GS [58], and FaCT-GS [45], all run with their published configurations. NeAT runs with its tone mapper and pose refinement disabled, since the synthetic geometry is exact. With the truncated Gaussian falloff,
Lagrangian-CT is clearly above the best baseline, Exact-GS, in PSNR at both view counts and in SSIM at 25 views, and on par in SSIM at 50 views. Among the baselines, the exact integration of Vol3DGS and Exact-GS brings no

Source Selection probability

(︁
)︁
𝑃(𝑖) ∝ rank(𝑔𝑖 ) · (1 − 𝛾) + 𝛾 (0.2 + rank(𝜀 𝑖 )) ,

6.1. Cone-Beam CT Reconstruction

(11)

where 𝑔𝑖 is the absolute positional gradient [62], both ranks are normalized to [0, 1], and 𝛾 is faded in from 0 to 1 over the first 5k iterations, in which the error volume is still coarse.
The remaining 20% are sampled proportional to 𝜀 𝑖 itself.
The copies draw their positions from the source with the scale and opacity adjustment of 3DGS-MCMC.
Schedule Every 100 iterations from iteration 600 to 24900, the model grows by 5% toward 𝑁max , and every fourth step additionally relocates the primitives with the lowest impact, their largest effect on the color of any pixel since the last relocation. Relocated primitives take the color of the pixel they project to in the next training view that sees them
(cf . [26]). After densification has ended (iteration 25k), we anneal the Adam steps of all Gaussian(︁ parameters)︁ but the means by the cosine factor 𝜙 + (1 − 𝜙) 12 1 + cos(𝜋𝑡) , where
𝑡 ∈ [0, 1] is the progress through this phase and 𝜙 = 0.1, and use the exponential moving average of all Gaussian parameters over this phase (decay 0.999) as the final model.

1 The released projections carry two artifacts of their generator, a voxelselection error of TIGRE’s Siddon projector and one-ray-per-pixel stripes.
Lagrangian-CT reconstructs these patterns, which likely costs capacity, but we keep the data unchanged for comparability.

6

Figure 4. Qualitative comparison. Left: crops of test views of alameda and berlin (Zip-NeRF). ConeGS and 3DGS-MCMC lose the street behind the window and smear the rug, both of which EViL preserves. Right: a slice of the synthetic chest volume reconstructed from 25
views (top) and a held-out projection of the real pepper scan from 25 projections (bottom), the latter split into the result (left) and its absolute error (right). On the real scan, R2 -Gaussian and Exact-GS use our pose correction.

Table 2. Real cone-beam scans of NeAT [51] with 25 projections
(sparse view) and an 80◦ arc (limited angle): mean masked PSNR
and SSIM of the held-out projections and training time in minutes over the six scans (per scene in Tab. 11). Rows grouped by calibration: nominal geometry, pose correction, and automatic calibration (geometry/photometry). The best and second best are color coded.

Time↓

PSNR↑ SSIM↑ Time↓

R2 -Gaussian [67]

36.60
35.57
36.61

0.934
0.930
0.931

156
1.3
7.6

29.69
29.19
29.77

0.856
0.855
0.856

125
4.6
7.4

R2 -Gaussian [67] 37.09
Exact-GS [58]
36.92
Ours
37.41

0.935
0.934
0.933

158
567
7.7

29.04
28.91
29.01

0.855
0.852
0.853

123
538
7.3

NeAT [51]
Ours

0.941
0.948

26.1
6.9

32.31
32.40

0.911
0.901

87
6.6

Raw data

Method

SSIM↑

Pose correction

Limited angle (80◦ )

PSNR↑

Autocalib.

Sparse view (25 projections)

FaCT-GS [45]
Ours

38.61
39.86

from a Nikon scanner, in its sparse-view (25 uniformly spaced projections) and limited-angle (80◦ arc) settings with
NeAT’s exact splits. As no ground-truth volumes exist, quality is measured on the held-out projections, with NeAT’s masks excluding invalid pixels. NeAT uses its own selfcalibration, and the Gaussian-based methods run with the nominal geometry, which is all their pipelines support, and with our pose correction added, so that the remaining gap isolates the photometric model. In the sparse-view setting
(Tab. 2, Fig. 4), Lagrangian-CT with the full detector model clearly outperforms NeAT at a quarter of its training time.
The calibration is what makes the difference: on the raw data,
Lagrangian-CT matches R2 -Gaussian, the pose correction helps both slightly, and the photometric model accounts for the bulk of the gain. In the limited-angle setting, LagrangianCT and NeAT are tied. Without the photometric model, the pose correction hurts every method here, although the data contain the same detector misalignment as in the sparse-view setting: the 80◦ arc leaves the pose poorly constrained, so the correction absorbs reconstruction error instead.

advantage over the splatting approximation of R2 -Gaussian on this benchmark, FaCT-GS trails it slightly, and NeAT
clearly. Lagrangian-CT trains within minutes, several times faster than R2 -Gaussian and Vol3DGS and about an order of magnitude faster than Exact-GS and NeAT. Only FaCT-GS
is faster, at clearly lower quality. Fig. 1 shows reconstructed slices next to the ground truth, Fig. 4 compares a slice with the baselines, and more slices are shown in Figs. 5 and 6.
The Epanechnikov falloff trails the Gaussian falloff by less than half a decibel with 30% fewer primitives, whereas the constant falloff trails by more than two decibels with less than half of them: the discontinuous density at the ellipsoid boundary is a poor model for the smooth density transitions of real objects, and its silhouette gradients are ill-conditioned.
Component ablations, in particular of the 3D total variation regularizer, which accounts for most of the gain at 25 views, are in Sec. B.

6.2. Error-Volume-Driven Densification
Setup We evaluate on the nine scenes of Mip-NeRF 360 [5]
at the image resolutions and train/test split of 3DGS [28] and on the four scenes of Zip-NeRF [6] at half resolution, with
30k iterations each. Following the fixed-budget protocol of 3DGS-MCMC [29], we use the scene-specific primitive budgets of Liu et al. [37] and 2M on Zip-NeRF, the same
Faster-GS [24] implementation with spherical harmonics, the anti-aliasing filters of Mip-Splatting [63], and PPISP [16].
Our baselines are the adaptive density control of 3DGS, which is not bound to a budget, 3DGS-MCMC, and ConeGS [3], whose official release we equip with the Faster-GS rasterizer, optimizer, anti-aliasing filter, and PPISP. We re-implement the concurrent confidence-aware densification of Hofer et al. [26] due to the absence of source code with the same relocation and growth schedule of EViL, so that only the

Real Data We further evaluate on the six real cone-beam scans of NeAT [51], with 360 to 3000 projections each
7

Table 3. Mip-NeRF 360 [5] at the scene-specific primitive budgets of Liu et al. [37] and the four scenes of Zip-NeRF [6] at a budget of 2M
Gaussians. Training time of ConeGS includes the NeRF pretraining. On Zip-NeRF, the three relocation-based methods use an opacity regularization weight of 0.001 instead of the default 0.01. Ours w/o LR schedule omits the 𝜙 LR schedule and the parameter average after densification. PSNR also per environment and per region (see Sec. D.2). Training times in minutes on one RTX 5090. The best and second best are color coded. † indicates re-implementation in our framework of contemporaneous work.
Mip-NeRF 360 [5]
Method

PSNR↑

SSIM↑

LPIPS↓

PSNR by environment
Time↓

Outdoor

Indoor

PSNR by region
Foreground

Zip-NeRF [6]

Background

PSNR↑

SSIM↑

LPIPS↓

Time↓

Hofer et al. [26] †

28.60

0.836

0.208

5.7

25.44

32.55

28.78

30.47

26.19

0.836

0.379

5.4

3DGS [28]
3DGS-MCMC [29]
ConeGS [3]
Ours w/o LR schedule
Ours

27.91
28.43
28.07
28.66
28.80

0.817
0.835
0.818
0.837
0.838

0.251
0.223
0.217
0.208
0.206

3.3
4.0
7.7
8.7
8.9

25.00
25.51
24.85
25.49
25.52

31.54
32.07
32.10
32.62
32.90

28.24
28.73
28.07
28.85
28.95

29.25
29.80
30.40
30.48
30.81

25.61
25.45
26.25
26.21
26.55

0.816
0.820
0.834
0.837
0.842

0.418
0.405
0.380
0.376
0.373

2.5
3.4
6.3
8.8
8.9

error signals differ (Sec. 5) and the confidence-weighted loss they require. To study where the methods differ, we follow
Hofer et al. [26] and split every test image into a foreground and a background region by the farthest 25% of pixels of aligned Depth Anything V2 [60] depth (see Sec. D.2).

error volume with the density of the radiance field could give the error a sign.
Unknown Depth of the Error in Under-Observed Regions
In regions that few training views observe, typically the background, the error volume shares the ambiguity of the radiance field, since little parallax determines at which depth along the rays a visible error lies. The surface weighting of
Eq. (9) resolves this only where the radiance field already has a confident surface. Monocular depth priors aligned to the scene could provide the missing constraint [60].

Results On Mip-NeRF 360 (Tab. 3), the three relocationbased schemes arrive at similar quality and all improve on 3DGS and ConeGS. EViL leads the confidence-aware densification and 3DGS-MCMC, with the gains over 3DGSMCMC indoors and in the background, where opacity-driven relocation is weakest, while the two are on par outdoors.
On Zip-NeRF, 3DGS-MCMC runs out of memory with its default opacity regularization: most of its Gaussians fall below the relocation threshold and are relocated onto the few remaining ones, and the copies of large Gaussians close to the cameras cover large parts of the image. We therefore lower the weight to 0.001 for the three relocation-based schemes, which also improves the other two. EViL and the confidence-aware densification then have significant leads over 3DGS-MCMC and 3DGS. EViL is the best in SSIM
and LPIPS, while its PSNR is similar to both ConeGS and the confidence-aware densification. Fig. 4 shows crops of test views, and more are shown in Fig. 9.

Cost and Scope The CT rendering and backward pass of the error volume make EViL the slowest method in Tab. 3.
Since error volumes of 30k to 1M primitives performed alike at small 3DGS budgets (see Sec. D), a smaller error volume would likely reduce this cost, as would a lower update frequency at the price of a staler error estimate. The error volume is independent of the representation it diagnoses, so any renderer that produces an error map and a depth estimate could feed it. Beyond placing primitives, it could steer view sampling, set the primitive budget per scene by the remaining error mass, or show where a reconstruction cannot be trusted, complementing uncertainty estimates derived from the radiance field itself [20, 27].

7. Discussion

8. Conclusion

An error volume reconstructed in the loop is a viable error signal for densification, without per-Gaussian parameters or a modified loss. Two properties of the error signal likely limit its benefit.

We presented Lagrangian-CT, a cone-beam CT framework that integrates ellipsoidal primitives with three density falloffs exactly along rays, rasterizes them without sorting, and models real scanners with a physically-plausible detector model, reaching state-of-the-art quality on synthetic and real scans in minutes per volume. Building on it, EViL treats the per-pixel training loss of 3DGS as projections of a 3D error volume, reconstructs that volume online, and uses it to decide which Gaussians are densified, surpassing previous works at equal budgets without additional learned per-Gaussian parameters. We release both frameworks and believe that an explicit, representation-independent error volume is useful beyond densification.

Error Does Not Tell Missing from Superfluous A high value in the error volume states that the renderings are wrong along the rays through that point, but not whether a Gaussian is missing or superfluous there, e.g., a floater, and copying a Gaussian next to a floater can make it worse. Sampling all relocation sources from the error volume alone reduced quality markedly on garden (see Sec. D), so EViL weights the error by the positional gradient and leaves the removal of Gaussians to the impact-based relocation. Comparing the
8

Acknowledgments

cone-beam CT via polychromatic modeling. Comput. Graph.
Forum, page e70339, 2026. 3
[14] Jorge Condor, Sebastien Speierer, Lukas Bode, Aljaz Bozic,
Simon Green, Piotr Didyk, and Adrian Jarabo. Don’t splat your
Gaussians: Volumetric ray-traced primitives for modeling and rendering scattering and emissive media. ACM TOG, 44(1),
2025. 2, 3, 4
[15] Xiaobin Deng, Changyu Diao, Min Li, Ruohan Yu, and Duanqing Xu. Improving densification in 3D Gaussian splatting for high-fidelity rendering, 2025. 3
[16] Isaac Deutsch, Nicolas Moënne-Loccoz, Gavriel State, and
Zan Gojcic. PPISP: Physically-plausible compensation and control of photometric variations in radiance field reconstruction. In CVPR, pages 7289–7298, 2026. 2, 5, 7
[17] Guangchi Fang and Bing Wang. Mini-Splatting: Representing scenes with a constrained number of Gaussians. In ECCV, pages 165–181, 2024. 3
[18] Lee Feldkamp, L. C. Davis, and James Kress. Practical conebeam algorithm. J. Opt. Soc. Am. A, 1(6):612–619, 1984.
2
[19] Linus Franke, Darius Rückert, Laura Fink, Matthias Innmann, and Marc Stamminger. VET: Visual error tomography for point cloud completion and high-quality neural rendering. In
SIGGRAPH Asia, 2023. 2, 3
[20] Lily Goli, Cody Reading, Silvia Sellán, Alec Jacobson, and
Andrea Tagliasacchi. Bayes’ Rays: Uncertainty quantification for neural radiance fields. In CVPR, pages 20061–20070,
2024. 8
[21] Glenn Grubert, Florian Barthel, Anna Hilsmann, and Peter
Eisert. Improving adaptive density control for 3D Gaussian splatting. In VISIGRAPP, pages 610–621, 2025. 3
[22] Stefan Gumhold. Splatting illuminated ellipsoids with depth correction. In Vis. Model. Vis., 2003. 4, 11
[23] Florian Hahlbohm, Fabian Friederichs, Tim Weyrich, Linus
Franke, Moritz Kappel, Susana Castillo, Marc Stamminger,
Martin Eisemann, and Marcus Magnor. Efficient perspectivecorrect 3D Gaussian splatting using hybrid transparency.
Comput. Graph. Forum, 44(2):e70014, 2025. 11
[24] Florian Hahlbohm, Linus Franke, Martin Eisemann, and Marcus Magnor. Faster-GS: Analyzing and improving Gaussian splatting optimization. In CVPR, pages 18946–18957, 2026.
2, 4, 7, 11, 12, 13
[25] Alex Hanson, Allen Tu, Geng Lin, Vasu Singla, Matthias
Zwicker, and Tom Goldstein. Speedy-Splat: Fast 3D Gaussian splatting with sparse pixels and sparse primitives. In CVPR, pages 21537–21546, 2025. 3
[26] Manuel Hofer, Thomas Köhler, Felix Windisch, Bernhard
Kerbl, Markus Steinberger, and Lukas Radl. Efficient confidence-aware densification for 3DGS, 2026. 2, 3, 6,
7, 8, 13, 14, 16, 17, 18
[27] Wen Jiang, Boshu Lei, and Kostas Daniilidis. FisherRF:
Active view selection and mapping with radiance fields using
Fisher information. In ECCV, pages 422–440, 2024. 8
[28] Bernhard Kerbl, Georgios Kopanas, Thomas Leimkuehler, and George Drettakis. 3D Gaussian splatting for real-time radiance field rendering. ACM TOG, 42(4), 2023. 1, 3, 4, 7,
8, 12

We thank Timon Scholz and Kjell Keune for their contributions to the software infrastructure supporting this work. We also thank Jannis Möller for sharing computational resources.
This work was partially funded by the DFG projects “RealAction VR” (ID 523421583) and “Increasing Realism of
Omnidirectional Videos in Virtual Reality” (ID 491805996).

References
[1] Milton Abramowitz and Irene A. Stegun. Handbook of Mathematical Functions with Formulas, Graphs, and Mathematical
Tables. National Bureau of Standards, 1964. 12
[2] Anders Hvid Andersen and Avinash C. Kak. Simultaneous algebraic reconstruction technique (SART): A superior implementation of the ART algorithm. Ultrasonic Imaging, 6(1):
81–94, 1984. 2
[3] Bartlomiej Baranowski, Stefano Esposito, Patricia Gschoßmann, Anpei Chen, and Andreas Geiger. ConeGS: Errorguided densification using pixel cones for improved reconstruction with fewer primitives. In 3DV, pages 989–999, 2026.
2, 3, 7, 8, 17
[4] Jonathan T. Barron, Ben Mildenhall, Matthew Tancik, Peter
Hedman, Ricardo Martin-Brualla, and Pratul P. Srinivasan.
Mip-NeRF: A multiscale representation for anti-aliasing neural radiance fields. In ICCV, pages 5835–5844, 2021. 12
[5] Jonathan T. Barron, Ben Mildenhall, Dor Verbin, Pratul P.
Srinivasan, and Peter Hedman. Mip-NeRF 360: Unbounded anti-aliased neural radiance fields. In CVPR, pages 5460–5469,
2022. 7, 8
[6] Jonathan T. Barron, Ben Mildenhall, Dor Verbin, Pratul P.
Srinivasan, and Peter Hedman. Zip-NeRF: Anti-aliased gridbased neural radiance fields. In ICCV, pages 19640–19648,
2023. 7, 8
[7] Ander Biguri, Manjit Dosanjh, Steven Hancock, and
Manuchehr Soleimani. TIGRE: A MATLAB-GPU toolbox for CBCT image reconstruction. Biomed. Phys. Eng. Express,
2(5):055010, 2016. 6
[8] Yuanhao Cai, Yixun Liang, Jiahao Wang, Angtian Wang,
Yulun Zhang, Xiaokang Yang, Zongwei Zhou, and Alan
Yuille. Radiative Gaussian splatting for efficient X-ray novel view synthesis. In ECCV, pages 283–299, 2024. 2
[9] Yuanhao Cai, Jiahao Wang, Alan Yuille, Zongwei Zhou, and Angtian Wang. Structure-aware sparse-view X-ray 3D
reconstruction. In CVPR, pages 11174–11183, 2024. 2
[10] Ling Chen and Bao Yang. Radioactive 3D Gaussian ray tracing for tomographic reconstruction, 2026. 2, 3
[11] Kiseok Choi, Hyeongjun Cho, Inchul Kim, and Min H. Kim.
Revisiting pose sensitivity in splat-based computed tomography under sparse-view reconstruction. In CVPR, pages
25969–25978, 2026. 3, 5
[12] Kiseok Choi, Jaemin Cho, Inchul Kim, and Min H. Kim.
Splat-based metal artifact reduction in cone-beam CT via compact attenuation modeling. In CVPR, pages 26751–26760,
2026. 3
[13] Kiseok Choi, Inchul Kim, Jaemin Cho, Hyeongjun Cho, and Min H. Kim. Splat-based metal artifact reduction in

9

[44] Michael Niemeyer, Fabian Manhardt, Marie-Julie Rakotosaona, Michael Oechsle, Daniel Duckworth, Rama Gosula,
Keisuke Tateno, John Bates, Dominik Kaeser, and Federico
Tombari. RadSplat: Radiance field-informed Gaussian splatting for robust real-time rendering with 900+ fps. In 3DV, pages 134–144, 2025. 3
[45] Pawel Tomasz Pieta, Rasmus Juul Pedersen, Sina Borgi,
Jakob Sauer Jørgensen, Jens Wenzel Andreasen, and Vedrana Andersen Dahl. FaCT-GS: Fast and scalable CT reconstruction with Gaussian splatting. In ECCV, pages 225–245,
2026. 2, 6, 7, 14, 15, 19
[46] Mia Gaia Polansky, George Kopanas, Stephan Garbin, Todd
Zickler, and Dor Verbin. Eulerian Gaussian splatting using hashed probability pyramids. In CVPR, pages 19045–19053,
2026. 3
[47] Lukas Radl, Michael Steiner, Mathias Parger, Alexander Weinrauch, Bernhard Kerbl, and Markus Steinberger. StopThePop:
Sorted Gaussian splatting for view-consistent real-time rendering. ACM TOG, 43(4), 2024. 4, 11
[48] Shiwei Ren, Tianci Wen, Yongchun Fang, and Biao Lu.
FastGS: Training 3D Gaussian splatting in 100 seconds. In
CVPR, pages 26094–26103, 2026. 2, 3, 17
[49] Samuel Rota Bulò, Lorenzo Porzi, and Peter Kontschieder.
Revising densification in Gaussian splatting. In ECCV, pages
347–362, 2024. 2, 3
[50] Darius Rückert, Linus Franke, and Marc Stamminger. ADOP:
Approximate differentiable one-pixel point rendering. ACM
TOG, 41(4), 2022. 3
[51] Darius Rückert, Yuanhao Wang, Rui Li, Ramzi Idoughi, and
Wolfgang Heidrich. NeAT: Neural adaptive tomography. ACM
TOG, 41(4), 2022. 1, 2, 3, 5, 6, 7, 13, 14, 15, 19
[52] Emil Y. Sidky and Xiaochuan Pan. Image reconstruction in circular cone-beam computed tomography by constrained, total-variation minimization. Phys. Med. Biol., 53(17):4777–
4807, 2008. 2
[53] Michael Steiner, Thomas Köhler, Lukas Radl, Felix Windisch,
Dieter Schmalstieg, and Markus Steinberger. AAA-Gaussians:
Anti-aliased and artifact-free 3D Gaussian rendering. In ICCV, pages 27650–27659, 2025. 11, 12
[54] Chinmay Talegaonkar, Yash Belhe, Ravi Ramamoorthi, and
Nicholas Antipa. Volumetrically consistent 3D Gaussian rasterization. In CVPR, pages 10953–10963, 2025. 2, 6, 14,
19
[55] Mareike Thies, Fabian Wagner, Noah Maul, Haijun Yu,
Manuela Goldmann, Linda-Sophie Schneider, Mingxuan Gu,
Siyuan Mei, Lukas Folle, Alexander Preuhs, Michael Manhart, and Andreas Maier. A gradient-based approach to fast and accurate head motion compensation in cone-beam CT. IEEE
Trans. Med. Imaging, 44(2):1098–1109, 2025. 3
[56] Feiran Wang, Jiachen Tao, Junyi Wu, Haoxuan Wang, Bin
Duan, Kai Wang, Zongxin Yang, and Yan Yan. X-Field: A
physically informed representation for 3D X-ray reconstruction. In NeurIPS, pages 167214–167239, 2025. 2, 3
[57] Peihao Wang, Yuehao Wang, Dilin Wang, Sreyas Mohan,
Zhiwen Fan, Lemeng Wu, Ruisi Cai, Yu-Ying Yeh, Zhangyang
Wang, Qiang Liu, and Rakesh Ranjan. Steepest descent density control for compact 3D Gaussian splatting. In CVPR, pages
26663–26672, 2025. 3

[29] Shakiba Kheradmand, Daniel Rebain, Gopal Sharma, Weiwei
Sun, Yang-Che Tseng, Hossam Isack, Abhishek Kar, Andrea
Tagliasacchi, and Kwang Moo Yi. 3D Gaussian splatting as
Markov chain Monte Carlo. In NeurIPS, pages 80965–80986,
2024. 1, 2, 3, 6, 7, 8, 13, 16, 17
[30] Hyunjin Kim, Haebeom Jung, and Jaesik Park. MetropolisHastings sampling for 3D Gaussian reconstruction. In
NeurIPS, pages 158526–15

<!-- PDF text truncated by scrapem max_pdf_chars. -->

## Notes

- 自動収集された未処理ノート。正式ノート化する前に内容と出典を確認する。
