# `MLPKriging::fit`

## Description

Fit an `MLPKriging` model to observations, jointly optimising MLP weights and GP hyper-parameters.

## Usage

* Python
    ```python
    # mk = MLPKriging(hidden_dims=[...], kernel=...)
    mk.fit(y, X, regmodel = "constant", normalize = False,
           optim = "BFGS4", objective = "LL", parameters = {})
    ```
* R
    ```r
    # mk <- MLPKriging(hidden_dims = c(...), kernel = ...)
    mk$fit(y, X, regmodel = "constant", normalize = FALSE,
           optim = "BFGS4", objective = "LL", parameters = NULL)
    ```
* Matlab/Octave
    ```octave
    % mk = MLPKriging(y, X, ...)
    % fit(y, X, regmodel, normalize, optim, objective, parameters, method)
    mk.fit(y, X, "constant", false, "BFGS4", "LL", [])
    ```
* Julia
    ```julia
    # mk = MLPKriging([32, 16], 2; kernel="gauss")
    fit!(mk, y, X; regmodel="constant", normalize=false,
         optim="BFGS4", objective="LL", parameters=nothing)
    ```

## Arguments

Argument      |Description
------------- |----------------
`y`           | Numeric vector of response values.
`X`           | Numeric matrix of input design.
`regmodel`    | Universal Kriging linear trend: `"constant"`, `"linear"`, `"quadratic"`.
`normalize`   | Logical. If `TRUE` both `X` and `y` are normalised to $[0, 1]$.
`optim`       | Optimiser: `"BFGS4"` (default: 4 joint L-BFGS-B starts on the MLP weights and $\log\theta$, run in parallel, the best kept), `"BFGSk"` for `k` starts (`"BFGS10"` for a harder fit), `"BFGS"` (a single start), `"BFGS+Adam"` (bi-level: Adam on the MLP weights, L-BFGS-B on $\log\theta$) or `"none"` (keep `parameters` unchanged). The default was `"BFGS+Adam"` up to 1.2.
`objective`   | Objective function. Currently `"LL"` (Log-Likelihood).
`parameters`  | Optional named list / dict / struct. Entries `theta` (kernel ranges, `d_out` values) and `mlp_params` (flat network weights, see `mlp_params()`) are numeric vectors: used as is with `optim = "none"`, as starting values otherwise. The other entries are tuning options (strings): `"max_iter_bfgs"`, and for `"BFGS+Adam"` `"max_iter_adam"`, `"adam_lr"`; `"calibration_folds"` (default `"5"`, `"0"` disables) sets the K-fold calibration of the predictive variance. In Julia, `theta=` / `mlp_params=` are keywords, `parameters` holds the tuning options only. `warp_params` (the WarpKriging name) raises, as a `theta` / `mlp_params` given as a string.
`method`      | Covariance method: only `"exact"` is implemented for `MLPKriging`.

## Details

See `MLPKriging` constructor for full details on the optimisation strategy.
No return value — the `MLPKriging` object is modified in place.

## Value

No return value. The `MLPKriging` object is modified in place.

## Examples

```r
f <- function(x) 1 - 1 / 2 * (sin(12 * x) / (1 + x) + 2 * cos(7 * x) * x^5 + 0.7)
X <- as.matrix(seq(0.05, 0.95, length.out = 10))
y <- f(X)

mk <- MLPKriging(
  y, X,
  hidden_dims = c(4L),
  d_out = 1L,
  activation = "tanh",
  kernel = "gauss",
  parameters = list(max_iter_adam = "20", max_iter_bfgs = "10")
)
cat("before refit\n")
print(mk)

mk$fit(y, X,
       parameters = list(max_iter_adam = "20", max_iter_bfgs = "10"))

cat("after refit\n")
print(mk)
```

### Results
```{literalinclude} examples/fit.MLPKriging.md.Rout
:language: bash
```
