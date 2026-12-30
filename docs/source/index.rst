libKriging
==========

libKriging is a C++ library for Kriging / Gaussian process regression.

`Gallery of examples <https://libkriging.github.io/gallery/>`_ ·
`Slides (PDF) <https://github.com/libKriging/.github/blob/presentation-pdf/TL_DR.pdf>`_ ·
`Source code <https://github.com/libKriging/libKriging>`_ ·
`Releases <https://github.com/libKriging/libKriging/releases>`_

.. Images served by https://github.com/libKriging/.github: the slides preview is rebuilt there with the PDF

.. container:: home-cards

   .. figure:: https://raw.githubusercontent.com/libKriging/.github/main/presentation/img/site-gallery.png
      :alt: Gallery of libKriging examples
      :target: https://libkriging.github.io/gallery/

      **Gallery of examples**: executed notebooks in Python, R, Octave and Julia,
      each compared with a reference

   .. figure:: https://raw.githubusercontent.com/libKriging/.github/presentation-pdf/libKriging-slides.png
      :alt: Slides of the libKriging 2 presentation
      :target: https://github.com/libKriging/.github/blob/presentation-pdf/TL_DR.pdf

      **libKriging 2 slides (PDF)**: features, mathematical background, Python examples,
      comparison with other packages

Main features of libKriging are:

* Standard implementations of the most common Kriging models:
    * ordinary / universal kriging
    * noise-free interpolation with ``Kriging(noise = NULL)``
    * homogeneous nugget estimation with ``Kriging(noise = "nugget")``
    * known heteroskedastic noise with ``Kriging(noise = <variance vector>)``
    * hyper-parameter optimisation based on log-likelihood, leave-one-out, or log-marginal-posterior
    * optional normalisation of conditional data
* Kriging with per-variable input warping (``WarpKriging``):
    * continuous warps: affine, Box-Cox, Kumaraswamy, monotone neural net, free MLP
    * categorical embedding and ordinal level warps for discrete inputs
    * joint optimisation of warp and GP hyper-parameters
* Deep kernel learning with ``MLPKriging``:
    * shared MLP feature extractor over all inputs
    * nonlinear latent feature space before GP evaluation
* Large designs (n up to ~10^5–10^6):
    * ``NestedKriging`` divide-and-conquer class: PoE/gPoE/BCM/rBCM and the
      optimal (interpolating) nested-kriging aggregation, k-means or random
      partition, WarpKriging submodels supported
    * Vecchia approximation as a fit method (``method = "vecchia(m)"``, for
      the ``LL``, ``LOO`` and ``LMP`` objectives), with local prediction,
      never building the exact factorization
    * Nystrom (global low-rank) approximation as a fit method
      (``method = "nystrom(k)"``), with low-rank prediction, simulation and
      update
    * ``subsetOfData``: k-means (or random) pre-fit row-subsetting of large designs
* Ports and comparisons with established Kriging libraries:
    * https://CRAN.R-project.org/package=DiceKriging
    * https://CRAN.R-project.org/package=RobustGaSP
    * https://github.com/stk-kriging
* Compatibility with common OS / architecture targets:
    * Windows
    * Linux
    * macOS (Intel and Apple Silicon)
* Wrappers for:
    * Python: https://pypi.org/project/pylibkriging/
    * R: https://github.com/libKriging/rlibkriging
    * Octave
    * Matlab
    * Julia: https://github.com/libKriging/JLibKriging.jl

Check out the :doc:`usage` section for further information, and how to :ref:`install` the project.

.. note::

   **Upgrading from 1.x?** Version 2.0 changes defaults, fitted results and some
   APIs: see the `migration guide <https://github.com/libKriging/libKriging/blob/master/docs/Migration-2.0.md>`_.

.. note::

   This project is under active development.

Contents
--------

.. toctree::
   :maxdepth: 1

   install
   usage
   api
   math
   references.rst
