# Alphaphant Pipeline

Alphaphant takes a query sighting ear pair and a catalog of known elephants, each with one or more reference sighting ear pairs. It returns one candidate score for each known elephant. A reviewer inspects the candidates in descending order of score and makes the identity decision. [context.md](context.md) defines the terms.

Query ears and reference ears go through stages 1 and 2 in the same way.

## 1. Ear Preparation

1. SAM 3 segments every ear in the photo. It returns a mask and a box for each ear.
2. A YOLO26-n keypoint model finds two landmarks on each ear: the upper end and the lower end of the outer edge.
3. Move each landmark to the nearest point on the mask boundary. The results are the two contour anchors.
4. The contour anchors divide the boundary into two paths. Each path encloses an area with the chord between the anchors. The path with the larger area is the ear contour. Order it from the upper anchor to the lower anchor.
5. Infer the side of each ear. If the midpoint of the anchors is to the left of the center of the contour's bounding box, the ear is a left ear. Otherwise, it is a right ear.
6. For each declared side, select the largest ear with that inferred side. If no ear has that side, analysis fails.

## 2. Tear-Profile Extraction

For each ear:

1. Calculate the ear radius `R = sqrt(2 * area / π)`. The area is the region between the ear contour and the anchor chord.
2. Resample the ear contour to 1024 points at equal arc-length spacing.
3. Open the contour morphologically with radius `0.02 R`. The opening removes small outward protrusions.
4. Make polar rays from the midpoint of the two landmarks. The angle `θ` is 0° toward the upper landmark, 90° into the ear, and 180° toward the lower landmark. The frame is mirrored for right ears, so one angle has the same anatomical position on both sides.

Then, for each alpha scale `α` in {0.2, 1.0, 5.0}:

5. Build the alpha shape of the opened contour. Triangulate the contour points, points on the anchor chord, and a grid of interior points (Delaunay). Keep the triangles with circumradius less than `α R`, and merge them.
6. At each of 720 uniform angles from 0° to 180°, find the outermost point where the ray crosses the alpha-shape boundary. Follow the inward normal of the alpha shape from that point to the ear contour.
7. The depth is the signed distance along the normal, divided by `R`. A positive depth is a tear. A negative depth is a protrusion that the opening removed.
8. Smooth the depths with a Gaussian filter (σ = 2 bins). Set the depths outside the measured interval, 5° to 175°, to zero.

The result is one tear profile `d_α(θ)` for each alpha scale. At alpha scale 0.2, the tear profile shows each tear in detail. At alpha scale 5.0, the alpha shape is close to the convex hull, so the tear profile also shows the broad indentations of the ear.

## 3. Tear Matching

Tear matching compares one query ear with one reference ear of the same side and gives the ear similarity.

**Channels.** For each alpha scale, clip the depths at zero: `h_α = max(d_α, 0)`. Make two channels:

- depth channel `D_α = sqrt(h_α)`;
- gradient channel `G_α = ssqrt(dh_α/dθ)`, where `ssqrt(z) = sign(z) * sqrt(|z|)`. The gradient is calculated inside the measured interval only.

The square root reduces the weight of large tears, so small tears can also match. Resample each channel to 240 angles from 0° to 180°. Each ear has six channels.

**Alignment.** Transform all query channels with one stretch `λ` about 90° and one shift `δ`. The alignment discards values that move outside 0° to 180°. Angles with no source value are zero. Multiply the aligned query gradient channels by `λ^(-1/2)`, so that they stay the compressed gradient of the aligned depth.

**Weighted Jaccard similarity.** Compare an aligned query channel `x` with a reference channel `y`:

```
J_w(x, y) = Σ w(θ) (|x| + |y| - |x - y|) / Σ w(θ) (|x| + |y| + |x - y|)
w(θ)      = exp(-0.5 ((θ - 120°) / 35°)²)
```

`J_w` is from 0 to 1. Values of opposite sign share nothing. The angle weight emphasizes the lower part of the ear, because the upper half is usually folded back. When the denominator is zero, `J_w` is zero.

**Ear similarity.** For each alignment:

```
Ψ_D = mean over α of J_w(aligned D_q,α, D_r,α)
Ψ_G = mean over α of J_w(aligned G_q,α, G_r,α)
s_λ,δ = P(λ, δ) * ((1 - β) Ψ_D + β Ψ_G),   β = 0.5
P(λ, δ) = exp(-(|ln λ| / 0.32)⁴ - (|δ| / 28.8°)⁴)
```

The ear similarity `s(q, r)` is the largest `s_λ,δ` on a grid of 17 stretches from 1/1.2 to 1.2 (uniform in `ln λ`) and 49 shifts from -18° to 18°. It is from 0 to 1. Only the query moves, so `s(q, r)` and `s(r, q)` can differ.

## 4. Candidate Score

For candidate `c`, with left reference ears `c_L` and right reference ears `c_R`:

```
S_L(c) = LME_τ({ s(q_L, r) : r in c_L })
S_R(c) = LME_τ({ s(q_R, r) : r in c_R })
S(c)   = (S_L(c) + S_R(c)) / 2
LME_τ(x_1..x_N) = τ ln((1/N) Σ exp(x_i / τ)),   τ = 0.05
```

The log-mean-exp lies between the mean and the maximum. A better match with any reference raises it. It equals `max - τ ln(N / k_eff)`, where `k_eff` is about the number of references that match as well as the best one. Thus, each wrong reference lowers the side score. A maximum would favor impostors with many references, because each reference gives the impostor one more chance of a high ear similarity.

## Code

Stage 1 is in `preparation/`, with the model adapters in `inference/`. Stages 2 to 4 are in `matching/alphaphant/`: `extraction.py`, `similarity.py`, and `matcher.py`. `composition.py` builds Alphaphant and the CurvRank baseline.

The JSON cache stores the SAM 3 output, the landmarks, and the tear profiles. Each producer has a slug that names every setting that changes its output. When you change a producer's output, change its slug.
