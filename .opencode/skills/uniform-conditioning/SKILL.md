---
name: Uniform Conditioning
description: Estimate recoverable reserves with uniform conditioning (UC) and localize the results with LUC; fit the discrete Gaussian model and Hermite anamorphosis, compute SMU and panel change-of-support coefficients, derive grade-tonnage curves from panel grades, and assign SMU grades spatially.
---

# Uniform Conditioning and LUC

Uniform conditioning (UC) estimates the recoverable reserves inside a mining panel from the estimated panel grade and a change-of-support model. It assumes that **if the panel grade is known, the distribution of SMUs within that panel is also known**.

UC produces tonnage and grade above cut-off at the SMU scale, but it does **not** say where the high- and low-grade SMUs are inside the panel. Localized Uniform Conditioning (LUC) adds that spatial assignment, producing a single SMU model suitable for mine planning.

## Scales

| Scale | Meaning |
| --- | --- |
| **Domain** | Stationary geological volume; all UC calculations are within a domain |
| **Data** | Drillhole composites at the sample support |
| **SMU** | Selective mining unit: the smallest volume mined separately; set by equipment, bench height and selectivity |
| **Panel** | Group of SMUs whose grade is estimated robustly and whose SMU distribution is inferred |

The panel is the conditioning unit. It should be large enough for a reliable panel grade — commonly about the drillhole spacing — and contain many SMUs. It must sit inside a stationary domain.

## The UC workflow

1. **Estimate the panel grades.** Use block kriging (ordinary kriging) on panels approximately the size of the drillhole spacing. Panel estimates are smooth and robust; local trends and non-stationarity are handled by the panel kriging. Do not try to estimate SMU grades directly from sparse exploration data.
2. **Fit the discrete Gaussian model (DGM)** to the data: a Gaussian anamorphosis with Hermite polynomials.
3. **Determine the change-of-support coefficients** for the SMU (`r`) and the panel (`r'`).
4. **Transform the panel estimates to Gaussian units** with the panel anamorphosis.
5. **Transform the cut-off grades to Gaussian units** with the SMU anamorphosis.
6. **Calculate the proportion and quantity of metal above each cut-off**, then the grade above cut-off.

## Gaussian anamorphosis

The anamorphosis maps the Gaussian variable `Y` to the grade `Z`:

```
Z(u) = Φ(Y(u)) ≈ Σ_{p=0}^{∞} φ_p · H_p[Y(u)]
```

where `φ_p` are fitted coefficients and `H_p` are Hermite polynomials. The number of terms is usually kept below about 100; more terms improve the fit but slow the calculations.

Checks:

- the experimental and modelled anamorphosis functions should be nearly identical;
- the fitted global distribution should reproduce the data histogram;
- the variance check `Var{Z} ≈ Σ_{p=1}^{∞} φ_p²` should hold. A large discrepancy means the anamorphosis fit is wrong.

## Change of support

The point anamorphosis is extended to a larger support `v` by a coefficient `r`:

```
Z(v) = Φ_v(Y(v)) ≈ Σ_{p=0}^{∞} r^p · φ_p · H_p[Y(v)]
```

The variance at the larger support follows dispersion-variance theory:

```
σ_v² = σ_u² − γ̄(v,v)
```

where `γ̄(v,v)` is the average variogram within the support. Since the Hermite terms are uncorrelated:

```
σ_v² = Σ_{p=1}^{∞} r^{2p} · φ_p²
```

Solve this for `r`. Do it twice:

- `r` for the SMU support, using `σ_v² = σ_u² − γ̄(v,v)`;
- `r'` for the panel support, using the **variance of the panel estimates** directly: `Var{Z*(V)} = Σ (r')^{2p} φ_p²`.

The guidebook advises against estimating the panel variance from average variogram values; use the panel estimates themselves.

The correlation between the panel and SMU Gaussian transforms is:

```
ρ(v,V) = r' / r
```

Both coefficients lie between 0 and 1, and `r' < r` because the panel is better informed and less variable than the SMU.

## Conditional SMU distribution

Given the panel Gaussian value `Y(V)`, the SMU Gaussian values within the panel have:

