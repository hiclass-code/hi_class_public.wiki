# hi_class: Horndeski in the Cosmic Linear Anisotropy Solving System

<img src="https://raw.githubusercontent.com/hiclass-code/hi_class_public/master/docs/imgs/hi_class.gif" width="200" align="right">

hi_class implements Horndeski's theory in the modern [Cosmic Linear Anisotropy Solving System](http://class-code.net/). It computes any linear cosmological observable in seconds — distances, CMB, matter power and number-count spectra — for dark energy and modified gravity models, and interfaces with the standard parameter samplers.

Horndeski is the most general scalar-tensor theory described by second-order equations of motion, and contains many well known models, including covariant Galileons, Brans–Dicke, f(R), k-essence and quintessence. hi_class relies on the Effective Field Theory of Dark Energy formulation developed in [Bellini & Sawicki (2014)](https://arxiv.org/abs/1404.3713). The public code also includes beyond-Horndeski (GLPV) models, `glpv_galileon` and `propto_omega_bh`. You can specify a model either through its full covariant Lagrangian or directly through the EFT α-functions — see the model pages below.

**Current version: hi_class v3.4.0.0 (built on CLASS v3.4.0).** CLASS v3.4.0 was merged in September 2026; the matching Python package is `hiclassy` v3.4.0.0. See the [release history](https://hiclass-code.net/news.html) for announcements.

hi_class retains the functionality of the corresponding CLASS version and adds support for modified gravity. hi_class v3.4.0.0 is based on CLASS v3.4.0, so the standard CLASS v3.4.0 features, input parameters and outputs are available.

For Python, the standard methods are preserved: change `classy` → `hiclassy` and `Class` → `HiClass`. These names have been used since 9 February 2026; see [Switching from CLASS](Python-wrapper#switching-from-class).

## Quick start

```bash
git clone https://github.com/hiclass-code/hi_class_public.git
cd hi_class_public
make class
./class gravity_models/brans_dicke.ini
```

Every model shipped in `gravity_models/` runs out of the box. See [Installation](Installation) for the Python wrapper and [Running hi_class](Running-hi_class) for the input-file anatomy.

## This wiki

| Section | Pages |
|---|---|
| Getting started | [Installation](Installation) · [Running hi_class](Running-hi_class) |
| Models | [Covariant theories](Covariant-theories) · [Parametrized (α) models](Parametrized-alphas) · [Expansion history](Expansion-history) |
| Reference | [Output files](Output-files) · [Stability, ICs and precision](Stability-and-precision) · [Python wrapper](Python-wrapper) |
| Development | [Extending hi_class](Extending-hi_class) |
| Background | [Physics and papers](Physics-and-papers) |

For the science overview, animations, publication list and team, visit the website: [hiclass-code.net](https://hiclass-code.net).

## Citing hi_class

If you use hi_class in a project, please cite at least:

* *hi_class: Horndeski in the Cosmic Linear Anisotropy Solving System* —
  M. Zumalacárregui, E. Bellini, I. Sawicki, J. Lesgourgues, P. G. Ferreira, [JCAP 1708 (2017) 019](https://arxiv.org/abs/1605.06102)
* *hi_class: Background Evolution, Initial Conditions and Approximation Schemes* —
  E. Bellini, I. Sawicki, M. Zumalacárregui, [JCAP 02 (2020) 008](https://arxiv.org/abs/1909.01828)
* the original CLASS paper — D. Blas, J. Lesgourgues, T. Tram, [JCAP 1107 (2011) 034](https://arxiv.org/abs/1104.2933)

Model-specific references are listed on the model pages and collected in [Physics and papers](Physics-and-papers).

## Credits

hi_class is developed by a team of cosmologists — see [who develops hi_class](https://hiclass-code.net/#team). It has been used in [a growing collection of scientific publications](https://hiclass-code.net/#pubs) and validated against similar codes with sub-percent accuracy ([Bellini *et al.* 2017](https://arxiv.org/abs/1709.09135)). An earlier version of this wiki was developed by Carlos García-García.
