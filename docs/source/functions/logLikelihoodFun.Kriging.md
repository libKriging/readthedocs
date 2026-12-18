# `Kriging::logLikelihoodFun`


## Description

Compute the Profile Log-Likelihood of a `Kriging` Model Object for a
given Vector $\boldsymbol{\theta}$ of Correlation Ranges

## Usage

* Python
    ```python
    # k = Kriging(...)
    k.logLikelihoodFun(theta)
    ```
* R
    ```r
    # k = Kriging(...)
    k$logLikelihoodFun(theta)
    ```
* Matlab/Octave
    ```octave
    % k = Kriging(...)
    [ll, grad] = k.logLikelihoodFun(theta, true)   % (theta, return_grad, bench)
    ```

* Julia
    ```julia
    # k = Kriging(...)
    result = log_likelihood_fun(k, theta; return_grad=false)
    ```


## Arguments

Argument      |Description
------------- |----------------
`theta`     |     A numeric vector of (positive) range parameters at which the profile log-likelihood will be evaluated. For a noise model, either $\boldsymbol{\theta}$ alone ($d$ values: the fitted nugget share $\alpha = \sigma^2/(\sigma^2+\tau^2)$ or heterogeneous $\sigma^2$ is used) or $(\boldsymbol{\theta}, \alpha)$ / $(\boldsymbol{\theta}, \sigma^2)$ ($d+1$ values, gradient of size $d+1$). R: a matrix evaluates one point per row (rlibkriging up to 1.99-5 recycled a length-$d$ vector into $d+1$ columns on a noise model, a wrong value).
`return_grad`     |     Logical. Should the function return the gradient?
`bench`     |     Logical. Print the timings of the steps.


The Hessian (never computed, an empty matrix in 1.x) was removed in 2.0: Python returns `(ll, grad)`, R has no `return_hess` argument, Julia returns `(ll=, grad=)`.


## Details

The profile log-likelihood $\ell_{\texttt{prof}}(\boldsymbol{\theta})$
is obtained from the log-likelihood function
$\ell(\boldsymbol{\theta},\, \sigma^2, \, \boldsymbol{\beta})$ by
replacing the GP variance $\sigma^2$ and the vector
$\boldsymbol{\beta}$ of trend coefficients by their ML estimates
$\widehat{\sigma}^2$ and $\widehat{\boldsymbol{\beta}}$ which are
obtained by Generalized Least Squares. See [here](SecMLProf) for more
details.


## Value

The value of the profile log-likelihood
$\ell_{\texttt{prof}}(\boldsymbol{\theta})$ for the given vector
$\boldsymbol{\theta}$ of correlation ranges.

## Examples

```r
f <- function(x) 1 - 1 / 2 * (sin(12 * x) / (1 + x) + 2 * cos(7 * x) * x^5 + 0.7)
set.seed(123)
X <- as.matrix(runif(10))
y <- f(X)

k <- Kriging(y, X, kernel = "matern3_2")
print(k)

ll <- function(theta) k$logLikelihoodFun(theta)$logLikelihood

t <- seq(from = 0.001, to = 2, length.out = 101)
plot(t, ll(t), type = 'l')
abline(v = k$theta(), col = "blue")
```

### Results
```{literalinclude} examples/logLikelihoodFun.Kriging.md.Rout
:language: bash
```
![](examples/logLikelihoodFun.Kriging.md.png)
