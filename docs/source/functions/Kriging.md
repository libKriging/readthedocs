# `Kriging`


## Description

Create a `Kriging` Object representing a Trend $+$ GP Model.
Use `noise = NULL` for noise-free interpolation, `noise = "nugget"`
to estimate a homogeneous nugget, or a numeric vector of
per-observation noise variances.


## Usage

Just build the model:

* Python
    ```python
    k = Kriging(kernel="matern3_2")
    # later: k.fit(y, X, ..., noise=None)
    ```
* R
    ```r
    k <- Kriging(kernel = "matern3_2")
    # later: k$fit(y, X, ..., noise = NULL)
    ```
* Matlab/Octave
    ```octave
    k = Kriging("matern3_2");   % unfitted model; optional 2nd argument: noise_model ("none", "nugget", "heterogeneous")
    % later: k.fit(y, X, "constant", false, "BFGS4", "LL", [], "exact")
    ```
* Julia
    ```julia
    k = Kriging("matern3_2")
    # later: fit!(k, y, X; noise=nothing)
    ```

or build and fit at the same time:

* Python
    ```python
    k = Kriging(y, X, kernel="matern3_2", regmodel="constant",
                normalize=False, optim="BFGS4", objective="LL",
                parameters={}, noise=None, method="exact")
    ```
* R
    ```r
    k <- Kriging(y, X, kernel = "matern3_2", regmodel = "constant",
                 normalize = FALSE, optim = "BFGS4", objective = "LL",
                 parameters = NULL, noise = NULL, method = "exact")
    ```
* Matlab/Octave
    ```octave
    % Kriging(y, X, kernel, regmodel, normalize, optim, objective, parameters, noise_model, noise, method)
    % positional arguments; [] for any argument left at its default
    k = Kriging(y, X, "matern3_2", "constant", false, "BFGS4", "LL", [], "none", [], "exact");
    ```
* Julia
    ```julia
    k = Kriging(y, X, "matern3_2"; regmodel="constant", normalize=false,
                optim="BFGS4", objective="LL", parameters=nothing, noise=nothing,
                method="exact")
    ```

## Arguments

Argument      |Description
------------- |----------------
`y`     |     Numeric vector of response values.
`X`     |     Numeric matrix of input design.
`kernel`     |     Character defining the covariance model: `"gauss"` , `"exp"` , `"matern3_2"` , `"matern5_2"`.
`regmodel`     |     Universal Kriging linear trend: `"constant"`, `"linear"`, `"interactive"`, `"quadratic"`.
`normalize`     |     Logical. If `TRUE` both the input matrix `X` and the response `y` in normalized to take values in the interval $[0, 1]$ .
`optim`     |     Character giving the optimization method used to fit hyper-parameters: `"BFGSk"` (default `"BFGS4"`: L-BFGS-B from `k` starting points run in parallel, the best kept; `"BFGS"` is a single start) or `"none"`, the latter simply keeping the values given in `parameters`. The default was `"BFGS"` up to 1.2.
`objective`     |     Character giving the objective function to optimize: `"LL"` for the Log-Likelihood, `"LOO"` for the Leave-One-Out sum of squares, `"LMP"` for the Log-Marginal Posterior. `"LLVecchia(m)"` and `"LLNystrom(k)"` (removed in 2.0) raise an error: use `objective = "LL"` with `method = "vecchia(m)"` or `method = "nystrom(k)"`.
`parameters`     |     Initial values for the hyper-parameters. When provided this must be named list with elements `"sigma2"`  and `"theta"` containing the initial value(s) for the variance and for the range parameters. If `theta` is a matrix with more than one row, each row is used as a starting point for optimization.
`noise`     |     Either a numeric vector of per-observation noise variances, `"nugget"` to estimate a homogeneous nugget, or `NULL` (default) for noise-free interpolation.
`method`     |     Character, how the covariance is evaluated, for the fit and for what the model keeps afterwards: `"exact"` (default), `"vecchia"` / `"vecchia(m)"` for the [Vecchia approximation](vecchia.Kriging) with `m` conditioning neighbors (default 30; $O(n\,m^3)$ per evaluation, for large designs in low dimension), `"nystrom"` / `"nystrom(k)"` for the [Nystrom low-rank approximation](nystrom.Kriging) of rank `k` (default 50; $O(n\,k^2)$). An approximate fit keeps no exact factorization: `predict`, `simulate`, `logLikelihood`, `leaveOneOut` and `logMargPost` then take the same `method`. Approximate methods are implemented for the objectives `"LL"`, `"LOO"` and `"LMP"` (noise-free models), and for `"LL"` with the noise models.

:::{seealso}
{ref}`noise-strategies` — overview of the three `noise` modes, with links to the dedicated examples.
:::

## Details

The hyper-parameters (variance and vector of correlation ranges)
 are estimated thanks to the optimization of a criterion given by
 `objective` , using the method given in `optim` .


## Value

An object `"Kriging"` . Should be used
 with its `predict` , `simulate` , `update`
 methods.


## Examples

```r
f <- function(x) 1 - 1 / 2 * (sin(12 * x) / (1 + x) + 2 * cos(7 * x) * x^5 + 0.7)
set.seed(123)
X <- as.matrix(runif(10))
y <- f(X)
## fit and print
k <- Kriging(y, X, kernel = "matern3_2")
k

x <- as.matrix(seq(from = 0, to = 1, length.out = 101))
p <- k$predict(x = x, return_stdev = TRUE, return_cov = FALSE)

plot(f)
points(X, y)
lines(x, p$mean, col = "blue")
polygon(c(x, rev(x)), c(p$mean - 2 * p$stdev, rev(p$mean + 2 * p$stdev)),
border = NA, col = rgb(0, 0, 1, 0.2))

s <- k$simulate(nsim = 10, seed = 123, x = x)

matlines(x, s, col = rgb(0, 0, 1, 0.2), type = "l", lty = 1)
```

### Results
```{literalinclude} examples/Kriging.md.Rout
:language: bash
```
![](examples/Kriging.md.png)
