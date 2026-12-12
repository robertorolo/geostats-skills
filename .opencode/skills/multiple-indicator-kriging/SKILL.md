---
name: Multiple Indicator Kriging
description: Estimate local grade distributions and recoverable resources for continuous variables with MIK; select thresholds, model indicator variograms, krige probabilities, correct order relations, fill ccdfs, and apply SMU support corrections.
---

# Multiple Indicator Kriging

Multiple indicator kriging (MIK) estimates a local cumulative distribution (ccdf) of a continuous variable at each unsampled location. It is non-parametric: it makes no global distributional assumption and handles skewed grades, outliers and mixed populations better than most linear methods.

MIK is used for:

- local uncertainty and risk-qualified estimates;
- recoverable resources and grade–tonnage curves at an SMU scale;
- deposits with complex, non-Gaussian mineralisation where domaining is difficult.

MIK estimates the distribution at the **data/composite support**. Converting it to the SMU or block support requires an explicit support correction.

## Data prerequisites

- A stationary domain with manageable transitions to other domains.
- Composited data at a consistent support; compositing removes excessive short-scale noise while preserving important short-scale structure.
- Outliers managed as usual; MIK is more resistant than linear methods but not immune.
- Declustering weights for the representative global distribution.
- Enough data per threshold class for stable indicator variograms.

## Indicator coding and thresholds

For thresholds `z_k, k = 1…K`:

```
I(u; z_k) = 1 if Z(u) ≤ z_k, else 0
F(u; z_k) = E[I(u; z_k)] = P(Z(u) ≤ z_k)
```

The convention matters: this is a **cumulative-below** indicator. Some software uses exceedance indicators (`1` if above); invert the ccdf if so.

Threshold selection:

- usually **7–15 thresholds**;
- start with deciles of the declustered global distribution;
- move thresholds to inflection points of the global CDF;
- include the economic cut-off(s);
- aim for roughly equal metal in the upper classes, not equal grade width;
- keep at least about 4–5% of the data in each class;
- add thresholds where the indicator variogram changes abruptly; drop thresholds where the variogram and resolution do not change.

Too many thresholds increase order-relation problems; too few lose resolution.

## Indicator variograms

Model a directional variogram for each threshold. Indicator data are 0/1, so the variograms are often well behaved, but they still require care.

- Standardize the indicator variograms to compare them.
- Use a consistent model type (for example spherical or exponential) across thresholds.
- The variograms relate to the same underlying continuous variable, so ranges, nugget and anisotropy should change smoothly from one threshold to the next.
- Plot range, nugget and anisotropy versus threshold to check for abrupt discontinuities.
- Destructuration is common: high thresholds often show shorter ranges and different nugget behaviour than low thresholds.
- Use the same search plan for all thresholds. Changing the search between thresholds changes the data and creates non-physical probability variations and order-relation problems.

## Indicator kriging

At each location and threshold, krige the indicator:

```
F*(u; z_k) = Σ_α λ_α(u; z_k) · i(u_α; z_k)
```

Ordinary kriging is almost always used; the weights sum to one. Use:

- the same search neighbourhood and number of data for every threshold;
- a reasonably large search that samples all directions around the location;
- a search that is somewhat more isotropic than the variogram models, so no direction is starved;
- consistent quadrant/octant rules across thresholds.

The result is a set of estimated probabilities at the thresholds, not a complete CDF.

## Order relations

Independent kriging at each threshold can violate the axioms of a CDF:

```
F(u; z) ≥ F(u; z')  for z > z'
0 ≤ F(u; z) ≤ 1
```

Causes include poorly modelled variograms, inconsistent kriging plans, negative weights and too little data in a class.

Correction:

1. **Upward correction:** start at the lowest threshold; reset values to `[0,1]` and to at least the previous corrected value.
2. **Downward correction:** start at the highest threshold; reset values to `[0,1]` and to at most the next higher corrected value.
3. **Average** the two corrected sets.

