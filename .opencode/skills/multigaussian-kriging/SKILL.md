---
name: Multigaussian Kriging
description: Estimate local grade distributions and recoverable resources with multigaussian kriging; transform to normal scores, use simple kriging mean and variance, build conditional ccdfs, and apply point-to-SMU support corrections correctly.
---

# Multigaussian Kriging

Multigaussian kriging (MGK) is a parametric probabilistic estimator. It assumes the normal-score transformed variable is multivariate Gaussian, uses simple kriging to obtain the conditional mean and variance at each location, and constructs a Gaussian conditional distribution that is back-transformed to grade units.

MGK is used for:

- local uncertainty and probability maps;
- recoverable resources and grade–tonnage curves;
- risk-qualified estimates where a Gaussian model is defensible.

It is efficient and simple, but it is a maximum-entropy method and requires a valid multivariate Gaussian assumption. It estimates at the **data/point support**; SMU/block results need an explicit support correction.

## Gaussian framework

1. Transform the data to normal scores within each stationary domain; see **Gaussian Transformation**.
2. Model the normal-score variogram; see **Variography**.
3. At each location, simple kriging gives:

```
y*_SK(u) = Σ_α λ_α · y(u_α)
σ²_SK(u) = 1 − Σ_α λ_α · ρ(u − u_α)
```

4. The conditional distribution of the normal score is Gaussian:

```
[G(u; y | (n))]* = G[ (y − y*_SK(u)) / σ_SK(u) ]
```

5. Back-transform quantiles through the anamorphosis to grade units.

The conditional mean is `y*_SK`; the conditional variance is `σ²_SK`. The full ccdf follows from the standard normal CDF.

## Estimation modes

### Simple kriging

Simple kriging is the theoretically correct mode for MGK. It assumes a known stationary mean (zero in normal-score units) and gives the correct conditional Gaussian variance.

### Ordinary or trend kriging

MGK can be implemented with ordinary kriging or kriging with a trend on the normal scores, but:

- only the **simple kriging variance** is theoretically correct;
- OK and KT variances are inflated because of the constraints;
- the inflated variance biases the back-transformed distribution;
- the variance must be corrected, or the data detrended and the residuals treated as stationary with SK.

For KT, detrending the original data, transforming the residuals, and applying MGK with SK is often more robust than using the KT variance directly.

## Support and support correction

MGK produces a distribution at the **data/point support**. SMU and block decisions require the distribution at the **SMU/block support**. This is the same support problem as in uniform conditioning, and it must be handled explicitly.

What changes with support:

- the **mean** is unchanged for variables that average linearly;
- the **variance decreases** as support increases;
- the **distribution shape** changes;
- the **probability above cut-off**, ore tonnage and grade–tonnage curve change.

The E-type mean is support-invariant, but the distribution and the recoverable results are not.

### Option 1: block kriging in Gaussian space plus a block anamorphosis

Under the multigaussian model, block averages are also Gaussian. Estimate the block normal score by **block simple kriging**:

```
y*_SK(V) = Σ_α λ_α · y(u_α)
σ²_SK(V) = C(V,V) − Σ_α λ_α · C(v_α,V)
```

where `C(V,V)` is the block variance and `C(v_α,V)` is the average point-to-block covariance. The conditional distribution of `Y(V)` is Gaussian with these parameters.

Then map `Y(V)` to the block grade `Z(V)` through the **block anamorphosis** `Φ_V`, not the point anamorphosis. The block anamorphosis is obtained from the discrete Gaussian model (DGM) with the block change-of-support coefficient. This is a theoretically coherent support correction under the multigaussian model.

### Option 2: point MGK plus a change-of-support correction

Estimate the point ccdf with MGK, then apply a change-of-support model to each local distribution:

- **affine correction** — rescale deviations from the mean by `σ_v/σ_u`;
- **indirect lognormal** — lognormal-based variance correction;
- **DGM** — Gaussian anamorphosis with a support coefficient.

This is practical and common, but it is an approximation: the local correction is usually a global one, and the true support effect varies locally.

### Option 3: simulate and average

Simulate point values conditional to the data, average each realization to the SMU/block size, and build the block distribution from the realizations. This is the most flexible support correction and also provides joint uncertainty, but it is computationally heavier. See **Conditional Simulation**.

### Practical rules

- Never report a point-support probability as an SMU probability.
- Do not back-transform a point quantile and call it a block quantile.
- Preserve the local mean when correcting the variance.
- Check the variance reduction against `σ_v² = σ_u² − γ̄(v,v)`.
- Validate the support correction against simulation or production.
- The E-type mean can be compared directly across supports; the variance and grade–tonnage cannot.

## Recoverable resources

From the block-support ccdf:

