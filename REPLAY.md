# pandas index compatibility replay

This package snapshot comes from pandas-dev/pandas. The base is commit `1b89229d1c9fa5e81fc450d7f8b779f25d67b529`, the parent of the squash merge for [pandas PR 65994](https://github.com/pandas-dev/pandas/pull/65994). The replay supplies the Git revision and a distinguishable development version in `_version_meson.py` because GitHub source archives omit Git metadata. Meson builds the actual pandas extension modules and Python package from this checkout.

The [downstream repository](https://github.com/commitkin/demo-skfolio) contains the pinned skfolio project, test fixtures, hashed dependency lock and production Commitkin workflow.
