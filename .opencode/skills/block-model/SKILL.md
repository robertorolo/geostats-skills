---
name: Block Model
description: Understand, validate, and use mineral resource block models (Datamine, Surpac, Vulcan, Micromine, MineSight) before mine planning or estimation; check framework, sub-blocking, rotation, null values, SMU, MIK order relations, dilution/loss, and reconcile tonnes and grade.
---

# Block Models for Mining Engineers

A block model is a simplified representation of an orebody as a 3D grid of cells ("bricks"), each carrying estimated grade, density and geological or engineering attributes. It is the foundation of mine design, scheduling and reserve conversion, so a mine plan is only ever as good as the block model beneath it.

This skill is for **consuming and checking** a resource block model, not for building the geological interpretation. Assume the model you receive is wrong in some way; your job is to judge whether it is fit for the task and to escalate what is not.

## Operating principles

1. **Never assume the model is planning-ready.** Validation and a resource report come first.
2. **Work on a copy.** Keep the geologist's original untouched; save a planning copy with a date and record the source file, version and hash.
3. **Never invent data.** Do not fill missing grade, density or classification with a plausible value. Fix only obvious null/air-block cases and document it; otherwise return the model.
4. **Automated checks are a floor, not a pass mark.** They do not replace the resource report, visual review or reconciliation.
5. **State what you do not know.** Estimation method, SMU, density basis and rotation conventions must be confirmed, not guessed.

## Anatomy of a block model

| Element | What to establish |
| --- | --- |
| Framework | Origin, extent on each axis, rotation angle, parent block size, number of cells per axis |
| Cell position | Stored as centroid (`Xc,Yc,Zc`) or minimum corner (`Xmin,Ymin,Zmin`) |
| Origin convention | Origin block sitting on the axes (most common) **or** centroid on the origin (Micromine default) |
| Fill | Fully filled framework, or sparse (many cells absent) |
| Sub-blocking | Regular parents only, or parents split into sub-cells at boundaries |
| Rotation | Axis-aligned, or rotated to fit a dipping/plunging orebody |

Sub-blocking exists to fit boundaries while keeping storage efficient. Sub-cells are stored separately from parent cells. Two schemes dominate and they are **not interchangeable**:

- **Octree** (Surpac): repeated halving, so sub-cell sides are `x, x/2, x/4, … x/2^n`.
- **Flexible** (Datamine): variable subdivision based on the angle a cell makes with the boundary; fewer cells for the same accuracy.

This is a major source of incompatibility between Datamine and Surpac models. Surpac's `*.fbm` free block model exists to import Datamine-style sub-celling, but supports only limited operations.

**Rotated models** need special care. Datamine stores the model unrotated and rotates it only for display/interrogation. In a rotated model the centroids are no longer simple systematic values, so coordinates must be carried to **8–9 decimal places**. Importing at two decimals produces overlapping cells and gaps. If given low-precision rotated centroids, it may be possible to unrotate, snap the regular centroids to their intended values (e.g. `xx2.498673` → `xx2.500`), then re-rotate — only for a regular, non-sub-celled model.

## Formats and their quirks

| Brand | Extensions | Key facts |
| --- | --- | --- |
| Datamine | `*.dm`, `*.dmu` | 8-character field names, 256 fields (EP; 64 in legacy SP). Flat random-access table with implicit `ijk` positioning. Numeric codes: `-1E30` null/"bottom", `+1E30` "top", `+1E-30` trace/below detection. Parent/child sub-cells. `.dmu` is Unicode, Deswik-only, longer names, variable text — prefer `.dm` |
| Surpac | `*.mdl`, `*.fbm` | Octree sub-cells, "super-block" agglomeration, "Calculate" fields evaluated on use, models may sit in any Cartesian quadrant (flip/negate axes on import). Only v4.0+ is supported |
| Vulcan | `*.bmf`, `*.bdf` | Classic stores every cell value; Extended stores defaults in the header. v6.0 supported; data types Name/Byte/Short/Integer/Float/Double |
| MineSight | `*.dat` | Traditionally whole-block percent models (no sub-celling); sub-blocking added in 2013. Also uses `.srg` (polylines), `.msr` (resource geometry) |
| GEMS | `*.txt` | Partial-percent model, no sub-celling |
| Micromine | `*.dat` | Convert to Datamine; extended rotated format supported |