Journel suggested investigating the implementation if deviations exceed 0.01; in practice a limit of about 0.05 is more reasonable. Many small deviations are tolerable; large or systematic ones are not.

A common source of trouble is a threshold class that contains no data: two thresholds then use the same indicator data but different variograms, producing inconsistent probabilities. Drop or merge empty classes.

## Completing the ccdf

The kriged probabilities exist only at the thresholds. Build a complete distribution by:

- interpolating between thresholds;
- extrapolating below the first and above the last threshold;
- imposing the data/domain minimum and maximum.

Simple linear interpolation between thresholds is common; power and hyperbolic tails are used. In practice it is better to use the **shape of the global declustered distribution**, rescaled to the local MIK probabilities and the specified minimum and maximum. This preserves the global shape while respecting the local probabilities.

From the completed distribution, extract about **200 equally spaced quantiles** per location for calculating statistics.

## Support and support correction

MIK estimates the distribution at the **data/composite support**, often treated as point support relative to the SMU. Recoverable reserves and block statistics require the **SMU/block support**.

What changes with support:

- the **mean** is unchanged for variables that average linearly;
- the **variance decreases** as support increases;
- the **shape** of the distribution changes;
- the **probability above a cut-off** and the **grade–tonnage curve** change.

The E-type mean is therefore support-invariant, but the distribution and the recoverable tonnage/grade are not.

### Correction options

| Method | Idea | Notes |
| --- | --- | --- |
| **Affine correction** | Rescale deviations from the mean by `σ_v/σ_u` | Simple; preserves the mean; approximate |
| **Indirect lognormal** | Lognormal-based variance correction | Preserves positivity; approximate |
| **Discrete Gaussian model (DGM)** | Gaussian anamorphosis plus support coefficient | More flexible and theoretically grounded; computationally heavier |
| **Simulation** | Simulate at fine support and average to SMU | Most flexible; bypasses the analytic correction |

For MIK there are many local distributions to correct, so affine or indirect lognormal corrections are common. DGM is appropriate but more demanding.

### Global versus local correction

A **global** change-of-support correction is often applied to every local distribution. This is a shortcut: the true change of support varies locally, and there is no fully satisfactory theory for a local correction. The global correction is an approximation that should be validated.

Practical procedure:

1. Compute the variance reduction from the point/composite support to the SMU using `σ_v² = σ_u² − γ̄(v,v)`.
2. Apply the chosen correction to each local distribution, preserving its local mean.
3. Recompute the probabilities, quantiles, variance and grade–tonnage curve.
4. Re-check order relations and sub-SMU proportions.
5. Compare with simulation or block kriging where possible.

### Sub-SMU proportions

After support correction, the upper tail may contain proportions smaller than one SMU, and the lower tail may contain waste proportions smaller than one SMU. These are not mineable as separate units.

- zero the upper proportions smaller than one SMU;
- fold lower waste proportions smaller than one SMU into the panel/block distribution;
- renormalize and re-check the CDF.

## Recoverable resources

From the corrected distribution at each location:

- **E-type mean:** average of the quantiles;
- **variance:** variance of the quantiles;
- **probability above cut-off:** fraction of quantiles above the cut-off;
- **ore grade:** average of the values above cut-off;
- **ore tonnage:** probability above cut-off times block tonnage;
- **waste tonnage:** total tonnage minus ore tonnage.

Aggregate by summing tonnage-weighted contributions. Report the distribution, not only the E-type.

## Limitations

- **Order relations** are the main practical drawback; expect corrections.
- **Top class:** the grade assigned to the highest threshold strongly affects metal; mean versus median or a trimmed/fitted top class is a judgement call.
- **Location unknown:** MIK gives the distribution, not the location of ore-grade SMUs within a panel. Localized indicator kriging (LIK) can assign values; see **Localization**.
- **Single variable:** MIK models one variable; multiple correlated elements are not handled jointly unless extended.
- **Data-hungry:** many thresholds and variograms require sufficient data.
- **No joint uncertainty:** MIK does not provide joint distributions across locations; simulation does.
- **Support correction is approximate**, especially the global shortcut.

