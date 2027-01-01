(install)=
# Installation

libKriging v2.0.0 is available through the language-specific bindings below.

:::{note}
**Upgrading from 1.x?** Version 2.0 changes defaults (e.g. `optim="BFGS4"` for
`Kriging` and `MLPKriging`), fitted results and some APIs (`method=` instead of
the `LLVecchia` / `LLNystrom` objectives, no Hessian in `logLikelihoodFun`, thread
settings in `Parallel`, `with_noise` in variances, `simulate` of a nugget model
including the nugget, ...): see the
[migration guide](https://github.com/libKriging/libKriging/blob/master/docs/Migration-2.0.md)
and the *Breaking changes* of the
[CHANGELOG](https://github.com/libKriging/libKriging/blob/master/CHANGELOG.md).
:::

* **Python** (PyPI, Python 3.10 to 3.14)
  ```bash
  pip install pylibkriging
  ```
* **R** (CRAN, still version 1.2; for 2.0.0, use the archives of the
  [release](https://github.com/libKriging/libKriging/releases/tag/v2.0.0) or the GitHub version below)
  ```r
  install.packages("rlibkriging")
  ```
* **R** (development version from GitHub)
  ```r
  remotes::install_github("libKriging/rlibkriging")
  ```
* **Octave / Matlab**
  Download and unpack the archive for your platform from the
  [latest libKriging release](https://github.com/libKriging/libKriging/releases/latest),
  then add the binding directory to your path:
  ```octave
  addpath("mLibKriging")
  ```
  Pre-built packages: Octave on Linux x86-64, macOS ARM and Windows
  (MinGW-64); Matlab on Linux x86-64 (built with R2024b, since 2.0.0-rc1). Matlab >= R2021 on macOS /
  Windows is supported by the code but needs a build from source.
* **Julia** ([JLibKriging.jl](https://github.com/libKriging/JLibKriging.jl))
  ```julia
  import Pkg
  Pkg.add(url="https://github.com/libKriging/JLibKriging.jl", rev="v2.0.0")
  ```
  The package is installed from its URL (it is not in Julia's General registry).
  This builds libKriging from source at install time (a few minutes), the same way
  `rlibkriging` does for R. It needs a C++17 compiler (on Windows: MinGW-w64, with
  `gcc` and `mingw32-make` in the `PATH`); CMake and BLAS/LAPACK are provided.
  Without `rev`, it follows the development version of libKriging. See the
  [README of JLibKriging.jl](https://github.com/libKriging/JLibKriging.jl#installation)
  to update it or to declare it in a project. To
  work on the Julia binding itself instead, build libKriging with the Julia
  binding enabled and develop the package from the binding directory:
  ```bash
  git clone --recurse-submodules https://github.com/libKriging/libKriging.git
  cd libKriging
  cmake -B build -DCMAKE_BUILD_TYPE=Release -DENABLE_JULIA_BINDING=ON .
  cmake --build build --config Release
  julia -e 'using Pkg; Pkg.develop(path="bindings/Julia/jlibkriging")'
  ```
  The module is then `jlibkriging` (`using jlibkriging`), where the installed
  package is `JLibKriging` (`using JLibKriging`); the functions are the same.

For source builds, consult the main libKriging repository for compiler, BLAS, and
platform-specific requirements.
