# Installation

How to get and compile hi_class, and how to install the Python wrapper.

## Requirements

- `make`, a C compiler (`gcc` by default), and a C++11 compiler (`g++` by default). Compiler settings are in the `Makefile`.
- For the Python wrapper: Python 3.9 or newer with `numpy`, `cython`, `setuptools` and `wheel` (they are declared as build requirements and pulled in automatically when installing with pip).

## Getting the code

```bash
git clone https://github.com/hiclass-code/hi_class_public.git
cd hi_class_public
```

The default `master` branch contains the current code and subsequent updates. For a fixed version, download the [v3.4.0.1 release archive](https://github.com/hiclass-code/hi_class_public/archive/refs/tags/v3.4.0.1.zip).

## Compiling the C code

```bash
make class
```

produces the `class` executable. Compiler, optimization flags (`OPTFLAG = -O3` by default) and OpenMP are set at the top of the `Makefile` — uncomment `-fopenmp` in `OMPFLAG` to enable parallel execution.

Test the build:

```bash
./class gravity_models/brans_dicke.ini
```

## Python wrapper

Since 9 February 2026, the wrapper is named `hiclassy` and its class is named `HiClass`: use `from hiclassy import HiClass` instead of `from classy import Class`, and `HiClass()` instead of `Class()`. All standard methods of the corresponding CLASS version retain their names and calling conventions, with additional methods for modified gravity (see [Switching from CLASS](Python-wrapper#switching-from-class)). Build the C library and install the module in one step:

```bash
PYTHON=python3 make all
```

(`make all` builds `class`, `libclass.a` and then runs `pip install .` for the wrapper; the `PYTHON=` prefix is only needed if plain `python` is not your Python 3.) Equivalently, run `pip install .` directly from the repository root — its build step compiles `libclass.a` for you. Installing into a virtual environment is recommended. Then:

```python
from hiclassy import HiClass
```

Alternatively, the wrapper is published on PyPI as [`hiclassy`](https://pypi.org/project/hiclassy/):

```bash
pip install hiclassy
```

which provides `from hiclassy import HiClass`. PyPI carries a source distribution rather than a wheel, so pip still compiles the C code locally (`make` and C/C++ compilers required); what you save is managing the repository. For hands-on work with the source tree, install `hiclassy` from that checkout with `python -m pip install .`, and reinstall it after changing the C or Cython sources.

## Next steps

- [Running hi_class](Running-hi_class) — input files, the Ω_smg budget convention, the shipped examples.
- [Python wrapper](Python-wrapper) — usage and the hi_class-specific methods.
