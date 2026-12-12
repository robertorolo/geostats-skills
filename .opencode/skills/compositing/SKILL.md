---
name: Compositing
description: Composite and regularize drillhole samples for geostatistical estimation; choose downhole, bench or domain methods, select and test composite length, handle end-of-hole remnants, distinguish blanks from zeros, and check the effect on mean, variance, variography and the final estimate.
---

# Compositing and Regularization of Drillhole Data

Compositing (regularization) transforms irregular drillhole samples into equal-length composites so that every sample carries the same support and the same weight in later statistics. It is not a cosmetic data-cleaning step: it changes the mean, the variance and the variogram, and therefore changes the estimate. Do it deliberately, test its sensitivity, and record exactly what was done.

Use this skill when you are:

- preparing drillhole data for variography, estimation or simulation;
- auditing how someone else composited a dataset;
- choosing a composite length, method or domain strategy;
- deciding what to do with end-of-hole remnants, gaps, blanks or below-detection values;
- reconciling a resource model against grade control.

## Definitions

- **Composite / regularized sample** — an equal-length value formed by length-weighting the raw samples that fall within it.
- **Support** — the volume (or length) over which a value is averaged. Compositing aims to give all samples equal support.
- **Length-weighted average** — the unbiased mean of unequal-length samples:

```
composite = Σ(length_i × value_i) / Σ(length_i)
```

This is the core operation. The arithmetic mean is only valid when all samples have equal length.

### Why the arithmetic mean is biased

If a 0.5 m sample at 2.0 g/t and a 3 m sample at 0.6 g/t are averaged arithmetically, they receive equal weight even though the short sample represents one-sixth of the length. Length-weighting gives the long, low-grade sample its proper influence.

Bias can go either way, depending on the grade–length relationship in the hole. In the paper's hypothetical gold/arsenic hole:

| Variable | Arithmetic mean | Length-weighted mean | Result |
| --- | --- | --- | --- |
| Au (g/t) | 1.05 | 0.80 | Arithmetic over-values gold |
| As (%) | 1.36 | 1.60 | Arithmetic under-values arsenic |

Do not assume compositing always lowers a grade. Check the direction per variable and per hole.

## Why compositing changes the variogram

As support increases, the variance of the variable decreases — Krige's relationship, the volume–variance or dispersion-variance effect. The practical consequences:

- **Longer composites** generally reduce the variance and the variogram sill; detail is lost and estimates become smoother.
- **Shorter composites** split existing samples, creating pairs with zero variance; this lowers the nugget effect while artificially increasing the overall variance as unlike values come into contact.
- Ranges may lengthen as the nugget falls, again producing smoother estimates.
- The variogram feeds kriging, simulation and change-of-support methods such as uniform conditioning, so any distortion propagates into the estimate.

The variogram model must be rebuilt at the chosen composite support; a model fitted to a different support is not transferable. See **Variography**.

The theoretical trend is not guaranteed in real data. In the paper's case study, one hole reversed it: variance increased as composite length increased because of a strong grade trend down the hole (0.86% to 5.39% Fe over six samples). Treat monotonic variance reduction as an expectation to test, not a law to assume.

Effects that look small globally can be material locally. A variance change concentrated in one part of a deposit can bias local grade control and reconciliation even when the global mean barely moves.

## Compositing methods

| Method | How it works | Use when | Cautions |
| --- | --- | --- | --- |
| **Downhole** | Splits the hole into regular lengths measured along the hole, regardless of orientation | Default for most datasets, especially multi-directional holes or when bench height is unknown | Interval boundaries are not aligned to benches or geology |
| **Bench** | Averages samples into fixed bench intervals (bench top to bench bottom) using length weighting | Open-pit models with near-vertical drilling | Not aligned to downhole geology; angled holes cross benches obliquely |
| **Domain** | Applies downhole or bench compositing separately inside each geological or grade domain | Domains are available and should not be smeared | Narrow domains plus long composites leave too few samples |

Notes:

- **Downhole** is the most common method and is appropriate in most scenarios, particularly when holes point in several directions and/or the future bench height is unknown.
- **Bench** compositing is common in open-pit work when drilling is nearly vertical, because the grade is then needed by bench rather than by downhole interval.
- **Domain** compositing can use either of the above. Its advantage is that sample-to-domain assignment is tested early: if a sample is wrongly inside or outside a domain, it is visible before estimation. Its main failure mode is a long composite length applied to a narrow domain, leaving only a handful of composites (or none) for estimation.
- **Compositing to the block height** is common practice but not automatically best practice. It is questionable when the block height is unknown or still being optimized, for example through Quantitative Kriging Neighbourhood Analysis (QKNA).

