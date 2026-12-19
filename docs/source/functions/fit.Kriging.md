# `Kriging::fit`


## Description

Fit a `Kriging` Object using Given Observations


## Usage

* Python
    ```python
    # k = Kriging(kernel=...)
    k.fit(y, X,
          regmodel = "constant",
          normalize = False,
          optim = "BFGS4",
          objective = "LL",
          parameters = {},
          noise = None,
          method = "exact")
    ```
* R
    ```r
    # k = Kriging(kernel=...)
    k$fit(y, X,
          regmodel = "constant",
          normalize = FALSE,
          optim = "BFGS4",
          objective = "LL",
          parameters = NULL,
          noise = NULL,
          method = "exact")
    ```
* Matlab/Octave
    ```octave
    % k = Kriging("matern3_2")  (or Kriging(kernel, noise_model))
    % fit(y, X, regmodel, normalize, optim, objective, parameters, method)
    k.fit(y, X, "constant", false, "BFGS4", "LL", [], "exact")
    % heterogeneous noise model: k.fit(y, noise, X, regmodel, normalize, optim, objective, parameters, method)
    ```

* Julia
    ```julia
    # k = Kriging("matern5_2")
    fit!(k, y, X;
        regmodel   = "constant",
        normalize  = false,
        optim      = "BFGS4",
        objective  = "LL",
        parameters = nothing,
        noise      = nothing,
        method     = "exact")
    ```


## Arguments

Argument      |Description
------------- |----------------
`y`     |     Numeric vector of response values.
`X`     |     Numeric matrix of input design.
`regmodel`     |     Universal Kriging linear trend: `"constant"`, `"linear"`, `"interactive"`, `"quadratic"`.
`normalize`     |     Logical. If `TRUE` both the input matrix `X` and the response `y` in normalized to take values in the interval $[0, 1]$ .
`optim`     |     Character giving the optimization method used to fit hyper-parameters: `"BFGSk"` (default `"BFGS4"`: L-BFGS-B from `k` starting points run in parallel, the best kept; `"BFGS"` is a single start) or `"none"`, the latter simply keeping the values given in `parameters`. The default was `"BFGS"` up to 1.2.
`objective`     |     Character giving the objective function to optimize: `"LL"` for the Log-Likelihood, `"LOO"` for the Leave-One-Out sum of squares, `"LMP"` for the Log-Marginal Posterior. `"LLVecchia(m)"` and `"LLNystrom(k)"` (removed in 2.0) raise an error: use `objective = "LL"` with `method = "vecchia(m)"` or `method = "nystrom(k)"`.
`parameters`     |     Initial values for the hyper-parameters. When provided this must be named list with elements `"sigma2"`  and `"theta"` containing the initial value(s) for the variance and for the range parameters. If `theta` is a matrix with more than one row, each row is used as a starting point for optimization.
`noise`     |     Either a numeric vector of per-observation noise variances, `"nugget"` to estimate a homogeneous nugget, or `NULL` (default) for noise-free interpolation.
`method`     |     Character, how the covariance is evaluated, for the fit and for what the model keeps afterwards: `"exact"` (default), `"vecchia"` / `"vecchia(m)"` for the [Vecchia approximation](vecchia.Kriging) with `m` conditioning neighbors (default 30; $O(n\,m^3)$ per evaluation, for large designs in low dimension), `"nystrom"` / `"nystrom(k)"` for the [Nystrom low-rank approximation](nystrom.Kriging) of rank `k` (default 50; $O(n\,k^2)$). An approximate fit keeps no exact factorization: `predict`, `simulate`, `logLikelihood`, `leaveOneOut` and `logMargPost` then take the same `method`. Approximate methods are implemented for the objectives `"LL"`, `"LOO"` and `"LMP"` (noise-free models), and for `"LL"` with the noise models.


## Details

The hyper-parameters (variance and vector of correlation ranges)
 are estimated thanks to the optimization of a criterion given by
 `objective` , using the method given in `optim` .


## Value

No return value. The `Kriging` object is modified in place.

## Examples

```r
f <- function(x) 1 - 1 / 2 * (sin(12 * x) / (1 + x) + 2 * cos(7 * x) * x^5 + 0.7)
set.seed(123)
X <- as.matrix(runif(10))
y <- f(X)

k <- Kriging("matern3_2")
print("before fit")
print(k)

k$fit(y,X)
print("after fit")
print(k)
```

### Results
```{literalinclude} examples/fit.Kriging.md.Rout
:language: bash
```
