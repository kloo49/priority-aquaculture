# Prioritizing Suitable Marine Aquaculture Habitats

[Assignment Link](https://eds-223-geospatial.github.io/assignments/HW3.html)

Wild fishery harvests are unable to keep up with the growing demand for seafood due to their limited ability to expand. However, Gentry et al. claims that less than 0.015% of global ocean area is needed to solve this issue, so long as the zone conditions are suitable. We are interested in exploring the suitable area for marine aquaculture along the West Coast of the United States, particularly for oysters (assigned choice) and squids (personal choice).

The repository houses a Quarto document `aquaculture_analysis.qmd` that analyzes suitable Exclusive Economic Zones for aquaculture along the US West Coast. It has been renedered as a pdf `aquaculture_analysis.pdf` so the analysis is visually easier to read with the outputs.

The data are from the following:
- Aquaculture suitable growing conditions: [SeaLifeBase](https://www.sealifebase.ca/search.php)
- Sea surface temperature: [NOAA 5km Daily Global Satellite Sea Surface Temperature Anomaly v3.1](https://coralreefwatch.noaa.gov/product/5km/index_5km_ssta.php)
- Bathymetry: [General Bathymetric Chart of the Oceans](https://www.gebco.net/data-products/gridded-bathymetry-data#area)
- Exclusive Economic Zones: [Marineregions.org](Marineregions.org)

## Repo Structure:
```{r}
.
├── aquaculture_analysis.pdf               # Mapping suitable aquaculture (pdf)
├── aquaculture_analysis.qmd               # Mapping suitable aquaculture (Quarto)
├── data
│   ├── average_annual_sst_2008.tif        # Average annual SST for 2008
│   ├── average_annual_sst_2009.tif        # Average annual SST for 2009
│   ├── average_annual_sst_2010.tif        # Average annual SST for 2010
│   ├── average_annual_sst_2011.tif        # Average annual SST for 2011
│   ├── average_annual_sst_2012.tif        # Average annual SST for 2012
│   ├── depth.tif                          # Bathymetry data
│   └── wc_regions_clean.shp               # EEZ zones (shapefile)
├── .gitignore
└── README.md
```

## Contributors
Author: Kelly Loo\
Instructor: Annie Adams\
Teaching Assistant: Mary Salami
