---
name: PCA and MAF
description: Decorrelate multivariate geostatistical data with PCA, data sphereing (DRS/SDS) or min/max autocorrelation factors (MAF); perform dimension reduction, validate cross-variograms, and back-transform modeled variables correctly.
---

# PCA, Sphereing and MAF

Multivariate geological variables are usually correlated. Independent geostatistical modelling of each variable violates the joint dependence and fails to reproduce cross-variograms. Linear decorrelation transforms solve this by rotating the variables into uncorrelated factors:

1. transform the correlated variables into factors;
2. model the factors independently;
3. back-transform the results to the original variables.

PCA, data sphereing and MAF are members of this family. They differ in what they decorrelate and whether they preserve dimension reduction.

## Data preparation

- **Standardize** each variable to mean zero and variance one before PCA:

```
y(α,i) = (z(α,i) − μ_i) / σ_i
```

With standardized variables the covariance matrix is also the correlation matrix.

- **Normal scores** can replace standardization. They have mean zero, variance one and no univariate outliers, which improves robustness of the covariance calculation and linear rotation. The transform is nonlinear, so back-transforming estimates directly can bias results; transforming a series of quantiles (as in PostMG) avoids that.
- **Check outliers.** The covariance matrix is very sensitive to them; erroneous outliers should be removed or treated before the decomposition.
- **Use a representative domain.** The covariance matrix must represent the population; pooling incompatible domains invalidates the rotation.

## PCA

### Transform

Compute the covariance matrix `Σ` of the standardized data `Y`:

```
C(i,j) = (1/n) Σ_α y(α,i) · y(α,j)
```

Spectral decomposition:

```
Σ = V D Vᵀ
```

where `V` is the orthogonal eigenvector matrix and `D` is diagonal with eigenvalues. The PCA transform is:

```
P = Y V
```

and the back-transform is:

```
Y = P Vᵀ
```

The principal components `P` are uncorrelated. Each eigenvalue `d_i` is the variance of `P_i` and the variability it explains:

```
explained variance of P_i = d_i / trace(D)
```

`P_1` explains the most variance, `P_2` the second most, and so on.

### Loadings

The loading of original variable `Y_i` on component `P_j` is:

```
ρ'(Y_i, P_j) = v(i,j) · sqrt(d_j) = ρ(Y_i, P_j) · σ_Yi
```

For standardized variables this is simply the correlation between `Y_i` and `P_j`. Loadings show which original variables drive each component and are useful for interpretation and for judging dimension reduction.

### Dimension reduction

If `l < k` components are retained, the back-transform uses only the first `l` rows of `Vᵀ`:

```
Y ≈ P' Vᵀ_l
```

The removed components explain the removed variance. Check the reconstruction against the original standardized data: the scatter should lie near the 45° line if the removed variability is negligible. PCA preserves dimension reduction because the components are ordered by explained variance.

A scree/elbow plot of eigenvalues helps decide how many components to keep. In a 53-element geochemical example, about 29 components were needed to explain 95% of the variability; in other datasets a clear elbow may allow far fewer.

### Limitation

PCA decorrelates the variables at **zero lag only**. It does not guarantee zero cross-variograms at nonzero lags. Independent modelling of PCA factors can therefore fail to reproduce the original cross-variograms.

## Data sphereing

Sphereing is a direct extension of PCA that also standardizes the transformed variables to unit variance, giving an identity covariance matrix.

### Dimension reduction sphereing (DRS)

```
W = Y S^(-1/2),     S^(-1/2) = V D^(-1/2)
```

Equivalently, divide each principal component by its standard deviation:

```
W = P D^(-1/2)
```

The back-transform is:

```
Y = W D^(1/2) Vᵀ
```

DRS preserves the PCA rotation and the PCA loading structure, but makes all transformed variances one. It therefore preserves PCA-style dimension reduction.

### Spectral decomposition sphereing (SDS)

```
X = Y S^(-1/2),     S^(-1/2) = V D^(-1/2) Vᵀ
```

The extra `Vᵀ` rotates the standardized components back toward the original variable basis. This minimizes mixing of the original variables: each transformed variable remains closer to its corresponding original variable.

Consequences:

- the SDS variograms are closer to the original variograms than the DRS variograms;
- simulated SDS variables are more likely to reproduce the original variograms after back-transform;
- SDS **does not preserve PCA-style dimension reduction**, because the factors are no longer ordered by explained variance.

Back-transform:

```
Y = X V D^(1/2) Vᵀ
```

## Min/max autocorrelation factors (MAF)

### Motivation

PCA, DRS and SDS decorrelate at `h = 0` but leave nonzero cross-variograms at other lags. Independent simulation in the presence of those cross-variograms will not reproduce the original variograms and cross-variograms.

MAF applies a second rotation so that the factors are uncorrelated at `h = 0` **and at one nonzero lag `r`**. If the spatial correlation follows a two-structure linear model of coregionalization (LMC) with different normalized variogram values at `r`, the factors are uncorrelated at all lags. Even when that model is not exact, MAF usually improves cross-correlation reproduction compared with PCA.

### Transform

1. Spectral decomposition of the covariance matrix: `Σ_Y = V_Y D_Y V_Yᵀ`.
2. Apply DRS or SDS. The lesson uses SDS:

```
X = Y V_Y D_Y^(-1/2) V_Yᵀ
```

3. Compute the variogram matrix `Γ_X` at a chosen lag `r > 0`:

```
γ(i,j; r) = 1/(2n(r)) Σ_α [x_i(u_α) − x_i(u_α + r)] · [x_j(u_α) − x_j(u_α + r)]
```

4. Spectral decomposition: `Γ_X = V_X D_X V_Xᵀ`.
5. MAF transform:

```
M = X V_X
```

Back-transform:

```
Y = M A^(-1),     A = V_Y D_Y^(-1/2) V_Yᵀ V_X
```

### MAF eigenvalues and lag selection

The diagonal entries of `D_X` satisfy:

```
d_i = 1 − C_ii(r) = γ_ii(r)
```

They are the autocorrelation/variogram values at the chosen lag, not variance-explained values. Smaller eigenvalues mean more continuous factors; larger eigenvalues mean more variable factors.

Lag selection:

- `r` must be greater than zero;
- a smaller `r` removes short-scale cross-correlation, which is usually the priority;
- a lag near the smallest data spacing can help infer the nugget from `D_X`;
- iterative runs with different `r` and inspection of the resulting cross-variograms are the practical way to choose;
- there is no universal optimal `r`.

### Dimension reduction with MAF

MAF also allows retaining fewer factors, but the eigenvalues mean something different from PCA: they measure spatial variability at `r`, not total variance explained. Factors with large eigenvalues are the most variable at `r` and may be near-random (pure nugget); removing them can be desirable. Factors with small eigenvalues are the most continuous. Do not apply PCA's explained-variance logic to MAF eigenvalues.

### Limitation

MAF is still a linear transform. It cannot capture nonlinear or higher-order multivariate dependence. For complex multivariate relationships, a Gaussian-based transform such as the projection pursuit multivariate transform (PPMT) may be required.

## Choosing a transform

| Transform | Decorrelates | Variance | Dimension reduction | Main use |
| --- | --- | --- | --- | --- |
| **PCA** | `h = 0` | Ordered eigenvalues | Yes | Simple decorrelation and reduction |
| **DRS** | `h = 0` | Unit for all factors | Yes | PCA-like transform with standardized variances |
| **SDS** | `h = 0` | Unit for all factors | No | Minimal mixing; better variogram reproduction |
| **MAF** | `h = 0` and one lag `r` | Unit at `h = 0`; spatial eigenvalues | Yes, with different meaning | Better cross-variogram reproduction |
| **PPMT** | Nonlinear dependence | — | — | Complex multivariate distributions |

Practical guidance:

- Use PCA when the main goal is exploration or simple dimension reduction.
- Use SDS when you want to preserve the original variable character and variograms in simulation.
- Use MAF when cross-variogram reproduction matters and a linear two-structure LMC is defensible.
- Use PPMT or another nonlinear transform when the multivariate distribution is strongly non-Gaussian.

## Validation

For the forward transform:

- the covariance matrix of the transformed variables should be identity (or diagonal for PCA);
- cross-variograms should be zero at `h = 0`;
- for MAF, cross-variograms should be near zero at the chosen lag `r`;
- the transformed variograms should be plausible and stable;
- SDS/MAF variograms should be closer to the original variograms than DRS variograms.

