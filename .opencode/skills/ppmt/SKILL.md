---
name: PPMT
description: Apply the projection pursuit multivariate transform (PPMT) for multivariate Gaussian simulation; normal score and sphere the data, remove complex dependence by projection pursuit, set stopping criteria, back-transform, and validate reproduction.
---

# Projection Pursuit Multivariate Transform (PPMT)

PPMT is a multivariate Gaussian transform. It makes a set of correlated variables both **uncorrelated and multivariate Gaussian**, so they can be simulated independently and then back-transformed to restore the original dependence and units.

It is the practical alternative to linear decorrelation when the variables show complex dependence: non-linearity, heteroscedasticity, constraints, or relationships not captured by a correlation coefficient.

## Why linear decorrelation is not enough

PCA, sphereing and MAF remove **linear** dependence. They do not guarantee that the transformed variables are independent. After a normal score transform of the decorrelated variables, residual dependence can remain, and simulated realizations then fail to reproduce the original multivariate distribution, cross-variograms and sometimes the histograms.

The standard linear workflow is:

1. standardize or normal score;
2. apply a linear decorrelation transform;
3. normal score the decorrelated variables;
4. simulate independently under a multiGaussian assumption;
5. back-transform.

Step 3 can reintroduce correlation, and step 4 is only valid if the transformed variables are truly multivariate Gaussian. PPMT addresses both by making the data multiGaussian before simulation.

## Why multiGaussian transforms work

If the transformed variables are uncorrelated **and** multivariate Gaussian, they are independent by definition. Independent simulation is then valid. The back-transform restores the original complexity.

The stepwise conditional transform is the classical multiGaussian transform, but its binning becomes difficult beyond about 2–4 variables. PPMT uses projection pursuit instead, scales to more variables, and requires fewer implementation parameters.

## Transform steps

PPMT has two parts: pre-processing and projection pursuit.

### 1. Pre-processing

**Normal score transform.** Each variable is transformed to a standard normal distribution:

```
y(α,i) = G⁻¹( F_i( z(α,i) ) )
```

where `F_i` is the CDF of variable `i` and `G⁻¹` is the inverse standard normal CDF. The result is univariate standard Gaussian, which also makes the covariance calculation more robust.

**Data sphereing.** Compute the covariance matrix of the normal scores:

```
C(i,j) = (1/n) Σ_α y(α,i) · y(α,j)
```

Spectral decomposition:

```
Σ = V D Vᵀ
```

Apply spectral decomposition sphereing (SDS):

```
X = Y V D^(-1/2) Vᵀ
```

`X` has an identity covariance matrix: unit variance and zero correlation. The `Vᵀ` rotation minimizes mixing of the original variables, so each `X_i` remains close to its corresponding `Y_i`. This helps preserve the individual variograms through the transform.

At this point the data are uncorrelated, but complex dependence remains.

### 2. Projection pursuit

A projection of the data onto a unit vector `θ` is:

```
p = X θ
```

If `X` were multivariate Gaussian, every projection `p` would be univariate Gaussian. Define a **projection index** `I(θ)` that measures univariate non-Gaussianity; it is zero for a perfectly Gaussian projection. Projection pursuit searches for the `θ` that maximizes `I(θ)` — the direction with the most non-Gaussian structure.

Once the optimal `θ` is found:

1. Build an orthogonal matrix whose first column is `θ`:

```
U = [θ, φ_1, φ_2, …, φ_{k−1}]
```

using Gram-Schmidt for the remaining unit vectors.

2. Rotate the data:

```
X U = [p, Xφ_1, Xφ_2, …, Xφ_{k−1}]
```

3. Apply a normal score transform `Θ` to the first column only, leaving the other orthogonal directions unchanged:

```
Θ(X U) = [p̃, Xφ_1, Xφ_2, …, Xφ_{k−1}]
```

4. Rotate back to the original basis:

```
X̃ = Θ(X U) Uᵀ
```

The projection along `θ` is now standard Gaussian, so `I(θ) = 0`. Repeat the search on `X̃` to find and remove the next most non-Gaussian direction.

Each iteration is a gentle rotation plus a one-dimensional normal score transform, which is why the original variable characteristics and variograms are relatively well preserved.

## Stopping criteria

Choosing when to stop is not trivial. With more variables `k` and fewer samples `n`, even a random sample from a multivariate Gaussian looks non-Gaussian. A fixed projection-index threshold is therefore not meaningful on its own.

The practical approach is a bootstrap reference:

1. Draw `m` random samples of matching `k` and `n` from the Gaussian CDF.
2. For each, compute projection indices along `k` random orthogonal directions.
3. Build the distribution of reference projection indices.
4. Choose a target percentile:
   - **P01** — very Gaussian; stricter, more iterations;
   - **P99** — barely Gaussian; looser, fewer iterations.
5. Stop when the maximum projection index falls below the target, or at a maximum iteration count.

The target should be documented. In the lesson's two-variable example, a P01 target stopped after 14 iterations. In the six-variable nickel laterite example, 150 iterations reached only P13; because the variables were virtually uncorrelated and the maximum index was below 87% of the reference indices, independent simulation was still considered reasonable.

## Back-transform

The back-transform reverses the sequence:

1. inverse projection-pursuit transforms, in reverse order;
2. inverse sphereing;
3. inverse normal score transforms;
4. restore original units.

For simulation, the same forward transform is applied to the conditioning data, the transformed variables are simulated independently, and the back-transform is applied to each realization.

## Practical considerations for simulation

