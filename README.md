# Tunnelled Biaugmented Truncated Cube — Interactive 3D Construction

A single-file, browser-based 3D animation that teaches how to build the **Stewart toroid
Q₄(T₄)Q₄ / B₄(P₄)B₄** — the *tunnelled biaugmented truncated cube* — step by step.
Every motion is deterministic and collision-free: pieces fly in along axial or radial
paths, dock, shed the faces that must be removed, and seat with mathematically exact fits.

Open `index.html` in any modern browser and press **▶ Play**.

---

## 1. The toroid

Stewart toroids are polyhedra of positive genus built from regular polygons, studied by
Bonnie M. Stewart in *Adventures Among the Toroids* (2nd ed., 1980) [^1^]. This example
satisfies the **RAQT** criteria:

| Letter | Condition | Status |
|--------|-----------|--------|
| **R** | Every face is a regular polygon | ✔ all 56 faces regular (edge length 2) |
| **A** | No adjacent faces are coplanar | ✔ except 8 inherent seam pairs (see §2.3) |
| **Q** | Quasi-convex — every convex-hull edge is an edge of the polyhedron | ✔ excavation only removes the two cap squares; all hull edges survive as rim edges |
| **T** | A genuine topological tunnel (genus ≥ 1) | ✔ genus 1: V − E + F = 0 |

Plus: no two face interiors intersect.

### 1.1 Name and designation

Stewart's notation reads the construction as an augmentation followed by an excavation [^2^]:

```
Q₄(T₄)Q₄ / B₄(P₄)B₄
 └┬┘ └┬┘ └┬┘    └┬┘ └┬┘ └┬┘
  │   │   │      │   │   └─ cuboctahedron (B₄)
  │   │   │      │   └───── cube / hexahedron (P₄)
  │   │   │      └───────── cuboctahedron (B₄)
  │   │   └──────────────── truncated cube (T₄)
  │   └──────────────────── square cupola (Q₄, Johnson solid J4)
  └──────────────────────── square cupola (Q₄)
```

- **Q₄(T₄)Q₄** — a truncated cube augmented with square cupolas on two opposite octagonal faces.
- **/ B₄(P₄)B₄** — then excavated by two cuboctahedra and the intervening central cube,
  opening a straight 4-fold tunnel through the long axis.

### 1.2 Census

| Quantity | Value | Breakdown |
|----------|-------|-----------|
| Faces | **56** | 4 octagons, 20 squares, 32 triangles |
| Edges | **104** | (4·8 + 20·4 + 32·3) / 2 |
| Vertices | **48** | 32 outer + 16 tunnel |
| Euler characteristic | **0** | genus 1 (torus) |

Face provenance:

| Component | Faces contributed | Faces removed in construction |
|-----------|-------------------|-------------------------------|
| Cube (P₄) | 4 side squares | top & bottom squares |
| 2 × cuboctahedron (B₄) | 2 × (4 squares + 8 triangles) | both caps of each (interface + mouth) |
| 2 × square cupola (Q₄) | 2 × (4 squares + 4 triangles) | top cap (bases are never present) |
| Truncated cube (T₄) | 4 equatorial octagons + 8 triangles | 2 polar octagons |

Removed pieces total **10**: 2 cube squares, 4 cuboctahedron squares, 2 cupola caps, 2 polar octagons.

### 1.3 The 8 seam lozenges (caveat to "A")

Each cupola's 4 side triangles are exactly coplanar with the truncated-cube corner
triangles they adjoin (both have face normals of the form ±x±y±z), forming 8 flat
60°/120° lozenges split by a seam edge. This is an inherent, well-known feature of
augmenting a truncated cube with square cupolas. The renderer keeps both triangles as
separate regular faces with a visible seam edge (merging them would produce non-regular
rhombi and violate **R**), and the proper-coloring engine always assigns them different
colors so the seams read clearly.

---

## 2. Exact geometry