- **E-type mean:** average of the back-transformed quantiles;
- **variance:** variance of the quantiles;
- **probability above cut-off:** `1 − F(z_c)`;
- **ore grade:** average of values above cut-off;
- **ore tonnage:** probability above cut-off times block tonnage;
- **waste tonnage:** total minus ore.

MGK gives a full local distribution; report quantiles and probabilities, not only the kriging mean.

## Checking the Gaussian assumption

A normal-score transform guarantees a Gaussian **univariate** distribution, not a multivariate one. Check:

- bivariate normality of normal-score pairs;
- scatterplots and bivariate QQ plots;
- symmetry of indicator variograms about the median;
- consistency of the model with geological continuity.

For practical mining applications the bivariate check is often the only one available; if it fails, MGK may be inappropriate.

## Limitations

- **Maximum entropy:** the Gaussian model produces the most disorganised realization consistent with the mean and covariance; it may not reproduce connectivity of extreme values.
- **Strict stationarity:** SK requires a known stationary mean; trends and non-stationarity must be handled explicitly.
- **Homoscedasticity:** the conditional variance is independent of the data values; real variables often show a proportional effect.
- **Back-transform sensitivity:** the inverse transform is sensitive to the conditional variance, especially in the tails; errors are amplified.
- **Support:** point results are not block results; a support correction is mandatory.
- **Multivariate:** a univariate transform does not guarantee a multivariate Gaussian; use the LMC and cokriging or a decorrelation transform for multiple variables.
- **Local conditional distributions** are Gaussian in normal-score space; the method may smooth or misrepresent complex local distributions.

## Workflow

1. Define the stationary domain and the data support.
2. Transform to normal scores; validate the transform.
3. Model the normal-score variogram.
4. Check bivariate/multivariate Gaussian behaviour.
5. Choose SK, or OK/KT with a variance correction or detrending.
6. Krige the conditional mean and variance at the required grid.
7. Build the point ccdf.
8. Apply the SMU/block support correction:
   - block SK plus block anamorphosis; or
   - point ccdf plus affine/indirect lognormal/DGM; or
   - simulation and averaging.
9. Back-transform quantiles to grade units.
10. Calculate E-type, variance, probabilities and grade–tonnage.
11. Validate against data, kriging, simulation or production.
12. Document.

## QC checklist

- [ ] Normal-score transform is valid and the variogram is stable.
- [ ] The multivariate Gaussian assumption was checked.
- [ ] SK is used, or the OK/KT variance was corrected or the data detrended.
- [ ] The conditional mean and variance are consistent.
- [ ] The point support and the SMU/block support are clearly distinguished.
- [ ] A support correction is applied before reporting block probabilities.
- [ ] The block anamorphosis or global correction is documented.
- [ ] The mean is preserved by the support correction.
- [ ] The variance reduction is checked against the variogram.
- [ ] Back-transformed quantiles and probabilities are plausible.
- [ ] E-type, variance and grade–tonnage are validated.
- [ ] The method is compared with MIK, UC or simulation where possible.
- [ ] Limitations and tails are documented.

## Red flags and stop conditions

Revisit the work when:

- the normal-score variogram is unstable or the transform is poor;
- the bivariate Gaussian check fails;
- OK/KT variances are used directly without correction;
- point-support probabilities are reported as SMU probabilities;
- the support correction is a global shortcut with no validation;
- the back-transformed distribution is implausible or dominated by tails;
- the conditional variance is treated as a local uncertainty measure without checking homoscedasticity;
- multiple variables are treated as independent;
- no comparison with an alternative method exists;
- the E-type is presented as the recoverable grade.

## Reporting

Record:

- domain, variable and support;
- normal-score transform and tail model;
- variogram model;
- kriging mode and variance treatment;
- Gaussian assumption checks;
- point ccdf and support correction method;
- block anamorphosis or global correction parameters;
- quantiles, E-type, variance, probabilities and grade–tonnage;
- validation and comparison with other methods;
- software, date and author.

## Related skills

MGK depends on **Gaussian Transformation**, **Variography**, **Stationarity** and **Kriging**. The support correction uses the same change-of-support machinery as **Uniform Conditioning**. **Conditional Simulation** provides the simulation-and-average alternative, and **Multiple Indicator Kriging** is the non-parametric alternative when the Gaussian assumption is weak.

## References

- Rossi, M.E. and Deutsch, C.V. (2014). *Mineral Resource Estimation*. Springer, Chapter 9.
- Goovaerts, P. (1997). *Geostatistics for Natural Resources Evaluation*. Oxford University Press.
- Journel, A.G. and Huijbregts, C.J. (1978). *Mining Geostatistics*. Academic Press.
- Rivoirard, J. (1994). *Introduction to Disjunctive Kriging and Non-Linear Geostatistics*. Oxford University Press.
- Verly, G. (1984). Estimation of spatial point and block distributions: the multigaussian model. PhD thesis, Stanford University.
