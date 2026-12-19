# `knots` — Piecewise-linear monotone warping

## Description

A piecewise-linear monotone transform (Xiong et al. 2007). The input is
mapped affinely from its training range onto $[0,1]$, which $K$ fixed interior
knots $0 = t_0 < t_1 < \dots < t_K < t_{K+1} = 1$ split into $K+1$ intervals.
Each interval $k$ carries a positive slope $s_k = e^{r_k}$ ($r_k$ learned,
$K+1$ parameters, initialised at $r_k = 0$: identity), and the warp is the
running integral of the slopes:

$$w(x) = \sum_{j<k} s_j\,(t_{j+1} - t_j) + s_k\,(x - t_k), \qquad x \in [t_k, t_{k+1}).$$

$w$ is continuous, piecewise-linear and strictly increasing.

### Beyond the training range

Outside the training range the first / last interval extends linearly with its
slope: $w(x) = s_0\,x$ for $x < 0$, $w(x) = w(1) + s_K\,(x - 1)$ for $x > 1$.
Inputs beyond the range stay distinct (up to 2.0.0-rc5 they were clamped onto
the bound: two such points coincided, which made the covariance singular after
`update(refit = FALSE)`, and a prediction beyond the range was the one at the
bound).

## Specification

```r
warp_knots(n_knots = 3)           # equally-spaced knots
warp_knots(knot_positions = c(0.25, 0.5, 0.75))  # custom positions
```

## Parameters

| Symbol | Role |
|--------|------|
| $K$ | number of interior knots (`n_knots`) |
| $t_1,\dots,t_K$ | knot positions (fixed, default equally-spaced) |
| $s_0,\dots,s_K$ | interval slopes $e^{r_k}$ (learned) |

## Warping shape

```r
# Illustrate several monotone piecewise-linear shapes
x <- seq(0, 1, length.out = 200)

# Manual illustration: 3 knots at 0.25, 0.5, 0.75 with different heights
piecewise_lin <- function(x, knot_pos, knot_h) {
  nodes_x <- c(0, knot_pos, 1)
  nodes_y <- c(0, knot_h, 1)
  approx(nodes_x, nodes_y, x)$y
}

params <- list(
  list(pos = c(0.25, 0.5, 0.75), h = c(0.1, 0.2, 0.5)),   # concave
  list(pos = c(0.25, 0.5, 0.75), h = c(0.5, 0.8, 0.9)),   # convex
  list(pos = c(0.25, 0.5, 0.75), h = c(0.2, 0.7, 0.85))   # S-shape
)
cols <- c("steelblue","darkorange","red")
labs <- c("concave","convex","S-shape")

plot(0:1, 0:1, type="n", xlab="x", ylab="w(x)",
     main="Knots warping shapes (K=3)")
for (i in seq_along(params))
  lines(x, piecewise_lin(x, params[[i]]$pos, params[[i]]$h),
        col=cols[i], lwd=2)
abline(0, 1, lty=3, col="grey70")
legend("topleft", labs, col=cols, lwd=2)
```
![Knots warping shapes](img/knots-shape.png)

(Shapes drawn through $(0,0)$ and $(1,1)$ for comparison; the fitted warp ends at
$w(1) = \sum_k s_k\,(t_{k+1} - t_k)$, the kernel ranges absorbing the scale.)

## Regression example

```r
library(rlibkriging)
# Function with non-uniform "density" — slow then fast
f <- function(x) sin(2 * pi * x^3)
set.seed(7)
X <- as.matrix(runif(15))
y <- f(X)

wk <- WarpKriging(y, X,
                  warping = warp_knots(n_knots = 4),
                  kernel  = "matern5_2",
                  optim   = "BFGS+Adam")

x <- as.matrix(seq(0, 1, length.out = 200))
p <- wk$predict(x, return_stdev = TRUE)

plot(f, xlim = c(0,1), col = "grey", lty = 2, ylab = "y",
     main = "knots warping (K=4)")
points(X, y, pch = 19)
lines(x, p$mean, col = "steelblue", lwd = 2)
polygon(c(x, rev(x)),
        c(p$mean - 2*p$stdev, rev(p$mean + 2*p$stdev)),
        border = NA, col = rgb(0.27, 0.51, 0.71, 0.2))
```
![Knots warping regression](img/knots.png)

## Reference

Xiong, Y., Chen, W., Apley, D., & Ding, X. (2007). *A non-stationary covariance-based Kriging method for metamodelling in engineering design*. International Journal for Numerical Methods in Engineering, 71(6), 733–756.
DOI: [10.1002/nme.1969](https://doi.org/10.1002/nme.1969)
