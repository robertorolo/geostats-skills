---
name: Declustering
description: Build representative global distributions with cell declustering; select cell size, anisotropy, origin randomisation, 2-D vs 3-D, and stationary domains to remove sampling bias from means, proportions, quantiles and simulation inputs.
---

# Cell Declustering

Drillhole sampling is rarely uniform. Clustered drilling over high-grade or accessible areas gives those samples more influence than they deserve. Declustering assigns each datum a weight based on its spatial redundancy so that the global distribution, mean, variance and categorical proportions represent the deposit rather than the sampling campaign.

A representative distribution is required for:

- global resource and reserve assessment;
- checking estimated models;
- uncertainty assessment and simulation inputs;
- corrected categorical proportions.

## Core idea

Within a stationary domain, data `z_i, i = 1…n` receive weights `w_i` based on spatial proximity to other data:

- data close together are redundant and get **reduced** weight;
- data far apart get **increased** weight;
- the weighted mean is `Σ(w_i z_i) / Σ(w_i)`.

The premise is that clustered samples may preferentially come from low- or high-grade areas. Equal weighting would let the cluster dominate; declustering restores the influence of sparsely sampled ground.

Declustering weights are not used to calculate the variogram. The variogram sill is the naive equal-weighted sample variance, interpreted as a dispersion variance for the domain; see **Variography**. They are used to build representative distributions for the **Gaussian Transformation**.

## Why cell declustering

| Method | Assessment |
| --- | --- |
| **Cell declustering** | Robust, widely used, few parameters; the recommended default |
| Polygonal declustering | Poor except in simple 2-D cases with well-understood lease or geological limits |
| Global estimation | Requires many parameters; can produce negative weights and over-weight screened data |
| Trend model | Can work, but only gives the corrected mean; many trend algorithms themselves need declustering weights |

## How cell declustering works

1. Place a grid of equal-volume cells over the domain. **The cell size is unrelated to any block-model cell size.** It should approximate the data spacing in sparsely sampled areas.
2. Count the occupied cells `n_occ`.
3. Give every occupied cell the same weight, `1/n_occ`. A cell containing one datum gives that datum `1/n_occ`; a cell containing several data splits the cell weight equally among them.
4. Repeat with the grid moved to many random origins and average each datum's weight across origins.

Example: 11 data in 6 occupied cells → each occupied cell weight is `1/6`; two data in one cell each receive `1/12`.

### Origin randomisation

The grid origin changes which data share a cell, so a single origin is unstable. Early implementations tested a limited set of offsets; modern practice uses many **randomly chosen origins** and averages the weights. Use **at least 100 random origins** in practice and check that the result is stable.

Two other practical details:

- A datum exactly on a cell boundary is assigned randomly to one cell. This is acceptable because origins are randomised, but be consistent.
- Cell size is the parameter that matters most; origin randomisation removes the artefact of an arbitrary grid placement.

## The diagnostic plot

Plot the declustered (weighted) mean against cell size. A typical plot has:

- a flat start at very small cell sizes, where no data are closer than one distance unit and every datum sits alone in a cell (equal weighting);
- a **minimum or plateau** corresponding to the scale of the clusters;
- a rise at large cell sizes, but not all the way to the equal-weighted mean, because randomising the origin still splits data across as many as four cells in 2-D and eight in 3-D.

There is **no theoretical guarantee** that the minimum or maximum is correct. The plot is a diagnostic, not an objective function. In practice:

- the **first** clear minimum or plateau is often the correct one;
- read it together with the data spacing, not in isolation;
- if several plateaus exist, use the data configuration and a data spacing model to choose.

## Parameter selection

### Stationary domains

Decluster **within each stationary domain separately**. Pooling across domains mixes populations and defeats the purpose. Domain-by-domain declustering can create edge effects or over-weighting where a domain pinches out; this is difficult to avoid entirely, so check narrow and tapering domains.

### 2-D versus 3-D

All geology is 3-D, but 2-D declustering is often correct and is **preferable** because it carries less risk of unexpected weighting.

Use 2-D when:

- the variable is averaged across the full thickness of the deposit;
- drilling is perpendicular to the plane of greatest continuity and fully intersects a tabular or stratabound zone, so there is no clustering in the third dimension.

Use 3-D when:

- drilling is highly deviated and clustering exists in all three dimensions.

Special case: long horizontal wells with many data in a petroleum reservoir are problematic. A recommended approach is to **exclude the horizontal data from declustering and distribution inference**, then include them as conditioning data in later facies and property modelling.

### Coordinate system

The input coordinates should align with the **principal directions of sampling**. Most programs treat input X, Y and Z as those directions, so:

- rotate the data first if the sampling grid is oblique;
- flatten or unfold stratabound data so that the layer-parallel directions become X and Y.

Use a reasonable coordinate system and nominate the most important variable for the diagnostic plot and checking.

### Anisotropy

The declustering anisotropy should follow the **sampling anisotropy**, which usually follows the geological anisotropy.

| Setting | Guidance |
| --- | --- |
| Disseminated, nearly isotropic deposit | No anisotropy specification needed |
| 2-D declustering | Usually no anisotropy specification needed |
| Stratigraphic / layered deposit | Z:X ratio around 0.0025–0.01 (0.25–1%) may be required |
| Y:X ratio | Normally 1 |