### The support-ratio reality check

Equal length is only a proxy for equal support. A composite of drill core represents a tiny fraction of a mining block. In the paper's example, a 15 cm diameter core regularized to 15 m gives a sample volume of 0.265 m³ and mass of 0.729 t, against a 25 × 25 × 15 m block of 9375 m³ and 25,781 t. The core-to-block volume ratio is about 2.83 × 10⁻⁵. Compositing the same core to 3 m instead gives three samples totalling 0.159 m³ (0.437 t) and a ratio of about 5.65 × 10⁻⁵.

The point is not that one ratio is correct. It is that compositing to a large length does not close the support gap, and it may buy that negligible gain at the cost of significant smoothing, a lower nugget and longer ranges.

## Choosing the composite length

There is no universal rule, and the literature says more about *how* to composite than about *what length* to use. A defensible selection process:

1. **Start from the raw sample-length distribution.** Record the modal length, the range and the proportion of samples at each length. The modal length is a natural lower reference because it avoids inventing finer resolution than the assay program provided.
2. **List the operational candidates.** Typical candidates are the modal raw length, the average drillhole spacing, the bench or flitch height, and the block height if it is already fixed. Add the narrowest domain width as an upper constraint.
3. **Test a range, not one value.** Composite at several lengths spanning the candidates and compare:
   - length-weighted mean against the raw length-weighted mean;
   - variance versus length;
   - nugget, sill and range of the downhole variogram;
   - number of composites per domain and per hole;
   - the resulting estimate or grade–tonnage curve.
4. **Investigate reversals and dips.** A variance that rises with length, or a sharp low-variance dip at a particular length, needs an explanation before it is accepted. In the case study, low-variance dips appeared at multiples of the modal 3 m sample length, consistent with splitting and re-alignment of the original samples. That is a diagnostic, not proof that 3 m is the right length.
5. **Do not optimize the composite length against a block size you are still choosing.** If block size is under QKNA, decouple the two decisions and revisit the composite length afterwards.
6. **Record the chosen length and the alternatives tested**, with the reason.

Practical failure modes:

- **Too short** — artificially high variance, depressed nugget, many near-duplicate samples, and a false sense of resolution.
- **Too long** — lost detail, reduced variance and sill, too few sample pairs, and domains starved of composites. Very long composites may contain only a handful of original samples and lose coherency.

### Sample type and diameter

Equal length does not guarantee equal support if core diameter, sample type or recovery varies. Historic datasets often mix drilling types and sampling methods; RC or RAB chips can even represent an entire hole in one sample. Composite within sample type where possible, or test the effect of mixing. Do not silently combine supports.

## End-of-hole remnants

At the bottom of a hole — and at the end of any interval inside a gap — a remainder shorter than the composite length is left over. Decide explicitly whether to keep or discard it.

- **Common rule of thumb:** use half the composite length as the cut-off. For 3 m composites, keep a remnant of at least 1.5 m and discard anything shorter.
- **Do not apply the rule blindly.** Low core recovery is often associated with weak ground near mineralization (for example Mississippi Valley-type lead–zinc and epithermal gold). In those settings the remaining length may correlate with grade, so discarding short remnants can bias the result.
- Some practitioners keep remnants well below half a composite when the lost core is related to the mineralized zone.
- Whatever the policy, apply it consistently, quantify how much length is discarded per hole, and test the sensitivity of the estimate to the cut-off.

## Blanks versus zeros

These are different data and must be treated differently:

| Type | Meaning | Typical cause |
| --- | --- | --- |
| **Blank** | No value or assay recorded; missing | Sample lost during drilling, insufficient sample for analysis, lost during analysis, lost when digitizing old data |
| **Zero** | A value is recorded and is genuinely zero | Analysis returned zero, or a result below the detection limit was assigned zero |

The distinction is not always obvious in a database, and it matters:

- Converting blanks to zeros forces un-sampled ground to contribute zero grade. In the case study this significantly reduced the average and changed the variance.
- Converting true zeros to blanks removes genuine low values and also changes the variance, though the direction is not uniform across holes.
- Any change to the variance changes the variogram and everything downstream.