**Conversion rule:** if a format is unsupported or a model is an `.fbm`, go back to the source and request a Datamine `*.dm` export, or a CSV with 9-decimal XYZ for rotated models. Do not hand-decode unknown binaries by trial and error.

## Estimation types

| Type | Produces | Use / watch-out |
| --- | --- | --- |
| **IDW** | Single grade per cell; weights ∝ 1/distance^p (usually p = 2–3), rescaled to sum to 1 | Simple; common with high nugget where variograms are hard. Useful as a sanity check against a higher-order method (±5% globally) |
| **OK** (ordinary kriging) | Single grade per cell; weights from the variogram, sum to 1 | Standard linear estimator; conditions smoothing on spatial variability. Over-smooths when data are wide-spaced |
| **MIK / IK** | Per-cell CCDF: proportion and grade above each indicator cut-off | Non-linear; common for gold and erratic deposits. Most complex to use — see below |
| **UC / LIK** | SMU-sized cells whose distribution is remapped from MIK panels | Fixes un-mineable sub-SMU slivers; still needs care |
| **DK, PK, LK/MK, RIK** | Variants of non-linear estimation | Less common; confirm intent and limitations before planning |
| **Conditional simulation** | Multiple equiprobable realisations | Captures uncertainty, but expensive and awkward to feed into planning; confirm the requested use |
| **Gridded seam (GSM)** | 2D grids, one variable-thickness cell per seam | Stratiform only; technically not a block model |
| **HARP** | Bending stratigraphic cells (Vulcan) | Follows complex faulted stratigraphy; needs surface-based conversion elsewhere |

Linear methods (IDW, OK) assign weights independent of the sample values. Non-linear methods make weights depend on grade and estimate the *proportion* of SMU-sized material above a cut-off inside a larger cell. With sparse drilling, linear estimates are generally over-smoothed relative to production; the effect depends on data density, cell size, search distance and variogram.

A single linear model cannot be both locally and globally accurate. When smoothing is unacceptable, a non-linear method may be better. Note that some practitioners hold that non-linear estimates cannot be classified as **Measured** under JORC because the location of SMU-sized ore inside a panel is unknown — this is a Competent Person judgement, not a software setting.

## MIK and recoverable models

MIK produces, for each cell, an expected **tonnage proportion** and **grade** above a set of indicator cut-offs — effectively a grade–tonnage curve per cell (the CCDF, usually 10–15 indicators). It applies a **change-of-support** correction from sample support to the chosen **SMU** support, which compresses the distribution: the SMU histogram has a much shorter tail than the sample histogram.

Terminology:

- **Panel** — basic MIK cell, normally about the average drillhole spacing horizontally, large enough to hold roughly 15 SMUs.
- **SMU** — smallest volume that can be mined separately as ore or waste; usually set by minimum mining width.
- **Support** — the volume over which a value is averaged; change of support matters most with a large nugget/short-range structure.
- **E-type grade** — panel mean grade including waste, from all bins and proportions; not the same as the zero-indicator grade because it is computed before the support correction.

MIK is seen where boundaries are poorly defined, grade variability is high, continuity is low, extreme values exist, or multiple populations overlap — commonly gold. It is **not** a substitute for good geology and domaining.

Pre-use corrections (do these or return the model):

1. **Sub-SMU proportions.** Any upper indicator whose proportion is smaller than one SMU must be zeroed; any lower waste proportion smaller than one SMU must be folded into the panel. Example: a 20×20×10 m panel (4000 m³) with a 5×8×10 m SMU (400 m³, 10%) must not carry 5% of the panel above a cut-off.
2. **Order relations.** For every cell's CCDF: (a) proportion must not increase with cut-off, (b) contained metal must not increase with cut-off, (c) the grade of each increment must lie between its bounding indicators. Minor violations are fixed by smoothing/averaging — never by shifting up or down. Numerous violations mean the MIK method itself is distorted; hand it back.
3. **Change of support.** The builder chooses the method: affine, lognormal, indirect lognormal, Gaussian, or conditional simulation. All preserve the mean, adjust variance and obey Cartier's relation. Affine corrections no longer reduce skew and perform badly with high nugget; Gaussian removes all skew and is only defensible at very high nugget. There is no guarantee local and global corrections agree.

