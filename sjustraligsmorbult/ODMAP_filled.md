# ODMAP summary

## Overview

### Authorship

|Field        |Value                                                 |
|:------------|:-----------------------------------------------------|
|Study title  |Habitat suitability modelling for Baltic coastal fish |
|Author names |tobefilledbyuser                                      |
|Contact      |tobefilledbyuser                                      |
|Study link   |tobefilledbyuser                                      |

### Model objective

|Field           |Value                                                                         |
|:---------------|:-----------------------------------------------------------------------------|
|Model objective |Mapping environmental suitability for focal species in Swedish coastal waters |
|Target output   |Ensemble presence probability map + TSS-thresholded presence/absence raster   |

### Focal Taxon

|Field       |Value              |
|:-----------|:------------------|
|Focal Taxon |sjustraligsmorbult |

### Location

|Field    |Value                         |
|:--------|:-----------------------------|
|Location |Swedish Baltic coastal waters |

### Scale of Analysis

|Field               |Value                                                                          |
|:-------------------|:------------------------------------------------------------------------------|
|Spatial extent      |xmin=262300, xmax=921550, ymin=6128250, ymax=7331500 (EPSG:3006 (SWEREF99 TM)) |
|Spatial resolution  |250.0 x 250.0 m                                                                |
|Temporal extent     |Observations 2000-2025                                                         |
|Temporal resolution |Annual observations; multi-year climatological mean for prediction             |
|Boundary            |Swedish Exclusive Economic Zone coastal extent                                 |

### Biodiversity data

|Field              |Value                                                                |
|:------------------|:--------------------------------------------------------------------|
|Observation type   |Catch-per-unit-effort presence/absence at detonation-survey stations |
|Response data type |presence-absence                                                     |

### Predictors

|Field           |Value                                                                                                                  |
|:---------------|:----------------------------------------------------------------------------------------------------------------------|
|Predictor types |Environmental (bathymetry, salinity, temperature, wave, siktdjup, distance-to-sea); climate (per-year SST derivatives) |

### Hypotheses

|Field      |Value                                                                                 |
|:----------|:-------------------------------------------------------------------------------------|
|Hypotheses |Species distribution is constrained by depth, temperature, salinity and wave exposure |

### Assumptions

|Field             |Value                                                                                                      |
|:-----------------|:----------------------------------------------------------------------------------------------------------|
|Model assumptions |Catch surveys give unbiased presence/absence per station; predictors representative of habitat experienced |

### Algorithms

|Field                |Value                                           |
|:--------------------|:-----------------------------------------------|
|Modelling techniques |GAM, GLM, RF, XGBOOST                           |
|Model complexity     |OPT.strategy = user.defined                     |
|Model averaging      |EMcaByTSS, EMcvByTSS, EMmeanByTSS, EMwmeanByTSS |

### Workflow

|Field          |Value                                                                                                  |
|:--------------|:------------------------------------------------------------------------------------------------------|
|Model workflow |format -> fit -> CV eval -> ensemble (EMmean/EMcv/EMca/EMwmean) -> project to grid -> binary threshold |

### Software

|Field             |Value                                                                                                              |
|:-----------------|:------------------------------------------------------------------------------------------------------------------|
|Software          |biomod2 v4.3.4.5                                                                                                   |
|Code availability |Project code: github.com/SLU-marten/Ilaria_sdm                                                                     |
|Data availability |Observations: SLU Aqua kustfiskdata (df_clean.csv, restricted). Environmental rasters: SMHI + SLU Aqua bathymetry. |

## Data

### Biodiversity data

|Field                      |Value                                                                                                       |
|:--------------------------|:-----------------------------------------------------------------------------------------------------------|
|Taxon names                |sjustraligsmorbult                                                                                          |
|Taxonomic reference system |Dyntaxa (SLU Artdatabanken) / FishBase                                                                      |
|Ecological level           |Individual presence/absence per catch event                                                                 |
|Data sources               |SLU Aqua kustfiskdata (detonation-based coastal fish surveys)                                               |
|Sampling design            |Stratified coastal sampling at fixed stations, annually revisited                                           |
|Sample size                |NA                                                                                                          |
|Clipping                   |Stations outside predictor coverage dropped via complete.cases; year range 2000-2025                        |
|Scaling                    |none                                                                                                        |
|Cleaning                   |FS == tot, age_group == yoy, year in [2000,2025], depth parsed from character, raster fallback for NA depth |
|Absence data               |NA true absences (not pseudo-absences)                                                                      |
|Background data            |none (genuine presence/absence data)                                                                        |
|Errors and biases          |Imperfect detection; survey stations biased toward accessible coast                                         |

