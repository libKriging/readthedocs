# `WarpKriging::save` & `WarpKriging::load`

## Description

Save or restore a `WarpKriging` model through its JSON representation.

## Usage

* Python
    ```python
    # wk = WarpKriging(...)
    wk.save("wk.json")
    wk2 = load("wk.json")
    ```
* R
    ```r
    # wk <- WarpKriging(...)
    wk$save("wk.json")
    wk2 <- load("wk.json")
    ```
* Matlab/Octave
    ```octave
    % wk = WarpKriging(...)
    wk.save("wk.json")
    wk2 = load_kriging("wk.json")   % or WarpKriging.load("wk.json")
    ```
* Julia
    ```julia
    # wk = WarpKriging(...)
    save(wk, "wk.json")
    wk2 = load("wk.json")
    ```

## Arguments

Argument    |Description
----------- |-----------
`filename`  | Path to the JSON file used for persistence.

## Details

`save()` serialises the fitted `WarpKriging` object, including its warping specification and fitted parameters. `load()` restores a compatible object from that JSON file.

The JSON file is the same for every binding: a model saved in one language loads in another. `load(file)` detects the class (`Kriging`, `WarpKriging`, `MLPKriging` or `NestedKriging`); to load a given class: Python `WarpKriging.load(file)` (or `pylibkriging.load(file)`), R `load.WarpKriging(file)`, Octave / MATLAB `WarpKriging.load(file)` (or `load_kriging(file)`), Julia `load_warp_kriging(file)` (or `load(file)`). `class_saved(file)` returns the class stored in a file (R, Octave / MATLAB; exported in R since libKriging 2.0.0-rc6 (#549), as `load.WarpKriging` / `load.MLPKriging` / `load.NestedKriging`).

## Value

`save()` writes the file and returns invisibly; `load()` returns the restored object.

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

wk$save("wk.json")
print(load("wk.json"))
```

### Results
```{literalinclude} examples/saveload.WarpKriging.md.Rout
:language: bash
```
```{literalinclude} examples/wk.json
:language: json
```