Interrogating an MIK model — convert proportions to tonnes and metal per bin. For panel volume `Vol`, density `SG`, and bins bounded by indicators `i5 < i8 < i10`:

```
tonnes(low)   = (p5 − p8)  · Vol · SG
metal(low)    = (p5·g5 − p8·g8) · Vol · SG
grade(low)    = metal(low) / tonnes(low)

tonnes(med)   = (p8 − p10) · Vol · SG
metal(med)    = (p8·g8 − p10·g10) · Vol · SG

tonnes(high)  = p10 · Vol · SG
metal(high)   = p10·g10 · Vol · SG

tonnes(waste) = (p0 − p5) · Vol · SG        # p0 = 1
```

If the required cut-off is not an indicator, interpolate a new indicator value. For value-based cut-offs (e.g. NSR), compute tonnes/metal/revenue per bin, flag each bin ore or waste, then aggregate.

## SMU: the unit that can actually be mined

The **SMU** is the smallest volume on which an ore/waste decision is made. It must reflect the mining method and equipment, not the drill spacing:

- It cannot be smaller than the excavator bucket can select; a bucket width under ~75% of the narrowest SMU dimension and roughly 10 buckets (about two truckloads) per SMU is a common starting point.
- It should respect bench/flitch height, batter height, deposit width and the economic effect of dilution and contaminants.
- A Z dimension smaller than the bench height guarantees wrong results unless the model is regularised first.
- Estimating cells far smaller than the drill spacing (say less than half) is risky; with high nugget, even drill-spacing cells can be too small.

To apply an SMU to an OK model, **regularise** to the SMU size in a new framework. For MIK, ensure every ore and waste proportion is at least one SMU; if the geologist's SMU is too small, request a new model — change-of-support corrections need specialist software and knowledge.

Why it matters: in one pit-optimisation study, regularising a sub-celled model (cells down to 0.06 m³) to a 250 m³ SMU shrank the RF=1 shell by 15% in volume and cut value per total moved tonne by about 55% (the over-selective model claimed 122% more). Average ore grade changed only ~2% (1.59 vs 1.63 g/t); the optimisation result moved far more. Dilution sensitivity, not head grade, drove the difference.

SMU strengths: fast, testable at several sizes, combines with other recovery/dilution allowances, captures boundary dilution and ore loss, supports economic evaluation of marginal blocks. Weaknesses: equipment does not mine perfect cuboids, grade control and geological boundaries are ignored, blast movement and edge effects are excluded, and SMU orientation/centroid placement affects results.

## Dilution and loss

Converting a resource to a reserve requires modifying factors. Sources:

- **Reserve/grade-control reconciliation** — difference between the sparse resource model and close-spaced grade control; quantified by reconciliation.
- **Internal dilution** — waste inside an ore cell. MIK claims to capture this; verify the support correction and sub-SMU fixes.
- **External dilution and loss** — material added or lost at cell and SMU edges, including dig-limit smoothing.
- **Imperfect mining** — blast movement, road sheeting/grading, excavator geometry (digs at rill angle against vertical cells), operator error (waste to mill, ore to waste, over/under-dig).

Methods:

| Method | Notes |
| --- | --- |
| Percentage factors | Historical call factors or allowances; quick but weak |
| Block-expansion dilution skin | Add a share of neighbouring cell tonnes/grade to the central cell; conserve mass and metal by rebalancing volume; can differ by direction |
| MIK dilution skin | Add a skin around the ore proportion using the increment below the chosen indicator; cap tonnage factor at 1 |
| Wireframe expansion | Expand ore wireframes, flag and sub-cell included waste; fragile with folded/overlapping wireframes |
| Outside the block model | Apply dilution/loss to mining shapes (e.g. stope optimiser on benches); often better for scheduling |

Always reconcile the chosen method against plant feed and production where history exists. Note the scale of the problem: a 10% grade error is not uncommon, and for an underground mine where production costs are 50–75% of revenue, a 10% grade shortfall can cut operating surplus by 20–40%.