```
E[Y(v) | Y(V)] = (r'/r) · Y(V)
Var[Y(v) | Y(V)] = 1 − (r'/r)²
```

The conditional expectation line is not at 45°; that is a property of the bivariate Gaussian distribution, not evidence of conditional bias.

### Proportion above cut-off

For a cut-off `z_c` with Gaussian transform `y_c`:

```
P(z_c) = 1 − G[ (y_c − (r'/r)·Y(V)) / sqrt(1 − (r'/r)²) ]
```

where `G` is the standard normal CDF. Tonnes above cut-off are:

```
T(z_c) = P(z_c) · T_panel
```

### Quantity of metal and grade above cut-off

The metal quantity is the integral of the SMU anamorphosis over the conditional distribution above the cut-off:

```
Q(z_c) = ∫_{y_c}^{∞} Φ_v(y) · g(y | Y(V)) dy
```

It can be evaluated by numerical integration or from the fitted Hermite expansion. The grade above cut-off is:

```
M(z_c) = Q(z_c) / P(z_c)
```

This ratio becomes unstable when the proportion above cut-off falls below about 1%. Do not report a grade based on a handful of SMUs.

### Worked example (from the guidebook)

A 60 × 60 m panel with 10 × 10 m SMUs, six informing samples, panel grade 0.68, cut-off 0.80, `r = 0.79`, `r' = 0.67`:

```
Y(V) = 1.99
Yc   = 2.02
P(0.80) = 0.265
Q(0.80) = 0.252
grade   = 0.252 / 0.265 ≈ 0.95
```

## Assumptions and limitations

UC requires:

1. the Gaussian-transformed point, SMU and panel values to be **bivariate normal**;
2. the change-of-support model for the SMUs to extend to the panels.

These are no stronger than the assumptions behind the affine or indirect lognormal corrections.

Limitations:

- **UC gives no location.** It does not say where the ore-grade SMUs are inside the panel; they could be grouped or scattered. This is part of the method's premise: panel grades can be predicted reliably, SMU grades cannot.
- **No joint distribution.** UC does not provide joint uncertainty between panels or between SMUs. Simulation does.
- **Requires stationarity.** Two panels with the same estimated grade but different surrounding variability get the same recoverable reserves. That is only defensible within a stationary domain.
- **The change-of-support model dominates the result.** It matters most when panels are large and data sparse. Short-range variogram structure strongly affects the average variogram; test sensitivity to alternative variogram models.
- **Panel size matters.** A panel much smaller than the drill spacing gives a noisy, conditionally biased panel grade and invalidates the conditioning.

## Localized Uniform Conditioning (LUC)

LUC assigns the UC SMU grades to SMU locations, producing a single SMU model. It was proposed by Abzalov (2006) and is a localization method.

Required inputs:

- the UC SMU distribution for each panel;
- an SMU grid nested in the panels;
- a smooth **localizing variable** at the SMU scale, commonly an ordinary kriging model of the grade (or an E-type model).

Procedure, panel by panel:

1. Combine the SMU distributions within the panel into one panel CDF.
2. Discretize that CDF into as many equal-probability classes as there are SMUs in the panel.
3. Take a representative value from each class (mean is simple and unbiased; random values within the class can better capture the tails).
4. Rank the SMUs in the panel by the localizing variable.
5. Assign the lowest grade class to the lowest-ranked SMU, the second to the second, and so on.

The result reproduces the UC panel distribution while placing high grades in the areas the ranking variable considers more prospective.

LUC caveats:

- The localizing variable controls the spatial pattern; it must be smooth and correlated with grade.
- The model is only reliable at the **panel scale**, not at the individual-SMU scale.
- Transitions between panels can show artefacts: high values at one panel edge next to low values at another. Random panel assignment or random values within grade classes can reduce them.
- LUC does not preserve local conditional distributions, only the panel distribution.
- Do not use LUC for short-term grade control or detailed stope design; maintain the underlying probabilistic model for risk.

For the general localization algorithm and its application to simulation and MIK, see **Localization**.

## Practical guidance

