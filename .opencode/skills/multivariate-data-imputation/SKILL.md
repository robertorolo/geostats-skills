---
name: Multivariate Data Imputation
description: Impute missing variables in heterotopic geological data sets with Gaussian mixture models and Bayesian updating; fit GMMs with missing data, combine spatial and colocated conditional distributions, generate multiple imputations, and validate the completed data.
---

# Multivariate Data Imputation

Many multivariate geostatistical workflows require **isotopic** data: every variable measured at every location. Real geological data sets are usually **heterotopic**: some variables are missing at some locations, often because sampling was stopped or because a variable was not considered worth measuring.

The choice is to discard incomplete observations or to **impute** the missing values. Discarding is not neutral:

- it wastes expensive data;
- missingness is often not random — low values of a primary variable may not justify measuring the others;
- complete-case analysis of heterotopic data can bias the estimated distribution and every downstream model.

Imputation fills the missing values while preserving the measured ones and transferring the missing-data uncertainty into the final models.

## Missing-data mechanisms

- **MCAR** — missing completely at random; the missingness is independent of all values.
- **MAR** — missing at random; the missingness may depend on the observed values but is independent of the missing values given the observed ones.
- **MNAR** — missing not at random; the missingness depends on the missing values themselves.

The GMM/Bayesian-updating method described here is designed for **MAR**. If MNAR is plausible, the imputation may be biased and the mechanism must be discussed explicitly.

## Methods

| Method | Conditional distributions | Strengths | Limitations |
| --- | --- | --- | --- |
| **Parametric Gaussian** | Multivariate Gaussian | Very fast; strong conditioning from nearby/colocated data | Cannot capture non-linear or heteroscedastic complexity |
| **Non-parametric KDE + Gibbs** | Univariate kernel density + Gibbs sampler | Flexible; reproduces complex multivariate features | Computationally expensive; scales poorly; often uses only isotopic data for conditionals |
| **Semi-parametric GMM (SPGMM)** | Gaussian mixture model + Bayesian updating | Fast; captures multivariate complexity; uses heterotopic data in fitting | GMM fitting choices; still assumes MAR |

The GMM approach is the practical compromise: it keeps the flexibility of a non-parametric method but replaces one kernel per observation and a Gibbs sampler with a small number of Gaussian components and closed-form conditional distributions.

## Fitting a GMM with missing data

A Gaussian mixture with `g` components represents the density as:

```
f(y) = Σ_{i=1}^{g} π_i · φ(y; μ_i, Σ_i)
```

where `π_i` are component weights, `μ_i` are mean vectors, `Σ_i` are covariance matrices and `φ` is the multivariate Gaussian density.

The parameters are fitted by expectation maximization (EM):

- **E-step:** compute the responsibility of each component for each observation;
- **M-step:** update weights, means and covariances from the responsibilities;
- iterate until the log-likelihood changes by less than a small tolerance (for example `1e-10` times the likelihood).

Initialization matters; k-means++ is common. The EM algorithm converges to a local optimum, which is usually acceptable. Inspect the fitted components for instability or components that simply fit outliers.

### EM with missing data

For heterotopic observations, the EM algorithm is adapted:

- the multivariate Gaussian densities used in the E-step are **marginalized onto the observed variables**;
- before the M-step, each missing value is replaced by its conditional mean given the observed variables for that component;
- the covariance update includes a correction for the conditional variances, preventing the artificial variance reduction caused by replacing missing values with their conditional means.

This allows all observations — isotopic and heterotopic — to inform the GMM. Fitting only the isotopic subset would reintroduce the bias that imputation is meant to remove.

## Imputation workflow

### 1. Normal score transformation

Transform each variable independently to a marginally standard Gaussian distribution:

```
y(j,k) = G⁻¹( F_k( z(j,k) ) )
```

This is a univariate transform, so it is not affected by missing values in other variables. The resulting variables have mean zero and variance one.

### 2. Fit the GMM

Fit a GMM to the transformed multivariate data using EM with missing-data support. Because the variables are standard normal, the fitted marginals should also be approximately standard normal — check this.

### 3. Conditional distribution given spatial data

For the variable being imputed, use simple kriging with nearby observations of the same variable (including previously imputed values). The conditional distribution is Gaussian:

```
μ_s = Σ_j λ_j · y_j
σ_s² = 1 − Σ_j λ_j · C(l,j)
Σ_j λ_j · C(p,j) = C(l,p)
```

