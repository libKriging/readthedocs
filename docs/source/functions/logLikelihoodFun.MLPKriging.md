# `MLPKriging::logLikelihoodFun`

## Description

Evaluate the log-likelihood of an `MLPKriging` model at a given range parameter vector `theta`.

## Usage

* Python
    ```python
    # mk = MLPKriging(...)
    mk.logLikelihoodFun(theta, return_grad = False)
    ```
* R
    ```r
    # mk <- MLPKriging(...)
    mk$logLikelihoodFun(theta, return_grad = FALSE)
    ```

* Julia
    ```julia
    # mk = MLPKriging(...)
    result = log_likelihood_fun(mk, theta; return_grad=false)
    ```

## Arguments

Argument       |Description
-------------- |----------------
`theta`        | Numeric vector of correlation range parameters.
`return_grad`  | Logical. If `TRUE` also return the gradient. Default `FALSE`.

The Hessian was removed in 2.0: Python returns `(ll, grad)`, Julia `(ll=, grad=)`.

## Value

A list with `logLikelihood` (scalar) and optionally `logLikelihoodGrad`.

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
print(mk)
ll <- function(theta) mk$logLikelihoodFun(theta)$logLikelihood

t <- seq(from = 0.2, to = 6, length.out = 101)
plot(t, sapply(t, ll), type = "l")
abline(v = mk$theta(), col = "blue")
```

### Results
```{literalinclude} examples/logLikelihoodFun.MLPKriging.md.Rout
:language: bash
```
![](examples/logLikelihoodFun.MLPKriging.md.png)