Rules:

1. **Classify gaps from evidence, not convenience.** Establish whether each gap is lack of sample or lack of grade. Ask the project geologist and check drilling and recovery records.
2. **Never fill a blank with zero by default.** Leave it as a gap, or use an explicitly documented imputation if the method requires it.
3. **Decide a below-detection-limit policy once** — zero, half the detection limit, or a censored-data method — and apply it consistently across the dataset.
4. **Preserve the original values and flags.** Keep the raw table and a field recording the treatment so the decision can be reversed.

## Workflow

1. **Audit the raw data before compositing.**
   - Sample-length distribution, modal length and range.
   - Gaps (position and length), overlaps, duplicates and zero-length intervals.
   - Drilling and sampling type, core diameter and recovery.
   - Assay detection limits and how below-limit values are stored.
   - Domain and lithology codes, and whether they are consistent with the intervals.
2. **Classify gaps and below-detection values** as blanks, zeros or censored values, with evidence.
3. **Choose the method and domain strategy.** Downhole by default; bench for near-vertical open-pit work; domains applied separately. Confirm that composites will not cross domain boundaries.
4. **Choose candidate lengths** from the modal raw length, drill spacing, bench/block height and domain width. Test several.
5. **Composite on a copy.** Preserve the raw data, record software, method, length, domain field, end-of-hole rule and blank/zero/below-detection policy.
6. **Quality-control the output** (see the checklist below).
7. **Test the downstream effect.** Rebuild the variogram at the chosen length and at least one alternative; run the estimate or grade–tonnage calculation at both and compare.
8. **Document and reconcile.** Report the composite statistics against the raw length-weighted statistics and explain any difference.

## QC checklist

- [ ] Composite mean equals the raw **length-weighted** mean within each domain (globally, before estimation).
- [ ] The direction of the raw arithmetic-versus-length-weighted difference is understood for each variable.
- [ ] Composite length, method and domain field are recorded.
- [ ] No composite crosses a domain or lithology boundary it should respect.
- [ ] No composite is longer than the chosen length (except a deliberately kept end-of-hole remnant).
- [ ] End-of-hole remnants are quantified: length kept, length discarded, per hole.
- [ ] Blanks remain gaps; zeros remain zeros; below-detection policy is consistent.
- [ ] Sample counts per domain and per hole are sufficient for the planned variography and estimation.
- [ ] Variance-versus-length behaviour has been inspected; reversals and dips are explained.
- [ ] Variogram nugget, sill and range have been compared across at least two composite lengths.
- [ ] The estimate or grade–tonnage result has been checked for sensitivity to the composite length.
- [ ] Raw data and a record of every transformation are retained.

## Red flags and stop conditions

Escalate or redo the work when:

- the composite length is longer than, or a large fraction of, the narrowest domain;
- a domain or hole is left with only one or two composites;
- blanks have been converted to zeros without documented evidence;
- composite means differ from the raw length-weighted means without an explanation;
- variance rises with composite length across most holes (possible trend, domaining or data problem);
- different sample types or core diameters are mixed without testing;
- an end-of-hole rule discards a large share of the sampled length, especially near mineralization;
- variography or estimation proceeds without any sensitivity test on composite length;
- no one can say what length, method or gap policy was used.

## Reporting

State at minimum:

- compositing method (downhole, bench or domain) and domain field;
- composite length selected, and the alternatives tested;
- end-of-hole remnant rule and the length kept/discarded;
- blank, zero and below-detection-limit policy;
- sample type and diameter handling;
- number of samples before and after, by domain;
- raw length-weighted mean versus composite mean, and variance before and after;
- effect on the variogram and on the estimate;
- software and date.

This lets a reviewer reproduce the composites and judge whether the choice is fit for the estimate.

## Reference

Palmer, L.W. 2024. Compositing and regularization of drillhole data for geostatistical resource estimation. *Journal of the Southern African Institute of Mining and Metallurgy*, vol. 124, no. 6, pp. 331–338. http://dx.doi.org/10.17159/2411-9717/258/2024

The source is a peer-reviewed journal article. Its case study is a kaolinized granite in Cornwall (eight DC holes, Fe by XRF, raw samples mostly 2–5 m, gaps of 1–5 m, composited from 0.5 m to 20 m). Use it as evidence for the mechanisms above, not as a universal recipe for length selection.
