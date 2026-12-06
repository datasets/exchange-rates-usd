<a className="gh-badge" href="https://datahub.io/core/exchange-rates-usd"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

**This repository is a stub with no data.** For historical exchange rates use the [exchange-rates dataset](https://datahub.io/core/exchange-rates) ([source repository](https://github.com/datasets/exchange-rates)). This package is kept only for the old consolidation script (`run.py`) and holds no data, so it is not updated.

Code for producing consolidated historical exchange rate data from a variety of
sources.

See http://thedatahub.org/dataset/exchange-rates

Instructions
============

Get the exchange-rates data package, e.g. using data package manager:

    dpm clone ckan://exchange-rates .

This will get the source data dumps into the data/ directory.

Then do:

    python run.py

Result will be at data/consolidated.csv.