The ratio applies to every cell size tested: as the X cell size changes, Y and Z are set from it. You can rerun with different ratios to understand sensitivity, but this rarely resolves ambiguity. **The choice of X cell size matters more than the anisotropy ratio.**

### Cell size range

- A cell size of zero gives the equal-weighted result, which anchors the plot.
- **Minimum:** the closest practical data spacing. Too small a minimum creates an impractical number of cells (memory or index-precision problems).
- **Maximum:** less than **half the domain extent** in X. Declustering is not like a variogram range; do not extend the maximum far beyond the domain.
- **Number of sizes:** normally **25–100** between the minimum and maximum.

A simple scheme is increments of the minimum size:

```
number of sizes = (max − min) / min + 1
```

For a 10,000-unit domain with a 100-unit minimum and a 4,000-unit maximum, that gives `(4000 − 100)/100 + 1 = 40` sizes: 100, 200, 300, …, 4000. Even spacing is convenient but not essential.

### Choosing the optimal cell size

The "correct" cell size is the data spacing in the **sparsely sampled** areas. It is not known exactly, which is why a range is tested.

A final choice should satisfy all three:

1. it is a reasonable size relative to the spacing of the sparsely sampled data;
2. it shows a near-minimum or a plateau on the diagnostic plot;
3. it looks like a reasonable spacing on the distribution of data spacing.

If the plot is ambiguous — for example a plateau at 1200–1600 units and another at 3000–4000 — the first plateau is often the right one, but confirm with the data configuration.

### Data spacing support

When the diagnostic plot does not give a clear answer, build a high-resolution data spacing model and plot its cumulative distribution:

- **lower tail** — clustered samples, where spacing is small;
- **steep middle** — where spacing is nearly constant;
- **upper tail** — spacing increasing toward the study-area borders.

Use the steep region and the upper tail to judge the spacing of sparsely sampled ground, then match it to the plot.

## Workflow

1. **Define stationary domains** and decluster each separately.
2. **Choose 2-D or 3-D** from the sampling geometry and whether the variable is thickness-averaged.
3. **Set the coordinate system** — rotate to principal sampling directions; flatten/unfold if stratabound.
4. **Set anisotropy** from the sampling/geology; default Y:X = 1, Z:X ≈ 1 for isotropic or 0.0025–0.01 for stratigraphic.
5. **Set the cell size range** from the closest practical spacing to less than half the X extent; use 25–100 sizes.
6. **Randomise origins** (≥100) and average the weights.
7. **Plot declustered mean versus cell size** and inspect for a minimum or plateau.
8. **Cross-check with data spacing** if the plot is ambiguous.
9. **Compute the representative distribution** — weighted mean, variance, quantiles and categorical proportions.
10. **Test sensitivity** to cell size and anisotropy, and record the choice.

## QC checklist

- [ ] Declustering is performed within stationary domains, not across them.
- [ ] 2-D versus 3-D is justified by the sampling geometry.
- [ ] Coordinates are rotated/flattened to the principal sampling directions.
- [ ] Anisotropy follows sampling/geology, not an arbitrary default.
- [ ] Cell size range starts near the closest practical spacing and ends below half the domain extent.
- [ ] Between 25 and 100 cell sizes are tested.
- [ ] At least 100 random origins are used, and the result is stable.
- [ ] The diagnostic plot shows a defensible minimum or plateau.
- [ ] The chosen size is consistent with the data spacing distribution.
- [ ] Weighted mean and quantiles differ from the raw equal-weighted values in an explainable direction.
- [ ] Categorical proportions are corrected with the same weights where appropriate.
- [ ] Multiple variables use the same weights only if they are equally sampled at all locations.
- [ ] The declustered distribution is used for global statistics and simulation, not to alter local estimates.

## Red flags and stop conditions

Revisit the work when:

- the cell size is a large fraction of the domain, so nearly all data fall in one cell;
- the diagnostic plot is flat or monotonic with no interpretable minimum/plateau and the data spacing does not resolve it;
- only a handful of cell sizes were tested;
- a single grid origin was used, or the weights change materially with origin;
- declustering was done across domain boundaries or across markedly different sample supports;
- the declustered mean equals the arithmetic mean by construction because cells were too small or too large;
- horizontal or deviated data dominate a 3-D declustering without justification;
- variables with unequal sampling share weights without debiasing or imputation;
- the weights are used to adjust local grades rather than global statistics;
- the chosen parameters and diagnostic evidence are not recorded.

## Reporting

State at minimum:

- domains declustered and the variable(s);
- 2-D or 3-D, and why;
- coordinate rotation, flattening or unfolding applied;
- anisotropy ratios;
- cell size minimum, maximum, number tested and selected size;
- number of random origins and evidence of stability;
- diagnostic plot summary and any data spacing support;
- weighted mean, variance and key quantiles versus raw values;
- categorical proportions before and after, if applicable;
- software and date.

## Reference

Deutsch, C.V. (2015). Cell Declustering Parameter Selection. In J.L. Deutsch (Ed.), *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/celldeclustering

The lesson is an educational resource, not a peer-reviewed journal article. It builds on Journel (1983), Deutsch (1989) and the GSLIB `declus` implementation; confirm software-specific defaults before relying on them.