This captures the spatial continuity of the variable.

### 4. Conditional distribution given colocated data

Use the other observed (and previously imputed) variables at the same location. From the fitted GMM, compute the conditional distribution of the missing variable given the colocated values:

- for each Gaussian component, compute the conditional mean and covariance using the partitioned covariance matrix;
- update the component weights using the likelihood of the observed colocated values;
- combine the components into a conditional GMM;
- marginalize to the variable being imputed.

This captures the multivariate relationships at the same location.

### 5. Combine the two distributions

Combine the spatial and colocated conditional distributions with non-parametric Bayesian updating:

```
P(y | spatial, colocated) ∝
    φ(y; μ_s, σ_s) · Σ_i π_i' · φ(y; μ_c,i, σ_c,i) / φ(y; 0, 1)
```

where `π_i'` are the updated component weights from the colocated conditional GMM. The denominator is the standard normal prior.

The combination is an approximation: it assumes that the spatial observations of the same variable are independent of the colocated observations of the other variables. This assumption should be checked.

### 6. Draw and repeat

Draw a value from the combined distribution with Monte Carlo simulation. Treat the imputed value as observed for the subsequent missing values in the same realization. Once all missing values are filled, store the complete data set and restore the original state before generating the next realization.

## Multiple imputation

Generate **multiple complete data sets**, not one. Each complete data set is a plausible version of the truth. Run the geostatistical workflow on each one, producing a set of spatial realizations. The variability across the imputed data sets carries the missing-data uncertainty into the final resource or simulation model.

Using a single imputation understates uncertainty. The number of imputations should match the number of downstream realizations or be large enough for the uncertainty to stabilize.

## Practical settings

- **Apply within populations.** Fit and impute separately by rock type, domain or other stationary population; do not pool incompatible data.
- **Use all data in the GMM fit.** Include heterotopic observations; this is the main defence against MAR bias.
- **Choose the number of components carefully.** The paper used 15–20 components selected by visual inspection. Fewer components may under-fit complex relationships; too many may over-fit or produce unstable components. Split/merge EM or bootstrap are alternatives.
- **Check the GMM.** Inspect univariate and bivariate marginals, density contours and the fitted versus observed scatter. The standard-normal marginals should be reproduced.
- **Check the conditional distributions.** Compare the GMM conditional distributions with alternatives (for example KDE) and inspect the medians and quantiles, not only the means.
- **Normal scores.** The GMM is fitted in normal-score space; back-transform imputed values to original units when required.
- **Spatial and colocated information.** The method uses same-variable spatial data and other-variable colocated data. It does not model cross-variable spatial correlation; that is a limitation to state.

## Validation

Use known values where available (a synthetic missingness experiment or held-out data) and compare:

Univariate:

- mean and variance reproduction;
- correlation between true and imputed values;
- RMSE between true and imputed values;
- variogram reproduction, horizontal and vertical.

Bivariate:

- correlation reproduction between variables;
- RMSE of the bivariate density (for example KDE-based);
- scatterplots of true versus imputed values, with conditional bias checks.

Distributional:

- CDF reproduction;
- tail reproduction;
- Kolmogorov–Smirnov distance and quantile distance between conditional distributions from different methods;
- difference in conditional medians.

Downstream:

- run the full geostatistical workflow on each imputed data set;
- check that the final realizations reproduce the original data and uncertainty;
- compare resource estimates with and without imputation.

## Application example

A lateritic nickel data set contained Ni, Fe, SiO2 and MgO. The original data had 18,352 isotopic observations; missing values were then created synthetically to emulate MAR, with more missingness where Ni was low. Four rock types were modelled separately.

The GMM approach used 15–20 components and generated 100 realizations per rock type. Compared with the KDE + Gibbs approach:

- computational time was reduced by about two orders of magnitude (3–5× slower than the fully parametric method, versus 80–700× for KDE);
- average univariate performance was best for the GMM method (mean, variance, correlation, RMSE and variogram error);
- average bivariate performance was best for the GMM method (correlation error and bivariate density RMSE);
- CDF tails and horizontal variograms were reproduced better than with the parametric method.

The example also showed that fitting the GMM to all heterotopic data, rather than only the isotopic subset, reduces bias.

## Limitations