All coordinates are exact expressions in {1, 2, √2, 1+√2, 1+2√2} with **edge length 2**.
The 4-fold tunnel axis is z.

```
b = 1 + √2 ≈ 2.4142        (truncated-cube half-width; cupola base planes z = ±b)
cap = 1 + 2√2 ≈ 3.8284     (cupola rim / tunnel-mouth planes z = ±cap)
```

| Solid | Placement | Vertices |
|-------|-----------|----------|
| Cube | centered at origin | (±1, ±1, ±1) |
| Cuboctahedron ×2 | centered at z = ±b | (±1,±1,±b+√2) · (±2,0,±b),(0,±2,±b) · (±1,±1,±b−√2) |
| Square cupola ×2 | base octagon at z = ±b, rim at z = ±cap | base (±1,±b),(±b,±1) at z=±b; cap (±1,±1,±cap) |
| Truncated cube | centered at origin | all permutations of (±1, ±b, ±b) |

Key containment margins (why nothing ever intersects):

- Waste column max radius **2** (cuboctahedron equators) < truncated-cube face apothem **b ≈ 2.414**
- Cube strictly interior to the truncated cube (clearance b − 1 ≈ 1.414)
- Cuboctahedra pass through the glued cupola/truncated-cube interface octagon through an
  inscribed diamond of half-diagonal 2 < octagon apothem b
- Each cuboctahedron's upper half sits strictly inside its cupola shell, touching only at
  the shared cap rim — which is exactly the tunnel mouth

The truncated cube's polar octagons and the cuboctahedron caps are congruent to the cupola
base/rim polygons they mate with, so every docking is an *exact tangency* at the seat.

---

## 3. How the construction is built

