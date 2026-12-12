# `MLPKriging`

## Description

Create an `MLPKriging` object for **Deep Kernel Learning**: a joint multi-layer
perceptron (MLP) is applied to all inputs before the GP kernel is evaluated.

$$
k(\mathbf{x}, \mathbf{x}') \;=\; \sigma^2 \cdot k_{\text{base}}\!\bigl(\Phi(\mathbf{x}), \Phi(\mathbf{x}')\,;\, \theta\bigr),
\qquad
\Phi(\mathbf{x}) = \mathrm{MLP}(\mathbf{x};\, W) \in \mathbb{R}^{d_{\text{out}}}.
$$

All MLP weights, GP range parameters, variance and trend coefficients are
jointly optimised by maximising the concentrated log-likelihood.

## Usage

Just build the model:
* Python
    ```python
    mk = MLPKriging(hidden_dims=[32, 16], d_out=2, kernel="gauss")
    # later, call mk.fit(y, X, ...)
    ```
* R
    ```r
    mk <- MLPKriging(hidden_dims = c(32L, 16L), d_out = 2L, kernel = "gauss")
    # later, call mk$fit(y, X, ...)
    ```
* Matlab/Octave
    ```octave
    mk = MLPKriging(hidden_dims = [32, 16], d_out = 2, kernel = "gauss");
    % later, call mk.fit(y, X, ...)
    ```
* Julia
    ```julia
    mk = MLPKriging([32, 16], 2; kernel="gauss")
    # later, call fit!(mk, y, X; ...)
    ```

or build and fit at the same time:
* Python
    ```python
    mk = MLPKriging(y, X, hidden_dims=[32, 16], d_out=2, activation="selu",
                    kernel="gauss", regmodel="constant", normalize=False,
                    optim="BFGS4", objective="LL", parameters={})
    ```
* R
    ```r
    mk <- MLPKriging(y, X, hidden_dims = c(32L, 16L), d_out = 2L, activation = "selu",
                     kernel = "gauss", regmodel = "constant", normalize = FALSE,
                     optim = "BFGS4", objective = "LL", parameters = NULL)
    ```
* Matlab/Octave
    ```octave
    mk = MLPKriging(y, X, hidden_dims = [32, 16], d_out = 2, activation = "selu", ...
                    kernel = "gauss", regmodel = "constant", normalize = false, ...
                    optim = "BFGS4", objective = "LL", parameters = [])
    ```
* Julia
    ```julia
    mk = MLPKriging(y, X, [32, 16], 2; activation="selu",
                    kernel="gauss", regmodel="constant", normalize=false,
                    optim="BFGS4", objective="LL", parameters=nothing)
    ```

## Arguments

Argument      |Description
------------- |----------------
`y`           | Numeric vector of response values.
`X`           | Numeric matrix of input design.
`hidden_dims` | Integer vector of hidden layer widths, e.g. `c(32L, 16L)`. Defines the MLP architecture.
`d_out`       | Output feature dimensionality (dimension of $\Phi$). Default `2`.
`activation`  | Activation function for hidden layers: `"relu"`, `"selu"`, `"tanh"`, `"sigmoid"`, `"elu"`. Default `"selu"`.
`kernel`      | Base covariance kernel in feature space: `"gauss"`, `"exp"`, `"matern3_2"`, `"matern5_2"`. Default `"gauss"`.
`regmodel`    | Universal Kriging linear trend in feature space: `"constant"`, `"linear"`, `"quadratic"`. Default `"constant"`.
`normalize`   | Logical. If `TRUE` both `X` and `y` are normalised to $[0, 1]$ before fitting. Default `FALSE`.
`optim`       | Optimiser: `"BFGS4"` (default: 4 joint L-BFGS-B starts on the MLP weights and $\log\theta$, run in parallel, the best kept), `"BFGSk"` for `k` starts (`"BFGS10"` for a harder fit), `"BFGS"` (a single start), `"BFGS+Adam"` (bi-level: Adam on the MLP weights, L-BFGS-B on $\log\theta$) or `"none"` (keep `parameters` unchanged). The default was `"BFGS+Adam"` up to 1.2.
`objective`   | Objective function. Currently `"LL"` (Log-Likelihood).
`parameters`  | Optional named list / dict of tuning parameters: `"max_iter_bfgs"`, and for `"BFGS+Adam"` `"max_iter_adam"`, `"adam_lr"`; `"calibration_folds"` (default `"5"`, `"0"` disables) sets the K-fold calibration of the predictive variance.
`method`      | Covariance method: only `"exact"` is implemented for `MLPKriging`.

## Details

The MLP feature extractor $\Phi : \mathbb{R}^d \to \mathbb{R}^{d_{\text{out}}}$ shares
weights across all inputs (cross-variable interactions). This contrasts with
`WarpKriging`, where each input is mapped independently.

The default `"BFGS4"` optimiser runs 4 joint L-BFGS-B starts on the MLP
weights and $\log\theta$ (exact gradients) in parallel and keeps the best.
`"BFGS+Adam"` alternates instead between:
* **Adam** outer loop — updates MLP weights with gradient descent.
* **L-BFGS-B** inner loop — optimises $\log\theta$ with exact gradients.

After the fit, the predictive variance is calibrated by K-fold
cross-validation (`calibration_folds`, default 5).

$\hat\sigma^2$ and $\hat\beta$ are concentrated out analytically at every step.

## Value

An object of class `"MLPKriging"`. Use with its `predict`, `simulate`, `update` methods.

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

x <- as.matrix(seq(0, 1, length.out = 101))
p <- mk$predict(x, return_stdev = TRUE)
plot(f)
points(X, y)
lines(x, p$mean, col = "blue")
polygon(c(x, rev(x)), c(p$mean - 2 * p$stdev, rev(p$mean + 2 * p$stdev)),
        border = NA, col = rgb(0, 0, 1, 0.2))
```

### Results
```{literalinclude} examples/MLPKriging.md.Rout
:language: bash
```
![](examples/MLPKriging.md.png)