- Assumes **MAR**; MNAR is not handled.
- The Bayesian updating combination assumes independence between same-variable spatial data and other-variable colocated data; this is an approximation.
- Cross-variable spatial correlation is not explicitly modelled.
- Declustering weights are not included in the basic formulation; spatial preferential sampling may require them.
- The number of GMM components is a modelling choice; too few or too many components affect results.
- GMM fitting can produce unstable components or components driven by outliers.
- Still more expensive than a fully parametric Gaussian imputation, though far cheaper than KDE + Gibbs.

## Workflow

1. Define the populations/domains and the variables to impute.
2. Characterize the missing-data mechanism; document MCAR/MAR/MNAR assumptions.
3. Normal score each variable independently.
4. Fit a GMM with missing-data EM using all observations.
5. Check the GMM marginals, bivariate densities and component stability.
6. For each realization:
   - visit missing values sequentially;
   - compute the spatial conditional distribution by simple kriging;
   - compute the colocated conditional distribution from the GMM;
   - combine with Bayesian updating;
   - draw a value and treat it as observed;
   - restore the original state before the next realization.
7. Generate multiple complete data sets.
8. Validate against known values and against alternatives.
9. Run the downstream geostatistical workflow on each complete data set.
10. Document the imputation and its uncertainty.

## QC checklist

- [ ] Missing-data mechanism is discussed and MAR is defensible.
- [ ] Imputation is performed within homogeneous populations.
- [ ] All heterotopic data are used in the GMM fit.
- [ ] Variables are normal scored independently.
- [ ] GMM marginals are close to standard normal.
- [ ] The number of components is justified and checked for over/under-fitting.
- [ ] Components are inspected for instability and outlier-driven fits.
- [ ] Spatial conditional uses the correct variogram and search.
- [ ] Colocated conditional is derived correctly from the GMM.
- [ ] The Bayesian updating approximation is stated.
- [ ] Multiple imputations are generated, not one.
- [ ] Imputed values are treated as observed only within their realization.
- [ ] Validation covers univariate, bivariate, distributional and downstream checks.
- [ ] Conditional bias is checked.
- [ ] Results are compared with a parametric or KDE alternative.

## Red flags and stop conditions

Revisit the imputation when:

- incomplete observations are simply discarded;
- the missing-data mechanism is likely MNAR and is ignored;
- the GMM is fitted only to isotopic data;
- GMM marginals are far from standard normal;
- components are unstable or clearly fitting outliers;
- only one imputation is generated;
- imputed values are reused across realizations as if they were data;
- the spatial or colocated conditional distribution is mis-specified;
- validation uses only global means and ignores tails, variograms or bivariate structure;
- downstream models show conditional bias or unrealistic uncertainty;
- the method is presented as handling any missing-data mechanism.

## Reporting

Record:

- populations, variables and missingness pattern;
- missing-data mechanism assumed;
- normal score transforms;
- GMM specification: number of components, initialization, convergence, component checks;
- spatial conditional: variogram, search, kriging;
- colocated conditional: GMM conditional derivation and updated weights;
- Bayesian updating and its independence assumption;
- number of imputations and random seeds;
- validation metrics and comparisons;
- downstream workflow and uncertainty transfer;
- limitations and software.

## Related skills

Imputation is a preprocessing step for **PCA and MAF**, **PPMT**, **Gaussian Transformation** and **Conditional Simulation**, all of which need isotopic data. The spatial conditional uses **Kriging** and **Variography**; **Declustering** is relevant when sampling is preferential; **Simulation Validation** covers the downstream checks. Compositional missing values and zeros are covered by **Compositional Data**. Where imputation sits among the optional workflow steps is covered by **Resource Estimation Workflows**.

## References

- Silva, D.S.F. and Deutsch, C.V. (2018). Multivariate data imputation using Gaussian mixture models. *Spatial Statistics*, 27, 74–90. http://dx.doi.org/10.1016/j.spasta.2016.11.002
- Barnett, R.M. and Deutsch, C.V. (2015). Multivariate imputation of unequally sampled geological variables. *Mathematical Geosciences*.
- Little, R.J. and Rubin, D.B. (2014). *Statistical Analysis with Missing Data*. Wiley.
- McLachlan, G. and Krishnan, T. (2007). *The EM Algorithm and Extensions*. Wiley.
- McLachlan, G. and Peel, D. (2004). *Finite Mixture Models*. Wiley.
- Neufeld, C. and Deutsch, C.V. (2006). Data integration with non-parametric Bayesian updating. CCG Paper 2006-105.
