# Changelog

0.1.2 (unreleased)
------------------

- Requires Python 3.10 or newer; supports up to Python 3.14.
- Works with current setuptools (81 and newer): the version is now read with `importlib.metadata` instead of `pkg_resources`, which setuptools no longer provides.
- `Protocol.execute()` works on Python 3.11 and newer.
- Added `HarvardSyringePump`, a driver for the Harvard Apparatus PHD Ultra syringe pump (infusion only).
- Added more detailed logging to the GSIOC driver.
- Works with xxhash 3 and Bokeh 3.
- `Protocol.visualize()` now uses Altair's default renderer (the `renderer` argument defaults to `"default"` instead of `"notebook"`), so it displays in both Jupyter Notebook and JupyterLab.
- A component whose `_update()` or `_read()` is not `async` now raises a clear `ValueError`, also on Python 3.14.
- The peptide synthesizer example protocol now raises `NotImplementedError` instead of silently doing nothing.
- Removed `pytest-runner` from the setup requirements.


0.1.1 (2019-09-23)
------------------

- Moved developer dependencies out of setup.py in order to [enable Conda installation](https://github.com/conda-forge/staged-recipes/pull/9541).

0.1.0 (2019-09-12)
------------------

- Initial public release