For the back-transform:

- reproduce the original covariance/correlation matrix;
- reproduce the original variograms and cross-variograms after simulation;
- compare simulated realizations with the input data and with an undeformed model;
- check that dimension reduction has not removed meaningful structure.

## Workflow

1. Assemble a representative multivariate dataset within a stationary domain.
2. Check and treat outliers.
3. Standardize or normal-score transform each variable.
4. Compute and inspect the covariance/correlation matrix.
5. Choose the transform: PCA, DRS, SDS or MAF.
6. For MAF, choose the decorrelation lag `r` and iterate if necessary.
7. Validate decorrelation at `h = 0` and at `r`; inspect cross-variograms.
8. Model the transformed variables independently (variograms, simulation or kriging).
9. Back-transform the results.
10. Validate the back-transformed covariances, variograms and cross-variograms.
11. Decide on dimension reduction, if any, and document the retained variability.
12. Document the transform matrices, lag and validation.

## QC checklist

- [ ] Variables are standardized or normal-scored and outliers were addressed.
- [ ] The covariance matrix is representative of the domain.
- [ ] PCA eigenvalues and loadings are inspected.
- [ ] The forward transform produces the expected covariance structure.
- [ ] Cross-variograms are checked at `h = 0` and at nonzero lags.
- [ ] MAF lag `r` is documented and justified.
- [ ] MAF cross-variograms are near zero at `r`.
- [ ] Dimension reduction retains enough variability and is justified.
- [ ] The back-transform reproduces the original covariance.
- [ ] Simulated realizations reproduce original variograms and cross-variograms.
- [ ] The transform type and matrices are recorded.
- [ ] Linear-transform limitations are stated.

## Red flags and stop conditions

Revisit the transform when:

- outliers dominate the covariance matrix;
- the covariance matrix is not representative of the domain;
- PCA is assumed to decorrelate at all lags;
- cross-variograms remain large after PCA or sphereing and are ignored;
- MAF lag is arbitrary and not validated;
- dimension reduction removes components with meaningful variance;
- SDS is used with PCA-style dimension reduction;
- MAF eigenvalues are interpreted as explained variance;
- the back-transform does not reproduce the original covariance;
- the multivariate distribution is strongly nonlinear and a linear transform is used without checking;
- simulated cross-variograms are not validated.

## Reporting

Record:

- variables, domain and data preparation;
- standardization or normal-score transform;
- covariance/correlation matrix and outliers;
- transform chosen (PCA, DRS, SDS, MAF);
- eigenvalues, loadings and retained components;
- MAF lag and cross-variogram validation;
- transform and back-transform matrices;
- independent modelling of factors;
- back-transform validation and cross-variogram reproduction;
- limitations and software.

## Related skills

The decorrelated factors are usually modelled with **Conditional Simulation** or **Kriging**. The underlying spatial dependence is described by **Variography** and the LMC; **Gaussian Transformation** is the alternative preprocessing for Gaussian methods. **Simulation Validation** covers checking the final realizations. For complex nonlinear multivariate dependence, see **PPMT**. Heterotopic data must be imputed before the linear transforms; see **Multivariate Data Imputation**. Compositional variables require a log-ratio transform first; see **Compositional Data**. The role of decorrelation in a complete study is covered by **Resource Estimation Workflows**.

## References

- Barnett, R.M. (2017). Principal Component Analysis. In J.L. Deutsch (Ed.), *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/principalcomponentanalysis
- Barnett, R.M. (2017). Sphereing and Min/Max Autocorrelation Factors. In J.L. Deutsch (Ed.), *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/sphereingmaf
- Switzer, P. and Green, A.A. (1984). Min/max autocorrelation factors for multivariate spatial imaging. Stanford University.
- Desbarats, A.J. and Dimitrakopoulos, R. (2000). Geostatistical simulation of regionalized pore-size distributions using min/max autocorrelation factors. *Mathematical Geology*, 32, 919–942.
- Barnett, R.M. and Deutsch, C.V. (2012). Practical implementation of non-linear transforms for modeling geometallurgical variables. In *Geostatistics Oslo 2012*.
- Journel, A.G. and Huijbregts, C.J. (1978). *Mining Geostatistics*. Academic Press.
