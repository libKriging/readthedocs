# `Kriging::simulate`


## Description

Simulate from a `Kriging` Model Object.


## Usage

* Python
    ```python
    # k = Kriging(...)
    k.simulate(nsim = 1, seed = 123, X = x, will_update = False)
    ```
* R
    ```r
    # k = Kriging(...)
    k$simulate(nsim = 1, seed = 123, x = x, will_update = FALSE)
    ```
* Matlab/Octave
    ```octave
    % k = Kriging(...)
    s = k.simulate(int32(1), int32(123), x, false)          % noise-free: (nsim, seed, x, will_update [, method])
    s = k.simulate(int32(1), int32(123), x, true, false)    % noise model: (nsim, seed, x, with_nugget | with_noise, will_update [, method])
    ```

* Julia
    ```julia
    # k = Kriging(...)
    s = simulate(k, 1, 123, x; will_update=false)
    ```

## Arguments

Argument      |Description
------------- |----------------
`nsim`     |     Number of simulations to perform.
`seed`     |     Random seed used.
`x`     |     Points in model input space where to simulate.
`will_update`     |     Set to `TRUE` if you plan to call `update_simulate(...)` afterwards (method `"exact"` only).
`with_noise`     |     For a nugget model, `TRUE` (default) / `FALSE`: with / without the nugget; for a heterogeneous noise model, a vector (or scalar) of observation-noise **variances** at `x` (not standard deviations, as in 1.x), or `NULL` for the latent process. Julia: `with_nugget` (`Bool`) or `with_noise`. Octave / MATLAB: 4th positional argument of a noise model, no default.
`method`     |     `"exact"` (default), `"vecchia"` / `"vecchia(m)"` or `"nystrom"` (see [`predict`](predict.Kriging)); `with_noise` works with all three.

## Details

This method draws $n_{\texttt{sim}}$ conditional paths at the new input points, following the fitted `noise` strategy:

* `noise = NULL` (noise-free): paths of the process, interpolating the observations;
* `noise = "nugget"`: by default **the noisy response** (process + nugget, variance $\sigma^2 + \tau^2$; at an observed location a path returns that observation), with every `method`; `with_noise = FALSE` gives the latent process. This default is the same in Python, R, Julia and C++ since 2.0 (Python 1.x and C++ up to 2.0.0-rc5 drew the latent process; `method = "nystrom"` too up to rc5); Octave / MATLAB take the choice as an explicit argument;
* `noise = <variance vector>` (heteroskedastic): paths of the latent process, plus independent $\mathcal{N}(0, \texttt{with\_noise})$ draws when `with_noise` gives the noise variances at `x`.

Set `will_update = TRUE` to cache the simulation state for a later `update_simulate(...)` call (method `"exact"` only).

## Value

A matrix with `nrow(x)` rows and `nsim` columns containing the simulated paths at the input points given in `x`.

## Examples

```r
f <- function(x) 1 - 1 / 2 * (sin(12 * x) / (1 + x) + 2 * cos(7 * x) * x^5 + 0.7)
plot(f)
set.seed(123)
X <- as.matrix(runif(10))
y <- f(X)
points(X, y, col = "blue")

k <- Kriging(y, X, kernel = "matern3_2")

x <- seq(from = 0, to = 1, length.out = 101)
s <- k$simulate(nsim = 3, x = x)

lines(x, s[ , 1], col = "blue")
lines(x, s[ , 2], col = "blue")
lines(x, s[ , 3], col = "blue")
```

### Results
```{literalinclude} examples/simulate.Kriging.md.Rout
:language: bash
```
![](examples/simulate.Kriging.md.png)
