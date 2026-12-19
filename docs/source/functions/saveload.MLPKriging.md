# `MLPKriging::save` & `MLPKriging::load`

## Description

Save or restore an `MLPKriging` model through its JSON representation.

## Usage

* Python
    ```python
    # mk = MLPKriging(...)
    mk.save("mk.json")
    mk2 = load("mk.json")
    ```
* R
    ```r
    # mk <- MLPKriging(...)
    mk$save("mk.json")
    mk2 <- load("mk.json")
    ```
* Matlab/Octave
    ```octave
    % mk = MLPKriging(...)
    mk.save("mk.json")
    mk2 = load_kriging("mk.json")   % or MLPKriging.load("mk.json")
    ```
* Julia
    ```julia
    # mk = MLPKriging(...)
    save(mk, "mk.json")
    mk2 = load("mk.json")
    ```

## Arguments

Argument    |Description
----------- |----------------
`filename`  | Path to the JSON file for saving or loading.

## Details

`save()` serialises the fitted model, including the learned MLP weights and GP parameters. `load()` reconstructs a compatible `MLPKriging` object from that file.

The JSON file is the same for every binding: a model saved in one language loads in another. `load(file)` detects the class (`Kriging`, `WarpKriging`, `MLPKriging` or `NestedKriging`); to load a given class: Python `MLPKriging.load(file)` (or `pylibkriging.load(file)`), R `load.MLPKriging(file)`, Octave / MATLAB `MLPKriging.load(file)` (or `load_kriging(file)`), Julia `load_mlp_kriging(file)` (or `load(file)`). `class_saved(file)` returns the class stored in a file (R, Octave / MATLAB; exported in R since libKriging 2.0.0-rc6 (#549), as `load.WarpKriging` / `load.MLPKriging` / `load.NestedKriging`).

## Value

`save()` writes the file and returns invisibly; `load()` returns the restored `MLPKriging` object.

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

mk$save("mk.json")
print(load("mk.json"))
```

### Results
```{literalinclude} examples/saveload.MLPKriging.md.Rout
:language: bash
```
```{literalinclude} examples/mk.json
:language: json
```

