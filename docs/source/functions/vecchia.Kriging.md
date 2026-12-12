# Vecchia approximated log-likelihood (`method="vecchia(m)"`)


## Description

Fit a [`Kriging`](Kriging) model with the **Vecchia approximation** of the
log-likelihood instead of the exact one. Vecchia (1988) approximates the
joint density by the product of the conditionals of each observation given
its $m$ nearest previously-ordered neighbors, in a greedy maxmin ordering
(Guinness, 2018):

$$\log L \;\approx\; \sum_{i=1}^n \log p\!\left(y_i \mid y_{N(i)}\right),
\qquad |N(i)| \le m .$$

Each evaluation costs $O(n\,m^3)$ instead of $O(n^3)$, is a valid Gaussian
density (sparse inverse Cholesky factor), and is exact for $m = n-1$.
Profiling matches the exact likelihood: closed-form $\sigma^2$ and
GLS-profiled $\beta$ (all trends); the $\theta$-gradient is analytic.

Since libKriging 2.0 the approximation is a fit **method**, separate from the
**objective** (the criterion): `objective="LL"` (default) with
`method="vecchia(m)"`. The objectives `"LOO"` and `"LMP"` also have Vecchia
versions (noise-free models), and `"LL"` also with `noise="nugget"` or a
heteroskedastic `noise` vector. `method()` returns `"vecchia(m)"`,
`vecchia_neighbors()` the number $m$.

A Vecchia fit **never builds the exact $O(n^3)$ factorization**: $\beta$ and
$\sigma^2$ come from the Vecchia profile, and every later step takes the method
explicitly (see [Details](#details)).

:::{note}
`objective="LLVecchia(m)"`, the 1.2 spelling, was removed in 2.0: it raises an
error naming `objective="LL", method="vecchia(m)"`.
:::


## Usage

* Python
    ```python
    k = Kriging(y, X, kernel="matern5_2", method="vecchia(30)")
    mean, stdev, *_ = k.predict(Xnew, return_stdev=True, method="vecchia")
    ```
* R
    ```r
    k <- Kriging(y, X, kernel = "matern5_2", method = "vecchia(30)")
    p <- predict(k, Xnew, return_stdev = TRUE, method = "vecchia")
    ```
* Matlab/Octave
    ```octave
    k = Kriging(y, X, "matern5_2", "constant", false, "BFGS4", "LL", [], "none", [], "vecchia(30)")
    [mean, stdev] = k.predict(Xnew, true, false, false, "vecchia")
    ```
* Julia
    ```julia
    k = Kriging(y, X, "matern5_2"; method="vecchia(30)")
    p = predict(k, Xnew; method="vecchia")
    ```

`method="vecchia"` uses the default $m = 30$ neighbors.


## Details

* **The method is explicit at every step.** After a Vecchia fit,
  `predict`, `simulate`, `logLikelihood`, `leaveOneOut`, `logMargPost`, ...
  with the default `method="exact"` raise an error naming the method.
  `predict(..., method="vecchia")` is a local Vecchia predictor (Katzfuss &
  Guinness, 2021): each prediction point is conditioned on its own $m$
  nearest observations, $O(q\,m^3)$ for $q$ points. It gives the
  universal-kriging mean with the fitted $\beta$ but a simple-kriging variance
  (no covariance between prediction points). It is usable after any fit,
  exact ones included.
* **The exact model at the Vecchia estimate** is a separate exact fit with
  `optim="none"` and the fitted $\theta$ (see the example below).
* **When to use it.** The screening effect behind Vecchia is strong for
  Matérn-like kernels in low dimension: recommended for $d \lesssim 5$ and
  large $n$. In higher dimension, prefer [`NestedKriging`](NestedKriging),
  which is dimension-robust. The two combine:
  `NestedKriging(..., method="vecchia(m)")` estimates the common prior with
  one global Vecchia fit.
* **Choosing `m`.** $m \in [15, 50]$ is typical; the estimation quality of
  $\theta$ converges quickly with $m$ (exact at $m = n-1$).


## Examples

```r
f <- function(X) apply(X, 1, function(x) sin(3 * x[1]) + cos(5 * x[2]))
set.seed(123)
X <- matrix(runif(2 * 2000), ncol = 2)
y <- f(X)

t_vecchia <- system.time(k_vecchia <- Kriging(y, X, kernel = "matern5_2", method = "vecchia(30)"))
t_exact   <- system.time(k_exact   <- Kriging(y, X, kernel = "matern5_2"))
c(vecchia = t_vecchia["elapsed"], exact = t_exact["elapsed"])
k_vecchia$method()

# the exact model at the Vecchia estimate: a separate fit with optim = "none"
k_at_vecchia <- Kriging(y, X, kernel = "matern5_2", optim = "none",
                        parameters = list(theta = matrix(k_vecchia$theta(), nrow = 1)))
x <- matrix(runif(2 * 100), ncol = 2)
max(abs(predict(k_at_vecchia, x)$mean - predict(k_exact, x)$mean))
# local Vecchia predictor
max(abs(predict(k_vecchia, x, method = "vecchia")$mean - predict(k_exact, x)$mean))
```


## References

Vecchia, A.V. (1988), *Estimation and model identification for continuous
spatial processes*, JRSS-B. — Guinness, J. (2018), *Permutation and grouping
methods for sharpening Gaussian process approximations*, Technometrics. —
Katzfuss, M. and Guinness, J. (2021), *A general framework for Vecchia
approximations of Gaussian processes*, Statistical Science.

:::{seealso}
[`logLikelihoodFun.Kriging`](logLikelihoodFun.Kriging) — the exact profile
log-likelihood; [`NestedKriging`](NestedKriging) — the complementary
divide-and-conquer predictor for large designs.
:::
