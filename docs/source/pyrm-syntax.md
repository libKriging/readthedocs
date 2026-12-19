Python/R/Matlab/Octave/Julia syntaxes are almost identical, just diverging through some basic language elements:
   
| Python   | R        | Matlab/Octave | Julia     |
|----------|----------|---------------|-----------|
| `a = b`  | `a <- b` | `a = b`       | `a = b`   |
| `True`   | `TRUE`   | `true`        | `true`    |
| `False`  | `FALSE`  | `false`       | `false`   |
| `None`   | `NULL`   | `[]`          | `nothing` |
| `a.b()`  | `a$b()`  | `a.b()`       | `b(a)`    |

In Matlab/Octave, an optional positional argument given as `[]` is taken as
omitted, whatever its type (a string such as `noise_model` or `method`, a
flag, `parameters`, `noise`), so that a later argument can be given:
`Kriging(y, X, "gauss", "constant", false, "BFGS", "LL", [], [], [], "vecchia(30)")`.
Up to 2.0.0-rc5, `[]` was accepted only for `parameters` / `noise` (and refused
for a WarpKriging `noise`).

Integer arguments of Matlab/Octave (`nsim`, `seed` of `simulate`) accept
`int32(...)` or a plain double holding an integer value (`10`, not `10.5`).
1.x releases accepted `int32(...)` only: the examples keep it, to run on both.