- **Panel size:** about the drillhole spacing for UC; large enough to contain tens to hundreds of SMUs. Panels should be homogeneous and aligned with likely mining volumes.
- **SMU size:** bench height and a multiple of the grade-control spacing, consistent with the mining equipment and selectivity. In open pit, typically the bench height and 1–3 times the grade-control spacing.
- **Domains:** apply UC within stationary domains; do not pool populations.
- **Variogram:** the short-range structure controls the change of support; run sensitivity to the variogram model and range.
- **Calibration:** as production data become available, average blasthole data to SMU and panel size to check the change-of-support variance; tune the variogram locally if needed.
- **Comparison:** compare UC grade–tonnage curves with simulation, MIK/MGK and, where available, production.
- **Reporting:** UC is a recoverable-reserve method; state that it does not provide SMU locations unless LUC (or another localization) is applied.

## QC checklist

- [ ] Panels are approximately the drillhole spacing and contain many SMUs.
- [ ] Panel estimates are smooth, robust and free of obvious conditional bias.
- [ ] UC is applied within stationary domains.
- [ ] The anamorphosis fits the data (function, histogram and variance check).
- [ ] `r` and `r'` are solved and satisfy `0 < r' < r ≤ 1`.
- [ ] Panel variance comes from the panel estimates, not from an average variogram shortcut.
- [ ] Cut-offs are transformed with the SMU anamorphosis.
- [ ] Proportions, metal and grade are monotonic and plausible.
- [ ] Grades are not reported where the proportion above cut-off is below about 1%.
- [ ] Grade–tonnage curves are compared with an alternative method.
- [ ] Change of support is tested for sensitivity to the variogram.
- [ ] For LUC, the localizing variable is smooth and the panel assignment is documented.
- [ ] Panel-edge artefacts are inspected, not interpreted as geology.
- [ ] The underlying probabilistic model is retained for uncertainty work.

## Red flags and stop conditions

Revisit the work when:

- panels are much smaller than the drill spacing;
- panel estimates are noisy or conditionally biased;
- the anamorphosis does not reproduce the histogram or variance;
- `r` or `r'` cannot be solved, or `r' ≥ r`;
- the change of support is based on a single short-range variogram with no sensitivity;
- UC is used to make SMU-scale decisions without localization;
- LUC artefacts at panel edges are being treated as real grade patterns;
- grades are quoted where the proportion above cut-off is below 1%;
- domains are pooled or stationarity is ignored;
- no comparison with simulation, MIK/MGK or production exists.

## Reporting

Record:

- domains, panels, SMUs and their dimensions;
- panel estimation method and search;
- variogram model and anamorphosis (number of Hermite terms, coefficients, fit checks);
- `r` and `r'`, the variances used, and the correlation `r'/r`;
- cut-offs and the calculated proportions, tonnes, metal and grades;
- software and version;
- sensitivity to variogram and panel size;
- for LUC: the localizing variable, panel assignment, grade-class discretization and artefact checks;
- comparison with other methods or production.

## Related skills

UC depends on **Gaussian Transformation** for the anamorphosis, **Variography** for the change of support, **Kriging** for panel estimation and **Stationarity** for domains. LUC is one case of the general **Localization** workflow. **Conditional Simulation** is the main alternative for recoverable-reserve uncertainty. MIK and MGK are also alternatives.

## References

- Neufeld, C.T. (2005). *Guide to Recoverable Reserves with Uniform Conditioning*. CCG Guidebook Series Vol. 4, Centre for Computational Geostatistics, University of Alberta.
- Abzalov, M. (2006). Localised uniform conditioning (LUC): a new approach for direct modelling of small blocks. *Mathematical Geology*, 38(4), 393–411.
- Rivoirard, J. (1994). *Introduction to Disjunctive Kriging and Non-Linear Geostatistics*. Oxford University Press.
- Guibal, D. and Remacre, A. (1984). Local estimation of recoverable reserves: comparing various methods with the reality on a porphyry copper deposit. In *Geostatistics for Natural Resources Characterization*.
- Roth, C. and Deraisme, J. (2000). The information effect and estimating recoverable reserves. In *Geostatistics Congress*.
- Amihere, N. and Deutsch, C.V. (2022). Localization of Probabilistic Resource Models. In J.L. Deutsch (Ed.), *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/localization
