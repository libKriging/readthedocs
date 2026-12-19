# `WarpKriging::copy`

## Description

Create a deep copy of a `WarpKriging` model.

## Usage

* Python
    ```python
    # wk = WarpKriging(...)
    wk2 = wk.copy()
    ```
* R
    ```r
    # wk <- WarpKriging(...)
    wk2 <- wk$copy()
    ```
* Matlab/Octave
    ```octave
    % wk = WarpKriging(...)
    wk2 = wk.copy()
    ```
* Julia
    ```julia
    # wk = WarpKriging(...)
    wk2 = copy(wk)
    ```

## Arguments

Argument |Description
-------- |-----------
None     | `copy()` duplicates the current model object without additional arguments.

## Details

The copied model keeps the fitted warping specification and parameters, the latent encoded state, the GP hyper-parameters and the settings (`optim()`, `objective()`, `method()`), and becomes independent from the original object. An unfitted model is copied as unfitted.

Up to 2.0.0-rc5, the copy reset `optim()` / `objective()` / `method()` and marked an unfitted model as fitted (Python, R, Octave/MATLAB).

## Value

A deep copy of the `WarpKriging` object.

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
print(wk)
print(wk$copy())
```

### Results
```{literalinclude} examples/copy.WarpKriging.md.Rout
:language: bash
```