### Data partitioning

|Field           |Value                                                |
|:---------------|:----------------------------------------------------|
|Training data   |3 CV repetitions, 80% training per split (random CV) |
|Validation data |20% held-out per CV repetition                       |
|Test data       |None (CV-only evaluation)                            |

### Predictor variables

|Field                       |Value                                                                                                                                                                                                                                                                                                            |
|:---------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Predictor variables         |depth, slope, dist_10m, dist_offshore_5km, enclosure_index, siktdjup, current_speed_mean, upwelling_index_summer, wave_hs_mean, landuse_agri_pct_diffusion_v2, nutrient_load_index_diffusion_v2, runoff_annual_diffusion_v2, salinity_mean_summer, sst_mean_summer, sst_degree_days_over10_summer, protocol_high |
|Data sources                |SMHI oceanographic model (salinity, temperature, wave), SLU Aqua bathymetry/coastline distance, per-year SST derivatives                                                                                                                                                                                         |
|Spatial extent              |xmin=262300, xmax=921550, ymin=6128250, ymax=7331500                                                                                                                                                                                                                                                             |
|Spatial resolution          |250.0 x 250.0 m                                                                                                                                                                                                                                                                                                  |
|Coordinate reference system |EPSG:3006 (SWEREF99 TM)                                                                                                                                                                                                                                                                                          |
|Temporal extent             |Static rasters: long-term means. Temporal rasters: salinity_250m, sst_degree_days_over10_250m, sst_mean_250m (annual per-year values for observations; multi-year mean 2000-2024 for projection)                                                                                                                 |
|Temporal resolution         |Annual files per temporal predictor; single layer for static predictors                                                                                                                                                                                                                                          |
|Data processing             |CRS re-stamped from WKT name via CRS_NAME_TO_EPSG; reprojection to EPSG:3006 grid (bilinear); per-observation year matching for temporal predictors                                                                                                                                                              |
|Errors and biases           |Interpolated from coarse oceanographic models; edge effects near coast                                                                                                                                                                                                                                           |
|Dimension reduction         |None (VIF + pairwise correlations reported as diagnostics, no automated removal)                                                                                                                                                                                                                                 |

### Transfer data

|Field                     |Value |
|:-------------------------|:-----|
|Data sources              |      |
|Spatial extent            |      |
|Spatial resolution        |      |
|Temporal extent           |      |
|Temporal resolution       |      |
|Models and scenarios      |      |
|Data processing           |      |
|Quantification of Novelty |      |

## Model

### Variable pre-selection

|Field                  |Value |
|:----------------------|:-----|
|Variable pre-selection |      |

### Multicollinearity

|Field             |Value |
|:-----------------|:-----|
|Multicollinearity |      |

### Model settings

|Field                          |Value |
|:------------------------------|:-----|
|Model settings (fitting)       |      |
|Model settings (extrapolation) |      |

### Model estimates

|Field                 |Value |
|:---------------------|:-----|
|Coefficients          |      |
|Parameter uncertainty |      |
|Variable importance   |      |

### Model selection - model averaging - ensembles

|Field           |Value |
|:---------------|:-----|
|Model selection |      |
|Model averaging |      |
|Model ensembles |      |

### Analysis and Correction of non-independence

|Field                    |Value |
|:------------------------|:-----|
|Spatial autocorrelation  |      |
|Temporal autocorrelation |      |
|Nested data              |      |

### Threshold selection

|Field               |Value |
|:-------------------|:-----|
|Threshold selection |      |

## Assessment

### Performance statistics

|Field                          |Value                             |
|:------------------------------|:---------------------------------|
|Performance on training data   |AUCroc, BOYCE, TSS for all models |
|Performance on validation data |AUCroc, BOYCE, TSS for all models |
|Performance on test data       |AUCroc, BOYCE, TSS for all models |

### Plausibility check

|Field            |Value           |
|:----------------|:---------------|
|Response shapes  |Response curves |
|Expert judgement |                |

## Prediction

### Prediction output

|Field           |Value |
|:---------------|:-----|
|Prediction unit |      |
|Post-processing |      |

### Uncertainty quantification

|Field                   |Value |
|:-----------------------|:-----|
|Algorithmic uncertainty |      |
|Input data uncertainty  |      |
|Parameter uncertainty   |      |
|Scenario uncertainty    |      |
|Novel environments      |      |