## Pre-use validation workflow

Work through these in order and record the outcome.

### 1. Provenance and fields

- [ ] Confirm this is the **latest** model; record file name, date, version and hash.
- [ ] Obtain a field summary or full resource report from the resource geologist.
- [ ] Know the type and meaning of every field (integer, float, string, calculated-on-use). Remove fields you do not need on the planning copy.
- [ ] Confirm the minimum fields: **density, resource class, grade(s), material/rock type**.
- [ ] Confirm whether the model is whole-block or partial-block (multiple material proportions per cell).
- [ ] Confirm whether any dilution was already applied.

### 2. Framework and geometry

- [ ] Record origin, limits, parent block size and rotation.
- [ ] Confirm the origin-block convention (corner-on-origin vs centroid-on-origin).
- [ ] Confirm the model is complete or intentionally sparse.
- [ ] Check for sub-blocking and the smallest/largest cell size.
- [ ] For rotated models, confirm 8–9 decimal centroid precision and check for gaps/overlaps.

### 3. Values and nulls

- [ ] Check min/max of every numeric field. Flag negative grades and densities, and grades above 100% (unit confusion, e.g. ppm vs %).
- [ ] Find default/null sentinels (`-99`, `-999`, `-1E30`) — especially in density and grade. A few `-99` density cells can wreck a tonnage query.
- [ ] Check that `density = 0` implies `grade = 0` (air/undefined cells).
- [ ] Confirm density basis: kriged, assigned by rock type, or calculated from mineralogy.
- [ ] Check classification distribution and whether classes follow geological continuity, not just proximity to holes (the "spotted dog" problem, which can breach reporting standards).

### 4. Estimation method and SMU

- [ ] Identify OK, MIK, conditional simulation, etc.
- [ ] For MIK: run the order-relation checks, fix sub-SMU proportions, and confirm the change-of-support method.
- [ ] Record the SMU used. Check it against the mining method, bench height and equipment.
- [ ] If the SMU is wrong for planning, regularise (OK) or request a new model (MIK).

### 5. Reconciliation

- [ ] Compute global tonnes and grade at three or more cut-offs, and by resource class.
- [ ] Compare with the resource report. Investigate any difference beyond the project tolerance (commonly ~1% for a simple check; agree the real tolerance with the team).
- [ ] Check that ore tonnes and grade are consistent with the stated contained metal.
- [ ] Check wireframes for oxidation and geological domains against the model's material codes.

### 6. Visual and geological checks

- [ ] Grade is zero in undefined areas.
- [ ] Resource classes look geologically sensible in section and plan.
- [ ] Grade and density patterns match the logged geology; no isolated high-grade cells floating in waste.
- [ ] Sections are oriented to the mineralisation's symmetry plane where possible, not only parallel to drill fences.
- [ ] The interpretation is not merely "joining the dots" between holes.

### 7. Record and communicate

Write down: source file and hash, framework and rotation, estimation method, SMU, density basis, classification scheme, checks performed, findings, and any corrections made (with justification). Give the resource geologist a chance to correct anything you had to work around.

## Stop conditions

Escalate rather than proceed when:

- grade or density nulls occur inside the mineralised volume;
- global tonnes/grade do not reconcile with the resource report;
- the estimation method or SMU is unknown and the task depends on it;
- MIK order relations are numerous, or sub-SMU proportions are uncorrected;
- an MIK model is to be used for selective underground planning (the ore location within a panel is unknown);
- a rotated model arrives with low-precision centroids;
- an unsupported format would require guessing at binary structure;
- the model is used for pit optimisation without SMU regularisation.

## Related skills

Block grades are produced by estimation; see **Variography** for continuity models and **Kriging** for estimation, neighbourhood design and validation. Localized probabilistic models are covered by **Localization**.

## Reference

Poniewierski, J. *Block Model Knowledge for Mining Engineers – An Introduction.* Deswik white paper. https://www.deswik.com/whitepapers/block-model-knowledge-for-mining-engineers-an-introduction

The source is an introductory industry white paper, not a peer-reviewed standard. Format details and software behaviour change between versions; confirm against the software documentation and the delivered resource report.
