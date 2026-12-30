# `Kriging::save` & `Kriging::load`


## Description

Save/Load a `Kriging` Model


## Usage

* Python
    ```python
    # k = Kriging(...)
    k.save("k.json")
    k2 = load("k.json")
    ```
* R
    ```r
    # k = Kriging(...)
    k$save("k.json")
    k2 = load("k.json")
    ```
* Matlab/Octave
    ```octave
    % k = Kriging(...)
    k.save("k.json")
    k2 = load_kriging("k.json")   % or Kriging.load("k.json"); Octave's own load() reads MAT files
    ```

* Julia
    ```julia
    # k = Kriging(...)
    save(k, "k.json")
    k2 = load("k.json")
    ```


## Arguments

Argument    |Description
----------- |-----------
`filename`  | Path to the JSON file used for persistence.

## Details

`save()` serialises the fitted model to JSON, and `load()` reconstructs a compatible `Kriging` object from that file. This is useful for checkpointing fitted models or exchanging them across wrapper sessions.

The JSON file is the same for every binding: a model saved in one language loads in another. `load(file)` detects the class (`Kriging`, `WarpKriging`, `MLPKriging` or `NestedKriging`); to load a given class: Python `Kriging.load(file)` (or `pylibkriging.load(file)`), R `load.Kriging(file)`, Octave / MATLAB `Kriging.load(file)` (or `load_kriging(file)`), Julia `load_kriging(file)` (or `load(file)`). `class_saved(file)` returns the class stored in a file (R, Octave / MATLAB; exported in R since libKriging 2.0.0-rc6 (#549), as `load.WarpKriging` / `load.MLPKriging` / `load.NestedKriging`).

## Value

`save()` writes the file and returns invisibly; `load()` returns the restored object.


## Examples

```r
f <- function(x) 1 - 1 / 2 * (sin(12 * x) / (1 + x) + 2 * cos(7 * x) * x^5 + 0.7)
set.seed(123)
X <- as.matrix(runif(10))
y <- f(X)

k <- Kriging(y, X, kernel = "matern3_2")
k

k$save("k.json")
print(load("k.json"))
```

### Results
```{literalinclude} examples/saveload.Kriging.md.Rout
:language: bash
```
```{literalinclude} examples/k.json
:language: json
```