Rather than animating the textbook *subtractive* description (augment, then excavate),
the animation teaches the **constructive** build — the way you would assemble it from
physical polygon tiles: build the tunnel first, collar it with cupolas, then sleeve the
truncated cube over the whole assembly. Nine steps, 60.5 seconds total, with a 2-second
hold after **every step** and after **every individual face removal** (a removal that ends
a step shares the step's pause rather than doubling it).

| # | Time (s) | Action |
|---|----------|--------|
| 1 | 0–2 | Bottom cuboctahedron (B₄) flies up from below and hovers at station |
| 2 | 4–12 | Cube descends with a hover gap → cube bottom + cuboctahedron top squares peel off and exit through the gap → cube seats |
| 3 | 14–22 | Top cuboctahedron descends → interface faces peel → seats. Column **B₄(P₄)B₄** complete |
| 4 | 24–28 | The two mouth caps lift off one at a time → the tunnel is open end to end |
| 5 | 30–35.7 | Bottom cupola rises, sheds its cap, docks rim-to-rim over the bottom mouth |
| 6 | 37.7–43.4 | Top cupola docks the same way → collared tunnel |
| 7 | 45.4–50.5 | Truncated-cube shell arrives parked on the axis; its two polar octagons peel off → open band |
| 8 | 52.5–56.5 | The T₄ band descends along the axis, threads over both cupola flares, and seats centered |
| 9 | 58.5–60.5 | Showcase: completed toroid with stats caption |

### 3.1 Why the motions cannot collide

- **Axial fly-ins**: every solid travels only along z until it hovers; hover gaps (≥ 3.5 units)
  are larger than the widest face (2 × 2), so peeled faces exit *flat* through the gaps without tilting.
- **Peel-offs**: detach → drift to gap center → radial exit → fade. Monotonically outward;
  sequenced single-file when two faces share a gap.
- **Exact-fit seats** (3 of them): cupola rim ↔ tunnel mouth, and the T₄ opening (congruent
  to the cupola base rim) threading over the cupola flares. During transit the moving part
  carries a ~1% radial micro-scale — *down* for cupolas (more clearance), *up* for the T₄
  band (opening must exceed the rim it passes) — easing to exactly 1.000 as it seats. At rest
  all geometry is mathematically exact; in motion no surfaces ever touch.
- **Deterministic timeline**: every transform is a pure function of the master clock
  (keyframe tracks with per-segment easing), so scrubbing, jumping, and pausing never
  accumulate error or leave halfway states.

---

## 4. Features & controls

| Control | Behavior |
|---------|----------|
| ▶ Play / ⏸ Pause (Space) | Runs the full 60.5 s construction; shows ⟲ Replay at the end |
| Step buttons 1–9 / ‹ › (← →) | Jump to any step boundary. **Preserves play state** — jumping while paused stays paused |
| Timeline scrubber | Drag to any instant (pauses); fully deterministic |
| Spin speed slider | 0–60 °/s turntable rotation about the tunnel axis (default 12°/s); independent of orbiting |
| 🎲 Random proper coloring | New guaranteed-proper face coloring of all 56 faces on every click (see §5), 0.6 s cross-fade |
| Reset view | Restores the initial camera |
| Orbit controls | Full rotate / zoom / pan with damping (z-up, tunnel vertical) |

**Debug/deep-link URL parameters:** `?t=SECONDS` (start time), `&cam=x,y,z` (camera),
`&play=1` (autoplay). Example: `index.html?t=52.5&play=1` replays the threading step.

**Proper coloring engine:** builds the face-adjacency (dual) graph from shared edges,
then runs randomized greedy coloring (shuffled face order, best-of-120 restarts keeping
the fewest colors — this dual typically needs only 3–4). The palette is generated from a
random base hue with golden-angle spacing, so every click yields a new vivid, provably
proper coloring — adjacent faces (including the 8 coplanar seam pairs) always differ.

---

## 5. Verification

The geometry was validated twice, independently:

1. **Offline prototype** — the face templates were built and checked numerically before
   any front-end code: all 56 faces regular (edge 2), closed 2-manifold (every edge shared
   by exactly 2 faces), V=48 / E=104 / F=56, Euler 0, exactly 8 coplanar adjacent pairs.
2. **Live in-page assertions** — every page load re-runs the same checks (regularity,
   manifold closure, counts, Euler, seam audit) and shows a badge:
   `✓ verified: V48 · E104 · F56 · genus 1 · 8 seam lozenges`. Any failure turns the badge
   red with the failing condition.

---

## 6. Running it

- **Just open `index.html`** in a modern browser. Three.js is loaded from a CDN
  (jsDelivr, pinned `three@0.160.0`), so an internet connection is required.
- Or serve it locally: `python3 -m http.server 8765` → `http://localhost:8765/index.html`
- No build step, no dependencies to install — one self-contained HTML file.

## 7. Project structure

```
index.html    # the entire application: UI (HTML/CSS) + geometry + choreography +
              # coloring + verification in one <script type="module">
README.md     # this file
```

Internal layout of `index.html`:

1. Constants & solid templates (cuboctahedron, square cupola, cube, truncated cube)
2. Face assembly — symmetry-generated faces with outward-winding normalization
3. Verification suite (§5)
4. Scene — renderer, camera (z-up), lights, OrbitControls
5. Piece factory — one group per face (mesh + edge outlines)
6. Proper-coloring engine (dual graph + randomized greedy)
7. Choreography — keyframe tracks for solids and the 10 peel-off faces
8. UI wiring, main loop, URL parameters

---

## 8. References

[^1^]: B. M. Stewart, *Adventures Among the Toroids*, 2nd edition, 1980.
[^2^]: Richard Elwes, "Magforming the Stewart Toroids" (2018) — describes this toroid's
construction: *"augmenting two opposite faces with square cupolas produces a biaugmented
[truncated] cube. Removing two cuboctahedra and a central cube from this shape gets us a
Tunnelled Biaugmented Truncated Cube."*
https://richardelwes.co.uk/2018/06/01/magforming-the-stewart-toroids/
