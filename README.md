# Map CompAnt deployments

This repository provides python code to generate a GeoPandas GeoDataFrame from the provided, multi-sheet .xlsx file (not public at this stage), which includes metadata of all Antarctic field deployments (mainly seismic and MT) associated with the [Compute Antarctic](https://compantarctic.org/) research group at the University of Tasmania, led by [Professor Anya Reading](https://discover.utas.edu.au/Anya.Reading). This GeoPandas GeoDataFrame is then used in [QGIS](https://qgis.org/), together with [Quantarctica](https://sites.npolar.no/quantarctica/) to generate maps of our groups Antarctic instrument deployments. 

This python pipline can be rerun to reflect any updates in field deployments (re reproducibility & efficiency). 

## Links to relevant projects and grants
- [Geophysical Research Infrastructure for Antarctica (GRIT)](https://www.auscope.org.au/projects/geophysical-research-infrastructure-for-antarctica-grit)
- [2025 Australian Research Council (ARC) Laureate Fellowship awarded to Professor Anya Reading (FL250100087)](https://www.arc.gov.au/2025-laureate-profile-professor-anya-reading)

## Software requirements

Python, pandas, geopandas and openpyxl are required to run this code, as specified in [environment.yml](environment.yml).

To create and activate the environment
```
conda env create -f environment.yml
conda activate geo
```

## Paths

Please specify input and outputs paths in [paths.py](paths.py). 

# Maps

We will include the resulting maps here.

![Denman glacier deployments by the Compute Antarctic group](maps/Denman.png)

# References

Matsuoka, Kenichi, et al. "Quantarctica, an integrated mapping environment for Antarctica, the Southern Ocean, and sub-Antarctic islands." Environmental Modelling & Software 140 (2021): 105015.
