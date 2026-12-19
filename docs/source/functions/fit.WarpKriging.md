# `WarpKriging::fit`


## Description

Fit a `WarpKriging` Object using given observations. Both the warping
parameters and the GP hyper-parameters are optimised jointly.


## Usage

* Python
    ```python
    # wk = WarpKriging(warping = [...], kernel = ...)
    wk.fit(y, X,
           regmodel   = "constant",
           normalize  = False,
           optim      = "BFGS",
           objective  = "LL",
           parameters = {},
           noise      = None)
    ```
* R
    ```r
    # wk <- WarpKriging(warping = c(...), kernel = ...)
    wk$fit(y, X,
           regmodel   = "constant",
           normalize  = FALSE,
           optim      = "BFGS",
           objective  = "LL",
           parameters = NULL,
           noise      = NULL)
    ```
* Matlab/Octave
    ```octave
    % wk = WarpKriging(y, X, warping, kernel, ...)
    % fit(y, X, regmodel, normalize, optim, objective, parameters, noise, method)
    wk.fit(y, X, "constant", false, "BFGS", "LL")   % [], noise_variances as 7th, 8th arguments for known noise
    ```

* Julia
    ```julia
    # wk = WarpKriging(["kumaraswamy", "kumaraswamy"], "matern5_2")
    fit!(wk, y, X;
        regmodel   = "constant",
        normalize  = false,
        optim      = "BFGS",
        objective  = "LL",
        parameters = nothing,
        noise      = nothing)
    ```


## Arguments

Argument      |Description
------------- |----------------
`y`     |     Numeric vector of response values.
`X`     |     Numeric matrix of input design.
`regmodel`     |     Universal Kriging linear trend: `"constant"`, `"linear"`, `"interactive"`, `"quadratic"`.
`normalize`     |     Logical. If `TRUE` both `X` and `y` are normalised to $[0, 1]$.
`optim`     |     Optimisation method: `"BFGS"` (default; joint L-BFGS-B on the warp parameters and $\theta$), `"BFGSk"` for `k` starts (e.g. `"BFGS10"`), `"BFGS+Adam"` (bi-level: Adam on the warp parameters, L-BFGS-B on $\theta$) or `"none"` (keep `parameters` as-is). The default was `"BFGS+Adam"` up to 1.2. With an `mlp_joint` warping, pass `optim = "BFGS4"` or use [`MLPKriging`](MLPKriging), whose default it is.
`objective`     |     Objective function. Currently `"LL"` (Log-Likelihood).
`parameters`     |     Initial values / optimiser options: optional `"sigma2"`, `"theta"`, `"max_iter_bfgs"`, `"max_iter_adam"`, `"adam_lr"`, `"calibration_folds"` (K-fold calibration of the predictive variance of an `mlp_joint` warping, default 5, 0 disables).
`noise`     |     Either a numeric vector of per-observation noise variances, `"nugget"` to estimate a homogeneous nugget, or `NULL` (default) for noise-free interpolation. An empty vector (`numeric(0)`, `[]`, an empty array) also means no noise; up to 2.0.0-rc5 it raised "parameters.noise has 0 elements but y has n".
`method`     |     Covariance method: only `"exact"` is implemented for `WarpKriging`.


## Details

The concentrated profile log-likelihood is used internally:
$\hat\sigma^2$ and $\hat\beta$ are computed analytically from $R(\theta)$
and $y$, so the optimiser only searches over the warp parameters and
$\log\theta$.

## Value

No return value. The `WarpKriging` object is modified in place.

## Examples

```r
f <- function(x) 1 - 1 / 2 * (sin(12 * x) / (1 + x) + 2 * cos(7 * x) * x^5 + 0.7)
X <- as.matrix(seq(0.05, 0.95, length.out = 10))
y <- f(X)

wk <- WarpKriging(
  y, X,
  warping = "kumaraswamy",
  kernel = "gauss",
  parameters = list(max_iter_adam = "20", max_iter_bfgs = "10")
)
cat("before refit\n")
print(wk)

wk$fit(y, X,
       parameters = list(max_iter_adam = "20", max_iter_bfgs = "10"))

cat("after refit\n")
print(wk)
```

### Results
```{literalinclude} examples/fit.WarpKriging.md.Rout
:language: bash
```
