# Kepler Exoplanet Classifier

Can a model tell a real planet from a false positive using only the numbers in NASA's Kepler table?

**Status:** in progress (started November 2026).

## Data

Kepler Objects of Interest (KOI) cumulative table from the [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/). Each row is a signal Kepler detected. The `koi_disposition` column says whether it was confirmed as a planet, is still a candidate, or turned out to be a false positive.

## Plan

1. Clean the table and keep confirmed planets and false positives.
2. Pick features: orbital period, transit depth and duration, planet radius, stellar temperature and others.
3. Train baseline models in scikit-learn (logistic regression, random forest).
4. Compare them on a held-out test set and check which features matter most.
5. Run the best model on the remaining candidates.

## Tools

Python, pandas, NumPy, Matplotlib, scikit-learn, Google Colab.

## How to run

The Colab notebook will be added to this repository. Open it in Google Colab and run the cells from top to bottom; the data loads from the NASA Exoplanet Archive.

## Author

Arapat Eshmuratova, Applied Mathematics and Informatics, Ala-Too International University