## Workflow

1. Define the stationary domain and composite the data.
2. Compute declustering weights and the representative global CDF.
3. Select 7–15 thresholds using the criteria above.
4. Compute and model indicator variograms at each threshold; check smooth transitions.
5. Choose one kriging plan and apply it to every threshold.
6. Krige the indicator probabilities at all thresholds.
7. Correct order relations.
8. Complete each local ccdf by interpolation/extrapolation and global-shape scaling.
9. Extract quantiles and compute local statistics.
10. Apply the SMU/block support correction.
11. Apply sub-SMU and order-relation corrections.
12. Calculate recoverable tonnage, grade and grade–tonnage curves.
13. Validate against simulation, block kriging or production.
14. Document everything.

## QC checklist

- [ ] Domain is stationary and data are composited consistently.
- [ ] Declustering weights are used for the global distribution.
- [ ] 7–15 thresholds cover the distribution, the cut-off and the upper metal classes.
- [ ] Each class has enough data; empty classes were removed.
- [ ] Indicator variograms are directional, standardized and smoothly varying across thresholds.
- [ ] The same search plan is used for every threshold.
- [ ] Order relations are corrected and the magnitude of violations is reported.
- [ ] The ccdf is completed with a defensible interpolation and tail model.
- [ ] About 200 quantiles are extracted for statistics.
- [ ] The support correction is applied and documented.
- [ ] The E-type mean is checked for support invariance.
- [ ] Sub-SMU proportions are zeroed/folded and the CDF renormalized.
- [ ] Grade–tonnage curves are validated against an alternative method or production.
- [ ] The top-class grade treatment is documented.
- [ ] Localization is used if a single SMU model is required.

## Red flags and stop conditions

Revisit the work when:

- thresholds are too few, too many, or leave empty classes;
- indicator variograms jump abruptly between thresholds;
- the search plan changes between thresholds;
- order-relation deviations are large or systematic;
- the ccdf tails are arbitrary or the top class dominates metal;
- the support correction is applied globally without validation;
- sub-SMU proportions remain in the reported distribution;
- E-type is reported as if it were a recoverable grade;
- MIK is used for selective underground planning where SMU location matters;
- multiple correlated elements are treated independently;
- no comparison with simulation, block kriging or production exists.

## Reporting

Record:

- domain, variable, composites and declustering;
- thresholds, class counts and metal per class;
- indicator variogram models and transitions;
- kriging plan and order-relation correction;
- ccdf interpolation and tail model;
- quantile extraction;
- support correction method, variance reduction and validation;
- sub-SMU treatment;
- recoverable tonnage, grade and grade–tonnage curves;
- localization method, if used;
- software, date and author.

## Related skills

MIK depends on **Compositing**, **Declustering**, **Stationarity** and **Variography**. The support correction uses the same change-of-support ideas as **Uniform Conditioning**; **Localization** covers LIK. **Conditional Simulation** is the main alternative for joint uncertainty. **Multigaussian Kriging** is the parametric alternative when the Gaussian assumption is defensible.

## References

- Carvalho, D. and Deutsch, C.V. (2017). An Overview of Multiple Indicator Kriging. In J.L. Deutsch (Ed.), *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/mikoverview
- Journel, A.G. (1983). Nonparametric estimation of spatial distributions. *Journal of the International Association for Mathematical Geology*, 15(3), 445–468.
- Deutsch, C.V. and Journel, A.G. (1998). *GSLIB: Geostatistical Software Library and User's Guide*. Oxford University Press.
- Rossi, M.E. and Deutsch, C.V. (2014). *Mineral Resource Estimation*. Springer, Chapter 9.
- Hardtke, W., Allen, L. and Douglas, I. (2011). Localised indicator kriging. *35th APCOM Symposium*, 141–147.