### Simulated realizations may not be standard Gaussian

The theory assumes both the transformed data and the simulated realizations are standard multivariate Gaussian. In practice, realizations may have a variance less than one, for example when the variogram range is large relative to the model domain. The mismatch between data and realizations in Gaussian units leads to a mismatch in original units after back-transformation, and the original histograms may not be reproduced.

Options:

- apply histogram corrections in Gaussian space, original space, or both;
- check the realization variance and the reproduction of the input distribution;
- use a simulation method or search that better preserves the variance.

Do not assume that a clean forward transform guarantees a clean back-transformed realization.

### Fit variograms to the normal-score variables

The variogram model used to simulate each transformed variable `X̃_i` should be fitted to the corresponding **normal-score** variable `Y_i` from the first pre-processing step, not to `X̃_i` itself.

Removing multivariate dependence can destructure spatial continuity, so the variograms of `X̃_i` may not represent the original spatial structure. Each `Y_i` is heavily loaded on `X̃_i`, and fitting to `Y_i` has been found to reproduce the original variograms best after simulation and back-transformation.

### High dimension and sparse data

PPMT performs best with **smaller `k` and larger `n`**. With large `k` (for example more than about 10) and small `n` (for example fewer than 1000), the multivariate space is sparsely sampled. A simulated node may fall far from the nearest transformed data, and the interpolation implicit in the back-transform can produce problematic values, including values outside physical constraints.

If this occurs, use a Gibbs sampler to populate the multivariate space with additional pseudo-data for the PPMT. The pseudo-data improves the transform but is not used to condition the simulation.

## Workflow

1. Assemble the multivariate data within a stationary domain; check outliers and constraints.
2. Normal score each variable.
3. Sphere the normal scores (SDS) and verify the identity covariance.
4. Run projection pursuit, recording the projection index and the chosen direction at each iteration.
5. Set and document the stopping criterion (percentile and maximum iterations).
6. Verify that the transformed data are uncorrelated and acceptably multiGaussian.
7. Fit variogram models to the normal-score variables `Y_i`.
8. Simulate the transformed variables independently.
9. Check that realizations are standard Gaussian; apply histogram corrections if needed.
10. Back-transform the realizations.
11. Validate histograms, variograms, cross-variograms and physical constraints against the original data.
12. Document the transform, iterations, stopping target and validation.

## QC checklist

- [ ] Variables are normal scored and outliers were addressed.
- [ ] Sphereing produces an identity covariance matrix.
- [ ] Projection pursuit reduces the projection index to the documented target.
- [ ] The stopping percentile and maximum iterations are recorded.
- [ ] Transformed variables are uncorrelated and acceptably multiGaussian.
- [ ] Variograms are fitted to the normal-score variables `Y_i`, not the PPMT variables.
- [ ] Realizations are checked for standard Gaussian variance.
- [ ] Histogram corrections are applied where needed.
- [ ] Back-transformed histograms, variograms and cross-variograms are validated.
- [ ] Physical constraints and limits are respected.
- [ ] Sparse multivariate space was addressed with pseudo-data if required.
- [ ] The full transform and back-transform are reproducible.

## Red flags and stop conditions

Revisit the transform when:

- a linear decorrelation transform is being used for clearly non-linear dependence;
- the normal score transform reintroduces correlation and this is ignored;
- the projection index is not reduced or the stopping target is arbitrary;
- the transformed variables remain visibly dependent;
- variograms are fitted to the PPMT variables instead of the normal-score variables;
- simulated realizations have variance far from one and no correction is made;
- back-transformed values violate physical constraints;
- `k` is large and `n` is small without pseudo-data;
- cross-variograms or multivariate scatter are not validated;
- the transform is treated as a black box with no diagnostics.

## Reporting

Record:

- variables, domain and data preparation;
- normal score and sphereing details;
- projection pursuit algorithm, projection index, iterations and directions;
- stopping percentile and maximum iterations;
- transformed covariance and Gaussianity diagnostics;
- variogram models fitted to the normal-score variables;
- simulation method and histogram corrections;
- back-transform and validation results;
- pseudo-data use, if any;
- software, date and author.

## Related skills

PPMT extends the linear decorrelation ideas in **PCA and MAF**. It is a multivariate alternative to **Gaussian Transformation** and is used with **Conditional Simulation**. The variograms are covered by **Variography**, and the final checks by **Simulation Validation**. Trend modeling with PPMT is covered by **Detrending**. PPMT requires isotopic data; see **Multivariate Data Imputation** for heterotopic data. Compositional variables require a log-ratio transform; see **Compositional Data**. PPMT is one option within the modern multivariate workflow described in **Resource Estimation Workflows**.

## References

- Barnett, R.M. (2017). Projection Pursuit Multivariate Transform. In J.L. Deutsch (Ed.), *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/ppmt
- Barnett, R.M., Manchuk, J.G. and Deutsch, C.V. (2014). Projection pursuit multivariate transform. *Mathematical Geosciences*, 46, 337–359.
- Barnett, R.M., Manchuk, J.G. and Deutsch, C.V. (2016). The projection pursuit multivariate transform for improved continuous variable modeling. *SPE Journal*, 21(6), 2010–2026.
- Friedman, J.H. (1987). Exploratory projection pursuit. *Journal of the American Statistical Association*, 82, 249–266.
- Leuangthong, O. and Deutsch, C.V. (2003). Stepwise conditional transformation for simulation of multiple variables. *Mathematical Geology*, 35, 155–173.
