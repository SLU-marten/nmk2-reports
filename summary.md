# SDM summary – 250m

Generated: 2026-05-26 04:35:51  
biomod2 4.3.4.5  
Algorithms: GLM, GAM, RF, XGBOOST  
Ensemble selection: TSS ≥ 0.3

## Performance (mean ± sd across CV runs)

|species            |algorithm    |AUCroc_calibration |AUCroc_validation |TSS_calibration |TSS_validation |BOYCE_calibration |BOYCE_validation |
|:------------------|:------------|:------------------|:-----------------|:---------------|:--------------|:-----------------|:----------------|
|abborre            |GLM          |0.78 ± 0.00        |0.78 ± 0.01       |0.41 ± 0.00     |0.40 ± 0.02    |1.00 ± 0.00       |0.99 ± 0.00      |
|abborre            |GAM          |0.79 ± 0.00        |0.78 ± 0.01       |0.43 ± 0.00     |0.40 ± 0.02    |1.00 ± 0.00       |1.00 ± 0.00      |
|abborre            |RF           |0.96 ± 0.00        |0.85 ± 0.07       |0.84 ± 0.01     |0.55 ± 0.19    |1.00 ± 0.00       |0.98 ± 0.02      |
|abborre            |XGBOOST      |0.94 ± 0.00        |0.87 ± 0.05       |0.75 ± 0.01     |0.58 ± 0.10    |1.00 ± 0.00       |0.98 ± 0.02      |
|bjorknabraxen      |GLM          |0.86 ± 0.00        |0.83 ± 0.02       |0.55 ± 0.01     |0.48 ± 0.05    |1.00 ± 0.00       |0.98 ± 0.01      |
|bjorknabraxen      |GAM          |0.88 ± 0.00        |0.85 ± 0.02       |0.59 ± 0.01     |0.54 ± 0.04    |0.99 ± 0.00       |0.97 ± 0.02      |
|bjorknabraxen      |RF           |0.99 ± 0.00        |0.89 ± 0.06       |0.96 ± 0.00     |0.51 ± 0.30    |0.91 ± 0.05       |0.90 ± 0.02      |
|bjorknabraxen      |XGBOOST      |0.98 ± 0.00        |0.91 ± 0.05       |0.92 ± 0.01     |0.61 ± 0.20    |1.00 ± 0.00       |0.88 ± 0.08      |
|elritsa            |GLM          |0.95 ± 0.00        |0.94 ± 0.01       |0.80 ± 0.01     |0.75 ± 0.06    |0.96 ± 0.02       |0.92 ± 0.04      |
|elritsa            |GAM          |0.96 ± 0.00        |0.94 ± 0.02       |0.85 ± 0.00     |0.77 ± 0.07    |0.96 ± 0.02       |0.94 ± 0.02      |
|elritsa            |RF           |0.99 ± 0.00        |0.95 ± 0.03       |0.96 ± 0.00     |0.68 ± 0.19    |0.90 ± 0.04       |0.82 ± 0.09      |
|elritsa            |XGBOOST      |0.99 ± 0.00        |0.96 ± 0.03       |0.97 ± 0.01     |0.66 ± 0.22    |0.99 ± 0.01       |0.79 ± 0.14      |
|gadda              |GLM          |0.83 ± 0.00        |0.83 ± 0.01       |0.52 ± 0.01     |0.51 ± 0.01    |1.00 ± 0.00       |0.99 ± 0.00      |
|gadda              |GAM          |0.85 ± 0.00        |0.83 ± 0.01       |0.53 ± 0.01     |0.50 ± 0.02    |1.00 ± 0.00       |0.99 ± 0.01      |
|gadda              |RF           |0.98 ± 0.00        |0.90 ± 0.05       |0.91 ± 0.01     |0.61 ± 0.19    |1.00 ± 0.00       |0.97 ± 0.03      |
|gadda              |XGBOOST      |0.97 ± 0.00        |0.92 ± 0.03       |0.82 ± 0.01     |0.68 ± 0.09    |1.00 ± 0.00       |0.98 ± 0.02      |
|gars               |GLM          |0.88 ± 0.01        |0.85 ± 0.03       |0.61 ± 0.02     |0.52 ± 0.05    |0.98 ± 0.00       |0.92 ± 0.06      |
|gars               |GAM          |0.88 ± 0.00        |0.85 ± 0.02       |0.61 ± 0.02     |0.54 ± 0.06    |0.98 ± 0.01       |0.92 ± 0.05      |
|gars               |RF           |1.00 ± 0.00        |0.90 ± 0.07       |0.99 ± 0.00     |0.40 ± 0.39    |0.94 ± 0.03       |0.72 ± 0.17      |
|gars               |XGBOOST      |1.00 ± 0.00        |0.91 ± 0.07       |0.98 ± 0.00     |0.46 ± 0.35    |0.99 ± 0.01       |0.80 ± 0.14      |
|gos                |GLM          |0.98 ± 0.00        |0.96 ± 0.03       |0.92 ± 0.01     |0.83 ± 0.10    |0.93 ± 0.03       |0.83 ± 0.13      |
|gos                |GAM          |0.99 ± 0.00        |0.90 ± 0.10       |0.98 ± 0.01     |0.55 ± 0.33    |0.93 ± 0.04       |0.52 ± 0.32      |
|gos                |RF           |0.99 ± 0.00        |0.94 ± 0.05       |0.93 ± 0.01     |0.76 ± 0.14    |0.94 ± 0.06       |0.92 ± 0.04      |
|gos                |XGBOOST      |1.00 ± 0.00        |0.92 ± 0.08       |0.98 ± 0.00     |0.66 ± 0.33    |0.94 ± 0.05       |0.80 ± 0.17      |
|id                 |GLM          |0.88 ± 0.01        |0.81 ± 0.05       |0.64 ± 0.03     |0.48 ± 0.10    |0.96 ± 0.02       |0.83 ± 0.13      |
|id                 |GAM          |0.95 ± 0.01        |0.81 ± 0.12       |0.83 ± 0.03     |0.48 ± 0.27    |0.97 ± 0.01       |0.88 ± 0.10      |
|id                 |RF           |0.97 ± 0.01        |0.75 ± 0.15       |0.89 ± 0.02     |0.43 ± 0.30    |0.82 ± 0.05       |0.60 ± 0.20      |
|id                 |XGBOOST      |1.00 ± 0.00        |0.87 ± 0.08       |0.97 ± 0.01     |0.47 ± 0.34    |0.98 ± 0.01       |0.82 ± 0.13      |
|loja               |GLM          |0.76 ± 0.00        |0.77 ± 0.01       |0.40 ± 0.00     |0.40 ± 0.03    |1.00 ± 0.00       |0.99 ± 0.01      |
|loja               |GAM          |0.79 ± 0.00        |0.77 ± 0.01       |0.44 ± 0.00     |0.41 ± 0.03    |1.00 ± 0.00       |0.99 ± 0.01      |
|loja               |RF           |0.97 ± 0.00        |0.86 ± 0.08       |0.93 ± 0.00     |0.50 ± 0.28    |0.86 ± 0.05       |0.88 ± 0.04      |
|loja               |XGBOOST      |0.95 ± 0.00        |0.86 ± 0.06       |0.77 ± 0.01     |0.56 ± 0.13    |0.98 ± 0.03       |0.95 ± 0.03      |
|mort               |GLM          |0.77 ± 0.00        |0.76 ± 0.01       |0.39 ± 0.00     |0.38 ± 0.02    |1.00 ± 0.00       |0.99 ± 0.00      |
|mort               |GAM          |0.78 ± 0.00        |0.77 ± 0.01       |0.42 ± 0.01     |0.39 ± 0.02    |1.00 ± 0.00       |1.00 ± 0.00      |
|mort               |RF           |0.96 ± 0.00        |0.88 ± 0.06       |0.89 ± 0.01     |0.56 ± 0.22    |0.98 ± 0.01       |0.96 ± 0.03      |
|mort               |XGBOOST      |0.95 ± 0.00        |0.89 ± 0.04       |0.80 ± 0.01     |0.61 ± 0.11    |1.00 ± 0.00       |0.95 ± 0.05      |
|nors               |GLM          |0.98 ± 0.00        |0.96 ± 0.03       |0.92 ± 0.01     |0.81 ± 0.12    |0.96 ± 0.02       |0.68 ± 0.27      |
|nors               |RF           |1.00 ± 0.00        |0.99 ± 0.01       |1.00 ± 0.00     |0.54 ± 0.33    |0.89 ± 0.07       |0.89 ± 0.07      |
|nors               |XGBOOST      |0.99 ± 0.00        |0.97 ± 0.02       |0.95 ± 0.00     |0.86 ± 0.07    |0.57 ± 0.24       |0.59 ± 0.35      |
|nors               |GAM          |1.00 ± NA          |1.00 ± NA         |0.99 ± NA       |0.99 ± NA      |0.97 ± NA         |0.97 ± NA        |
|ruda               |GLM          |0.94 ± 0.01        |0.90 ± 0.03       |0.79 ± 0.02     |0.70 ± 0.06    |0.92 ± 0.04       |0.84 ± 0.10      |
|ruda               |GAM          |0.97 ± 0.00        |0.88 ± 0.07       |0.89 ± 0.01     |0.65 ± 0.17    |0.95 ± 0.05       |0.85 ± 0.09      |
|ruda               |RF           |1.00 ± 0.00        |0.92 ± 0.05       |0.98 ± 0.00     |0.61 ± 0.25    |0.99 ± 0.01       |0.93 ± 0.06      |
|ruda               |XGBOOST      |0.97 ± 0.00        |0.91 ± 0.04       |0.86 ± 0.02     |0.66 ± 0.14    |0.97 ± 0.02       |0.77 ± 0.16      |
|sarv               |GLM          |0.92 ± 0.01        |0.90 ± 0.02       |0.71 ± 0.01     |0.67 ± 0.04    |0.99 ± 0.01       |0.96 ± 0.03      |
|sarv               |GAM          |0.94 ± 0.01        |0.90 ± 0.03       |0.75 ± 0.02     |0.65 ± 0.06    |0.98 ± 0.01       |0.90 ± 0.06      |
|sarv               |RF           |0.99 ± 0.00        |0.92 ± 0.05       |0.96 ± 0.00     |0.64 ± 0.21    |0.65 ± 0.08       |0.78 ± 0.14      |
|sarv               |XGBOOST      |0.99 ± 0.00        |0.91 ± 0.06       |0.97 ± 0.00     |0.61 ± 0.24    |0.98 ± 0.02       |0.74 ± 0.19      |
|sill               |GLM          |0.81 ± 0.00        |0.80 ± 0.01       |0.47 ± 0.00     |0.45 ± 0.01    |1.00 ± 0.00       |0.99 ± 0.01      |
|sill               |GAM          |0.84 ± 0.00        |0.82 ± 0.01       |0.53 ± 0.00     |0.51 ± 0.02    |0.99 ± 0.01       |0.97 ± 0.02      |
|sill               |RF           |0.99 ± 0.00        |0.90 ± 0.06       |0.96 ± 0.00     |0.53 ± 0.29    |0.88 ± 0.02       |0.87 ± 0.04      |
|sill               |XGBOOST      |0.98 ± 0.00        |0.91 ± 0.05       |0.91 ± 0.01     |0.64 ± 0.17    |0.88 ± 0.08       |0.88 ± 0.06      |
|sjustraligsmorbult |GLM          |0.98 ± 0.00        |0.97 ± 0.01       |0.92 ± 0.01     |0.83 ± 0.06    |0.89 ± 0.05       |0.51 ± 0.38      |
|sjustraligsmorbult |GAM          |0.99 ± 0.00        |0.96 ± 0.03       |0.97 ± 0.00     |0.66 ± 0.23    |0.96 ± 0.02       |0.45 ± 0.49      |
|sjustraligsmorbult |RF           |1.00 ± 0.00        |0.96 ± 0.03       |1.00 ± 0.00     |0.30 ± 0.47    |0.87 ± 0.19       |0.77 ± 0.14      |
|sjustraligsmorbult |XGBOOST      |1.00 ± 0.00        |0.96 ± 0.03       |1.00 ± 0.00     |0.35 ± 0.44    |1.00 ± 0.00       |0.65 ± 0.29      |
|skarpsill          |GLM          |0.91 ± 0.00        |0.90 ± 0.02       |0.69 ± 0.01     |0.66 ± 0.02    |0.99 ± 0.01       |0.97 ± 0.02      |
|skarpsill          |GAM          |0.94 ± 0.00        |0.92 ± 0.01       |0.76 ± 0.01     |0.71 ± 0.03    |0.99 ± 0.00       |0.98 ± 0.01      |
|skarpsill          |RF           |1.00 ± 0.00        |0.94 ± 0.04       |0.99 ± 0.00     |0.53 ± 0.31    |0.88 ± 0.05       |0.92 ± 0.05      |
|skarpsill          |XGBOOST      |1.00 ± 0.00        |0.96 ± 0.03       |0.98 ± 0.00     |0.64 ± 0.22    |0.98 ± 0.02       |0.90 ± 0.07      |
|smaspigg           |GLM          |0.85 ± 0.00        |0.83 ± 0.01       |0.56 ± 0.01     |0.53 ± 0.03    |1.00 ± 0.00       |0.98 ± 0.02      |
|smaspigg           |GAM          |0.87 ± 0.00        |0.84 ± 0.02       |0.58 ± 0.01     |0.53 ± 0.03    |1.00 ± 0.00       |0.98 ± 0.02      |
|smaspigg           |RF           |0.99 ± 0.00        |0.91 ± 0.06       |0.96 ± 0.00     |0.56 ± 0.26    |0.98 ± 0.03       |0.96 ± 0.02      |
|smaspigg           |XGBOOST      |0.98 ± 0.00        |0.92 ± 0.04       |0.87 ± 0.01     |0.67 ± 0.12    |1.00 ± 0.00       |0.98 ± 0.01      |
|storspigg          |GLM          |0.80 ± 0.00        |0.81 ± 0.00       |0.45 ± 0.00     |0.45 ± 0.01    |1.00 ± 0.00       |1.00 ± 0.00      |
|storspigg          |GAM          |0.82 ± 0.00        |0.82 ± 0.01       |0.50 ± 0.01     |0.49 ± 0.02    |1.00 ± 0.00       |1.00 ± 0.01      |
|storspigg          |RF           |0.97 ± 0.00        |0.90 ± 0.05       |0.85 ± 0.01     |0.64 ± 0.14    |1.00 ± 0.00       |0.99 ± 0.01      |
|storspigg          |XGBOOST      |0.95 ± 0.00        |0.90 ± 0.03       |0.77 ± 0.01     |0.65 ± 0.08    |1.00 ± 0.00       |0.99 ± 0.01      |
|stubb              |GLM          |0.79 ± 0.00        |0.78 ± 0.01       |0.45 ± 0.00     |0.44 ± 0.01    |1.00 ± 0.00       |0.98 ± 0.01      |
|stubb              |GAM          |0.80 ± 0.00        |0.79 ± 0.01       |0.47 ± 0.01     |0.44 ± 0.03    |1.00 ± 0.00       |0.99 ± 0.01      |
|stubb              |RF           |0.98 ± 0.00        |0.89 ± 0.06       |0.94 ± 0.00     |0.51 ± 0.29    |1.00 ± 0.00       |0.97 ± 0.02      |
|stubb              |XGBOOST      |0.98 ± 0.00        |0.89 ± 0.06       |0.90 ± 0.01     |0.60 ± 0.19    |1.00 ± 0.00       |0.99 ± 0.02      |
|sutare             |GLM          |0.90 ± 0.00        |0.89 ± 0.01       |0.67 ± 0.00     |0.62 ± 0.04    |0.98 ± 0.01       |0.91 ± 0.10      |
|sutare             |GAM          |0.94 ± 0.00        |0.90 ± 0.03       |0.76 ± 0.01     |0.67 ± 0.08    |0.99 ± 0.01       |0.97 ± 0.02      |
|sutare             |RF           |0.99 ± 0.00        |0.93 ± 0.04       |0.97 ± 0.00     |0.55 ± 0.29    |0.96 ± 0.02       |0.85 ± 0.11      |
|sutare             |XGBOOST      |0.99 ± 0.00        |0.94 ± 0.03       |0.93 ± 0.01     |0.69 ± 0.15    |0.99 ± 0.01       |0.77 ± 0.14      |
|svartsmorbult      |GLM          |0.87 ± 0.00        |0.86 ± 0.01       |0.61 ± 0.01     |0.60 ± 0.02    |1.00 ± 0.00       |0.98 ± 0.01      |
|svartsmorbult      |GAM          |0.87 ± 0.00        |0.85 ± 0.02       |0.62 ± 0.01     |0.56 ± 0.05    |0.99 ± 0.01       |0.98 ± 0.02      |
|svartsmorbult      |RF           |0.99 ± 0.00        |0.92 ± 0.05       |0.98 ± 0.00     |0.42 ± 0.38    |0.87 ± 0.07       |0.89 ± 0.08      |
|svartsmorbult      |XGBOOST      |0.99 ± 0.00        |0.92 ± 0.04       |0.92 ± 0.00     |0.58 ± 0.23    |1.00 ± 0.00       |0.95 ± 0.04      |
|abborre            |EMmeanByTSS  |0.93 ± 0.00        |0.84 ± 0.01       |0.72 ± 0.01     |0.53 ± 0.02    |1.00 ± 0.00       |0.99 ± 0.00      |
|abborre            |EMcaByTSS    |0.91 ± 0.00        |0.80 ± 0.01       |0.69 ± 0.01     |0.50 ± 0.01    |1.00 ± 0.00       |1.00 ± 0.00      |
|abborre            |EMwmeanByTSS |0.94 ± 0.00        |0.84 ± 0.01       |0.74 ± 0.01     |0.53 ± 0.01    |1.00 ± 0.00       |0.99 ± 0.00      |
|bjorknabraxen      |EMmeanByTSS  |0.97 ± 0.00        |0.88 ± 0.01       |0.87 ± 0.00     |0.61 ± 0.04    |1.00 ± 0.00       |0.99 ± 0.00      |
|bjorknabraxen      |EMcaByTSS    |0.97 ± 0.00        |0.84 ± 0.02       |0.83 ± 0.01     |0.57 ± 0.03    |1.00 ± 0.00       |1.00 ± 0.00      |
|bjorknabraxen      |EMwmeanByTSS |0.97 ± 0.00        |0.88 ± 0.01       |0.87 ± 0.02     |0.61 ± 0.04    |1.00 ± 0.00       |0.99 ± 0.00      |
|elritsa            |EMmeanByTSS  |0.99 ± 0.00        |0.95 ± 0.01       |0.93 ± 0.00     |0.79 ± 0.04    |1.00 ± 0.00       |0.93 ± 0.02      |
|elritsa            |EMcaByTSS    |0.99 ± 0.00        |0.91 ± 0.03       |0.93 ± 0.01     |0.76 ± 0.07    |1.00 ± 0.00       |0.97 ± 0.06      |
|elritsa            |EMwmeanByTSS |0.99 ± 0.00        |0.95 ± 0.01       |0.93 ± 0.00     |0.79 ± 0.04    |1.00 ± 0.00       |0.95 ± 0.02      |
|gadda              |EMmeanByTSS  |0.96 ± 0.00        |0.89 ± 0.00       |0.78 ± 0.00     |0.65 ± 0.02    |1.00 ± 0.00       |1.00 ± 0.00      |
|gadda              |EMcaByTSS    |0.95 ± 0.00        |0.86 ± 0.01       |0.74 ± 0.01     |0.60 ± 0.02    |1.00 ± 0.00       |1.00 ± 0.00      |
|gadda              |EMwmeanByTSS |0.96 ± 0.00        |0.89 ± 0.00       |0.79 ± 0.01     |0.65 ± 0.02    |1.00 ± 0.00       |1.00 ± 0.00      |
|gars               |EMmeanByTSS  |0.94 ± 0.06        |0.87 ± 0.04       |0.77 ± 0.16     |0.60 ± 0.07    |1.00 ± 0.00       |0.95 ± 0.04      |
|gars               |EMcaByTSS    |0.91 ± 0.07        |0.81 ± 0.03       |0.71 ± 0.11     |0.54 ± 0.05    |0.95 ± 0.10       |1.00 ± 0.00      |
|gars               |EMwmeanByTSS |0.94 ± 0.05        |0.86 ± 0.04       |0.77 ± 0.17     |0.59 ± 0.06    |1.00 ± 0.00       |0.95 ± 0.03      |
|gos                |EMmeanByTSS  |1.00 ± 0.00        |0.94 ± 0.05       |0.98 ± 0.00     |0.84 ± 0.12    |0.97 ± 0.01       |0.78 ± 0.12      |
|gos                |EMcaByTSS    |1.00 ± 0.00        |0.92 ± 0.06       |0.98 ± 0.00     |0.77 ± 0.10    |1.00 ± 0.00       |0.94 ± 0.10      |
|gos                |EMwmeanByTSS |1.00 ± 0.00        |0.94 ± 0.05       |0.97 ± 0.00     |0.84 ± 0.11    |0.98 ± 0.01       |0.80 ± 0.05      |
|id                 |EMmeanByTSS  |0.97 ± 0.05        |0.80 ± 0.05       |0.87 ± 0.13     |0.52 ± 0.02    |0.99 ± 0.01       |0.86 ± 0.03      |
|id                 |EMcaByTSS    |0.95 ± 0.07        |0.75 ± 0.02       |0.86 ± 0.13     |0.46 ± 0.02    |1.00 ± 0.00       |0.97 ± 0.06      |
|id                 |EMwmeanByTSS |0.97 ± 0.05        |0.80 ± 0.05       |0.86 ± 0.13     |0.52 ± 0.02    |0.98 ± 0.01       |0.86 ± 0.03      |
|loja               |EMmeanByTSS  |0.95 ± 0.00        |0.83 ± 0.02       |0.76 ± 0.01     |0.51 ± 0.03    |1.00 ± 0.00       |0.98 ± 0.01      |
|loja               |EMcaByTSS    |0.93 ± 0.00        |0.80 ± 0.02       |0.73 ± 0.01     |0.49 ± 0.04    |1.00 ± 0.00       |1.00 ± 0.00      |
|loja               |EMwmeanByTSS |0.95 ± 0.01        |0.83 ± 0.02       |0.78 ± 0.05     |0.51 ± 0.03    |1.00 ± 0.00       |0.98 ± 0.00      |
|mort               |EMmeanByTSS  |0.94 ± 0.00        |0.85 ± 0.00       |0.77 ± 0.01     |0.57 ± 0.01    |1.00 ± 0.00       |1.00 ± 0.00      |
|mort               |EMcaByTSS    |0.93 ± 0.00        |0.81 ± 0.00       |0.71 ± 0.00     |0.52 ± 0.01    |1.00 ± 0.00       |1.00 ± 0.00      |
|mort               |EMwmeanByTSS |0.95 ± 0.00        |0.86 ± 0.00       |0.80 ± 0.01     |0.57 ± 0.01    |1.00 ± 0.00       |1.00 ± 0.00      |
|nors               |EMmeanByTSS  |1.00 ± 0.00        |0.98 ± 0.01       |0.98 ± 0.01     |0.92 ± 0.05    |0.97 ± 0.02       |0.86 ± 0.08      |
|nors               |EMcaByTSS    |1.00 ± 0.01        |0.95 ± 0.00       |0.97 ± 0.02     |0.88 ± 0.01    |1.00 ± 0.00       |1.00 ± 0.00      |
|nors               |EMwmeanByTSS |1.00 ± 0.00        |0.98 ± 0.01       |0.97 ± 0.02     |0.92 ± 0.04    |0.95 ± 0.02       |0.84 ± 0.10      |
|ruda               |EMmeanByTSS  |0.99 ± 0.00        |0.91 ± 0.01       |0.93 ± 0.01     |0.67 ± 0.07    |0.99 ± 0.00       |0.91 ± 0.02      |
|ruda               |EMcaByTSS    |0.99 ± 0.00        |0.87 ± 0.02       |0.95 ± 0.01     |0.65 ± 0.08    |1.00 ± 0.00       |0.90 ± 0.00      |
|ruda               |EMwmeanByTSS |0.99 ± 0.00        |0.91 ± 0.01       |0.93 ± 0.01     |0.69 ± 0.07    |0.99 ± 0.01       |0.89 ± 0.02      |
|sarv               |EMmeanByTSS  |0.98 ± 0.00        |0.92 ± 0.02       |0.93 ± 0.01     |0.73 ± 0.04    |0.99 ± 0.00       |0.94 ± 0.01      |
|sarv               |EMcaByTSS    |0.98 ± 0.00        |0.89 ± 0.02       |0.92 ± 0.02     |0.68 ± 0.04    |1.00 ± 0.00       |1.00 ± 0.00      |
|sarv               |EMwmeanByTSS |0.98 ± 0.00        |0.92 ± 0.02       |0.92 ± 0.02     |0.72 ± 0.05    |1.00 ± 0.00       |0.94 ± 0.02      |
|sill               |EMmeanByTSS  |0.97 ± 0.00        |0.89 ± 0.01       |0.84 ± 0.00     |0.64 ± 0.01    |1.00 ± 0.00       |0.99 ± 0.01      |
|sill               |EMcaByTSS    |0.97 ± 0.00        |0.84 ± 0.01       |0.80 ± 0.01     |0.57 ± 0.00    |1.00 ± 0.00       |1.00 ± 0.00      |
|sill               |EMwmeanByTSS |0.97 ± 0.01        |0.89 ± 0.01       |0.84 ± 0.03     |0.64 ± 0.01    |1.00 ± 0.00       |0.99 ± 0.01      |
|sjustraligsmorbult |EMmeanByTSS  |0.99 ± 0.00        |0.97 ± 0.01       |0.98 ± 0.01     |0.90 ± 0.03    |0.98 ± 0.01       |0.75 ± 0.11      |
|sjustraligsmorbult |EMcaByTSS    |0.99 ± 0.00        |0.93 ± 0.02       |0.98 ± 0.01     |0.84 ± 0.02    |1.00 ± 0.00       |1.00 ± 0.00      |
|sjustraligsmorbult |EMwmeanByTSS |0.99 ± 0.00        |0.97 ± 0.01       |0.97 ± 0.01     |0.90 ± 0.03    |0.98 ± 0.01       |0.76 ± 0.09      |
|skarpsill          |EMmeanByTSS  |0.99 ± 0.00        |0.95 ± 0.01       |0.94 ± 0.01     |0.78 ± 0.04    |1.00 ± 0.00       |0.97 ± 0.00      |
|skarpsill          |EMcaByTSS    |0.99 ± 0.00        |0.92 ± 0.01       |0.93 ± 0.01     |0.73 ± 0.02    |1.00 ± 0.00       |1.00 ± 0.00      |
|skarpsill          |EMwmeanByTSS |0.99 ± 0.00        |0.94 ± 0.01       |0.92 ± 0.02     |0.78 ± 0.04    |1.00 ± 0.00       |0.98 ± 0.01      |
|smaspigg           |EMmeanByTSS  |0.97 ± 0.00        |0.89 ± 0.01       |0.83 ± 0.01     |0.62 ± 0.02    |1.00 ± 0.00       |0.99 ± 0.00      |
|smaspigg           |EMcaByTSS    |0.97 ± 0.00        |0.86 ± 0.01       |0.80 ± 0.01     |0.59 ± 0.03    |1.00 ± 0.00       |1.00 ± 0.00      |
|smaspigg           |EMwmeanByTSS |0.97 ± 0.01        |0.89 ± 0.01       |0.83 ± 0.02     |0.62 ± 0.02    |1.00 ± 0.00       |0.99 ± 0.00      |
|storspigg          |EMmeanByTSS  |0.94 ± 0.00        |0.88 ± 0.00       |0.75 ± 0.00     |0.62 ± 0.01    |1.00 ± 0.00       |1.00 ± 0.00      |
|storspigg          |EMcaByTSS    |0.92 ± 0.00        |0.85 ± 0.01       |0.73 ± 0.01     |0.59 ± 0.02    |1.00 ± 0.00       |1.00 ± 0.00      |
|storspigg          |EMwmeanByTSS |0.95 ± 0.00        |0.88 ± 0.01       |0.77 ± 0.01     |0.63 ± 0.02    |1.00 ± 0.00       |1.00 ± 0.00      |
|stubb              |EMmeanByTSS  |0.97 ± 0.00        |0.86 ± 0.00       |0.84 ± 0.01     |0.55 ± 0.00    |1.00 ± 0.00       |0.99 ± 0.00      |
|stubb              |EMcaByTSS    |0.96 ± 0.00        |0.82 ± 0.01       |0.81 ± 0.01     |0.50 ± 0.02    |1.00 ± 0.00       |1.00 ± 0.00      |
|stubb              |EMwmeanByTSS |0.97 ± 0.00        |0.86 ± 0.00       |0.85 ± 0.02     |0.55 ± 0.00    |1.00 ± 0.00       |0.99 ± 0.00      |
|sutare             |EMmeanByTSS  |0.98 ± 0.00        |0.93 ± 0.01       |0.91 ± 0.00     |0.74 ± 0.04    |1.00 ± 0.00       |0.93 ± 0.02      |
|sutare             |EMcaByTSS    |0.98 ± 0.00        |0.90 ± 0.02       |0.92 ± 0.01     |0.67 ± 0.07    |1.00 ± 0.00       |1.00 ± 0.00      |
|sutare             |EMwmeanByTSS |0.98 ± 0.00        |0.93 ± 0.01       |0.90 ± 0.01     |0.74 ± 0.04    |1.00 ± 0.00       |0.92 ± 0.03      |
|svartsmorbult      |EMmeanByTSS  |0.96 ± 0.02        |0.89 ± 0.01       |0.81 ± 0.04     |0.66 ± 0.01    |1.00 ± 0.00       |0.98 ± 0.01      |
|svartsmorbult      |EMcaByTSS    |0.96 ± 0.02        |0.86 ± 0.02       |0.82 ± 0.05     |0.60 ± 0.06    |1.00 ± 0.00       |1.00 ± 0.00      |
|svartsmorbult      |EMwmeanByTSS |0.95 ± 0.02        |0.89 ± 0.01       |0.81 ± 0.07     |0.66 ± 0.02    |1.00 ± 0.00       |0.98 ± 0.00      |

## Top-3 predictors per species (submodel-level)

Mean permutation importance across individual algorithms (GLM, GAM, RF, XGBOOST).

|species            |top_predictors                                                                     |
|:------------------|:----------------------------------------------------------------------------------|
|abborre            |landuse_agri_pct_diffusion_v2, runoff_annual_diffusion_v2, protocol_high           |
|bjorknabraxen      |sst_mean_summer, dist_offshore_5km, sst_degree_days_over10_summer                  |
|elritsa            |landuse_agri_pct_diffusion_v2, dist_offshore_5km, upwelling_index_summer           |
|gadda              |runoff_annual_diffusion_v2, sst_mean_summer, nutrient_load_index_diffusion_v2      |
|gars               |landuse_agri_pct_diffusion_v2, dist_offshore_5km, protocol_high                    |
|gos                |runoff_annual_diffusion_v2, dist_offshore_5km, salinity_mean_summer                |
|id                 |current_speed_mean, runoff_annual_diffusion_v2, nutrient_load_index_diffusion_v2   |
|loja               |sst_degree_days_over10_summer, salinity_mean_summer, landuse_agri_pct_diffusion_v2 |
|mort               |dist_offshore_5km, wave_hs_mean, sst_degree_days_over10_summer                     |
|nors               |runoff_annual_diffusion_v2, wave_hs_mean, sst_mean_summer                          |
|ruda               |salinity_mean_summer, sst_mean_summer, landuse_agri_pct_diffusion_v2               |
|sarv               |runoff_annual_diffusion_v2, depth, sst_mean_summer                                 |
|sill               |sst_degree_days_over10_summer, runoff_annual_diffusion_v2, sst_mean_summer         |
|sjustraligsmorbult |salinity_mean_summer, landuse_agri_pct_diffusion_v2, dist_offshore_5km             |
|skarpsill          |salinity_mean_summer, sst_degree_days_over10_summer, sst_mean_summer               |
|smaspigg           |landuse_agri_pct_diffusion_v2, protocol_high, salinity_mean_summer                 |
|storspigg          |dist_offshore_5km, protocol_high, landuse_agri_pct_diffusion_v2                    |
|stubb              |protocol_high, salinity_mean_summer, sst_mean_summer                               |
|sutare             |salinity_mean_summer, landuse_agri_pct_diffusion_v2, runoff_annual_diffusion_v2    |
|svartsmorbult      |protocol_high, salinity_mean_summer, runoff_annual_diffusion_v2                    |

## Top-3 predictors per species (ensemble-level)

Permutation importance on the ensemble-combined prediction — reflects which predictors drive the final projected maps. Importance value (0-1) in parentheses.

|species            |top_predictors                                                                                             |
|:------------------|:----------------------------------------------------------------------------------------------------------|
|abborre            |protocol_high (0.18), runoff_annual_diffusion_v2 (0.17), sst_degree_days_over10_summer (0.17)              |
|bjorknabraxen      |sst_mean_summer (0.28), dist_offshore_5km (0.25), sst_degree_days_over10_summer (0.25)                     |
|elritsa            |landuse_agri_pct_diffusion_v2 (0.34), dist_offshore_5km (0.25), salinity_mean_summer (0.21)                |
|gadda              |runoff_annual_diffusion_v2 (0.20), sst_mean_summer (0.20), nutrient_load_index_diffusion_v2 (0.18)         |
|gars               |landuse_agri_pct_diffusion_v2 (0.41), dist_offshore_5km (0.24), protocol_high (0.22)                       |
|gos                |dist_offshore_5km (0.33), salinity_mean_summer (0.32), runoff_annual_diffusion_v2 (0.25)                   |
|id                 |current_speed_mean (0.46), runoff_annual_diffusion_v2 (0.32), upwelling_index_summer (0.30)                |
|loja               |sst_degree_days_over10_summer (0.24), landuse_agri_pct_diffusion_v2 (0.22), depth (0.20)                   |
|mort               |dist_offshore_5km (0.23), wave_hs_mean (0.15), sst_degree_days_over10_summer (0.15)                        |
|nors               |sst_mean_summer (0.38), runoff_annual_diffusion_v2 (0.28), landuse_agri_pct_diffusion_v2 (0.28)            |
|ruda               |sst_mean_summer (0.27), salinity_mean_summer (0.24), landuse_agri_pct_diffusion_v2 (0.23)                  |
|sarv               |sst_mean_summer (0.34), runoff_annual_diffusion_v2 (0.28), enclosure_index (0.24)                          |
|sill               |sst_degree_days_over10_summer (0.40), runoff_annual_diffusion_v2 (0.25), sst_mean_summer (0.22)            |
|sjustraligsmorbult |salinity_mean_summer (0.50), landuse_agri_pct_diffusion_v2 (0.31), nutrient_load_index_diffusion_v2 (0.29) |
|skarpsill          |salinity_mean_summer (0.48), sst_mean_summer (0.25), sst_degree_days_over10_summer (0.25)                  |
|smaspigg           |landuse_agri_pct_diffusion_v2 (0.28), salinity_mean_summer (0.23), protocol_high (0.23)                    |
|storspigg          |dist_offshore_5km (0.29), protocol_high (0.27), landuse_agri_pct_diffusion_v2 (0.11)                       |
|stubb              |protocol_high (0.41), salinity_mean_summer (0.19), sst_mean_summer (0.17)                                  |
|sutare             |landuse_agri_pct_diffusion_v2 (0.29), salinity_mean_summer (0.26), sst_mean_summer (0.25)                  |
|svartsmorbult      |protocol_high (0.43), salinity_mean_summer (0.25), runoff_annual_diffusion_v2 (0.12)                       |

## Recommended binary thresholds (TSS-optimal, averaged over algorithms)

|species            |   cutoff|
|:------------------|--------:|
|abborre            | 620.6250|
|bjorknabraxen      | 604.0000|
|elritsa            | 594.9375|
|gadda              | 592.9375|
|gars               | 602.6250|
|gos                | 701.5000|
|id                 | 358.3333|
|loja               | 598.0000|
|mort               | 594.6250|
|nors               | 635.1538|
|ruda               | 593.0625|
|sarv               | 585.4375|
|sill               | 616.8750|
|sjustraligsmorbult | 700.6250|
|skarpsill          | 584.9375|
|smaspigg           | 562.5625|
|storspigg          | 553.1875|
|stubb              | 507.3750|
|sutare             | 573.7500|
|svartsmorbult      | 568.0625|

## Predictor VIF

Variance Inflation Factor per predictor (no iterative exclusion — review and drop manually if needed).

|predictor                        |   vif|
|:--------------------------------|-----:|
|sst_mean_summer                  | 50.80|
|sst_degree_days_over10_summer    | 26.60|
|salinity_mean_summer             | 12.12|
|wave_hs_mean                     |  4.01|
|dist_offshore_5km                |  3.91|
|runoff_annual_diffusion_v2       |  3.63|
|depth                            |  3.55|
|siktdjup                         |  3.00|
|upwelling_index_summer           |  2.92|
|current_speed_mean               |  2.40|
|landuse_agri_pct_diffusion_v2    |  2.27|
|enclosure_index                  |  2.06|
|protocol_high                    |  2.00|
|slope                            |  1.41|
|nutrient_load_index_diffusion_v2 |  1.30|
|dist_10m                         |  1.21|

## Spatial autocorrelation of residuals (Moran's I)

Moran's I computed on `presence - ensemble_mean` at observation coordinates using 8-nearest-neighbour row-standardised weights. Tests the null hypothesis of no positive spatial autocorrelation (one-sided).

|species            |     n| morans_i| expected|     sd| p_value|flag     |
|:------------------|-----:|--------:|--------:|------:|-------:|:--------|
|abborre            | 17387|    0.188|   -1e-04| 0.0036|       0|moderate |
|bjorknabraxen      | 17202|    0.454|   -1e-04| 0.0036|       0|strong   |
|elritsa            | 17203|    0.653|   -1e-04| 0.0036|       0|strong   |
|gadda              | 17342|    0.265|   -1e-04| 0.0036|       0|moderate |
|gars               | 17203|    0.650|   -1e-04| 0.0036|       0|strong   |
|gos                | 15619|    0.889|   -1e-04| 0.0038|       0|strong   |
|id                 | 17203|    0.701|   -1e-04| 0.0036|       0|strong   |
|loja               | 17201|    0.310|   -1e-04| 0.0036|       0|strong   |
|mort               | 17147|    0.232|   -1e-04| 0.0036|       0|moderate |
|nors               | 17203|    0.631|   -1e-04| 0.0036|       0|strong   |
|ruda               | 17203|    0.826|   -1e-04| 0.0036|       0|strong   |
|sarv               | 17199|    0.711|   -1e-04| 0.0036|       0|strong   |
|sill               | 16733|    0.278|   -1e-04| 0.0036|       0|moderate |
|sjustraligsmorbult | 15619|    0.704|   -1e-04| 0.0038|       0|strong   |
|skarpsill          | 16733|    0.457|   -1e-04| 0.0036|       0|strong   |
|smaspigg           | 15619|    0.303|   -1e-04| 0.0038|       0|strong   |
|storspigg          | 17158|    0.190|   -1e-04| 0.0036|       0|moderate |
|stubb              | 17202|    0.247|   -1e-04| 0.0036|       0|moderate |
|sutare             | 17203|    0.765|   -1e-04| 0.0036|       0|strong   |
|svartsmorbult      | 17203|    0.443|   -1e-04| 0.0036|       0|strong   |

**Tolkning:**

- `morans_i` ≈ `expected` (nära 0): residualerna är rumsligt oberoende — modellen har fångat den rumsliga strukturen. Bra.
- `morans_i` > 0 signifikant (p < 0.05): **positiv rumslig autokorrelation kvar** — närbelägna observationer har liknande residualer, vilket betyder att modellen missat en rumslig komponent (t.ex. en saknad prediktor, lokal habitatstruktur, eller samplingbias). CV-metriker är då **systematiskt optimistiska** eftersom stratified/random CV bryter mot oberoende-antagandet.
- `morans_i` < 0 (sällsynt): residualerna är mer olika än väntat — ovanligt i ekologiska data.

**Grova riktmärken:** `|I| < 0.05` = ingen SAC; `0.05-0.15` = svag; `0.15-0.30` = måttlig; `> 0.30` = stark. Om flagga ≥ måttlig, överväg `CV_STRATEGY = "block"` eller lägg till en saknad rumslig prediktor.

## Flags

Performance bands for TSS follow Allouche, Tsoar & Kadmon (2006):  
poor < 0.2 ≤ fair < 0.4 ≤ good < 0.6 ≤ very good < 0.8 ≤ excellent

|species            |algorithm    |dataset    | mean_score|flag      |
|:------------------|:------------|:----------|----------:|:---------|
|abborre            |GLM          |validation |  0.3970000|fair      |
|abborre            |GAM          |validation |  0.4020000|good      |
|abborre            |RF           |validation |  0.5495000|good      |
|abborre            |XGBOOST      |validation |  0.5755000|good      |
|bjorknabraxen      |GLM          |validation |  0.4847500|good      |
|bjorknabraxen      |GAM          |validation |  0.5360000|good      |
|bjorknabraxen      |RF           |validation |  0.5137500|good      |
|bjorknabraxen      |XGBOOST      |validation |  0.6120000|very good |
|elritsa            |GLM          |validation |  0.7455000|very good |
|elritsa            |GAM          |validation |  0.7677500|very good |
|elritsa            |RF           |validation |  0.6757500|very good |
|elritsa            |XGBOOST      |validation |  0.6567500|very good |
|gadda              |GLM          |validation |  0.5112500|good      |
|gadda              |GAM          |validation |  0.5050000|good      |
|gadda              |RF           |validation |  0.6097500|very good |
|gadda              |XGBOOST      |validation |  0.6835000|very good |
|gars               |GLM          |validation |  0.5210000|good      |
|gars               |GAM          |validation |  0.5380000|good      |
|gars               |RF           |validation |  0.4050000|good      |
|gars               |XGBOOST      |validation |  0.4620000|good      |
|gos                |GLM          |validation |  0.8330000|excellent |
|gos                |GAM          |validation |  0.5520000|good      |
|gos                |RF           |validation |  0.7580000|very good |
|gos                |XGBOOST      |validation |  0.6572500|very good |
|id                 |GLM          |validation |  0.4802500|good      |
|id                 |GAM          |validation |  0.4840000|good      |
|id                 |RF           |validation |  0.4335000|good      |
|id                 |XGBOOST      |validation |  0.4660000|good      |
|loja               |GLM          |validation |  0.4032500|good      |
|loja               |GAM          |validation |  0.4130000|good      |
|loja               |RF           |validation |  0.4980000|good      |
|loja               |XGBOOST      |validation |  0.5642500|good      |
|mort               |GLM          |validation |  0.3752500|fair      |
|mort               |GAM          |validation |  0.3872500|fair      |
|mort               |RF           |validation |  0.5585000|good      |
|mort               |XGBOOST      |validation |  0.6140000|very good |
|nors               |GLM          |validation |  0.8062500|excellent |
|nors               |RF           |validation |  0.5450000|good      |
|nors               |XGBOOST      |validation |  0.8650000|excellent |
|nors               |GAM          |validation |  0.9920000|excellent |
|ruda               |GLM          |validation |  0.7012500|very good |
|ruda               |GAM          |validation |  0.6470000|very good |
|ruda               |RF           |validation |  0.6072500|very good |
|ruda               |XGBOOST      |validation |  0.6595000|very good |
|sarv               |GLM          |validation |  0.6740000|very good |
|sarv               |GAM          |validation |  0.6507500|very good |
|sarv               |RF           |validation |  0.6440000|very good |
|sarv               |XGBOOST      |validation |  0.6055000|very good |
|sill               |GLM          |validation |  0.4530000|good      |
|sill               |GAM          |validation |  0.5090000|good      |
|sill               |RF           |validation |  0.5287500|good      |
|sill               |XGBOOST      |validation |  0.6415000|very good |
|sjustraligsmorbult |GLM          |validation |  0.8267500|excellent |
|sjustraligsmorbult |GAM          |validation |  0.6575000|very good |
|sjustraligsmorbult |RF           |validation |  0.2972500|fair      |
|sjustraligsmorbult |XGBOOST      |validation |  0.3460000|fair      |
|skarpsill          |GLM          |validation |  0.6632500|very good |
|skarpsill          |GAM          |validation |  0.7117500|very good |
|skarpsill          |RF           |validation |  0.5320000|good      |
|skarpsill          |XGBOOST      |validation |  0.6447500|very good |
|smaspigg           |GLM          |validation |  0.5335000|good      |
|smaspigg           |GAM          |validation |  0.5342500|good      |
|smaspigg           |RF           |validation |  0.5610000|good      |
|smaspigg           |XGBOOST      |validation |  0.6745000|very good |
|storspigg          |GLM          |validation |  0.4492500|good      |
|storspigg          |GAM          |validation |  0.4885000|good      |
|storspigg          |RF           |validation |  0.6400000|very good |
|storspigg          |XGBOOST      |validation |  0.6512500|very good |
|stubb              |GLM          |validation |  0.4352500|good      |
|stubb              |GAM          |validation |  0.4435000|good      |
|stubb              |RF           |validation |  0.5115000|good      |
|stubb              |XGBOOST      |validation |  0.6012500|very good |
|sutare             |GLM          |validation |  0.6215000|very good |
|sutare             |GAM          |validation |  0.6707500|very good |
|sutare             |RF           |validation |  0.5460000|good      |
|sutare             |XGBOOST      |validation |  0.6925000|very good |
|svartsmorbult      |GLM          |validation |  0.5985000|good      |
|svartsmorbult      |GAM          |validation |  0.5622500|good      |
|svartsmorbult      |RF           |validation |  0.4177500|good      |
|svartsmorbult      |XGBOOST      |validation |  0.5820000|good      |
|abborre            |EMmeanByTSS  |validation |  0.5323333|good      |
|abborre            |EMcaByTSS    |validation |  0.4970000|good      |
|abborre            |EMwmeanByTSS |validation |  0.5340000|good      |
|bjorknabraxen      |EMmeanByTSS  |validation |  0.6116667|very good |
|bjorknabraxen      |EMcaByTSS    |validation |  0.5670000|good      |
|bjorknabraxen      |EMwmeanByTSS |validation |  0.6143333|very good |
|elritsa            |EMmeanByTSS  |validation |  0.7893333|very good |
|elritsa            |EMcaByTSS    |validation |  0.7556667|very good |
|elritsa            |EMwmeanByTSS |validation |  0.7903333|very good |
|gadda              |EMmeanByTSS  |validation |  0.6466667|very good |
|gadda              |EMcaByTSS    |validation |  0.6046667|very good |
|gadda              |EMwmeanByTSS |validation |  0.6493333|very good |
|gars               |EMmeanByTSS  |validation |  0.5966667|good      |
|gars               |EMcaByTSS    |validation |  0.5383333|good      |
|gars               |EMwmeanByTSS |validation |  0.5910000|good      |
|gos                |EMmeanByTSS  |validation |  0.8356667|excellent |
|gos                |EMcaByTSS    |validation |  0.7686667|very good |
|gos                |EMwmeanByTSS |validation |  0.8373333|excellent |
|id                 |EMmeanByTSS  |validation |  0.5213333|good      |
|id                 |EMcaByTSS    |validation |  0.4620000|good      |
|id                 |EMwmeanByTSS |validation |  0.5226667|good      |
|loja               |EMmeanByTSS  |validation |  0.5140000|good      |
|loja               |EMcaByTSS    |validation |  0.4853333|good      |
|loja               |EMwmeanByTSS |validation |  0.5143333|good      |
|mort               |EMmeanByTSS  |validation |  0.5680000|good      |
|mort               |EMcaByTSS    |validation |  0.5180000|good      |
|mort               |EMwmeanByTSS |validation |  0.5726667|good      |
|nors               |EMmeanByTSS  |validation |  0.9153333|excellent |
|nors               |EMcaByTSS    |validation |  0.8750000|excellent |
|nors               |EMwmeanByTSS |validation |  0.9186667|excellent |
|ruda               |EMmeanByTSS  |validation |  0.6726667|very good |
|ruda               |EMcaByTSS    |validation |  0.6530000|very good |
|ruda               |EMwmeanByTSS |validation |  0.6883333|very good |
|sarv               |EMmeanByTSS  |validation |  0.7266667|very good |
|sarv               |EMcaByTSS    |validation |  0.6796667|very good |
|sarv               |EMwmeanByTSS |validation |  0.7240000|very good |
|sill               |EMmeanByTSS  |validation |  0.6383333|very good |
|sill               |EMcaByTSS    |validation |  0.5746667|good      |
|sill               |EMwmeanByTSS |validation |  0.6410000|very good |
|sjustraligsmorbult |EMmeanByTSS  |validation |  0.9036667|excellent |
|sjustraligsmorbult |EMcaByTSS    |validation |  0.8400000|excellent |
|sjustraligsmorbult |EMwmeanByTSS |validation |  0.8976667|excellent |
|skarpsill          |EMmeanByTSS  |validation |  0.7810000|very good |
|skarpsill          |EMcaByTSS    |validation |  0.7263333|very good |
|skarpsill          |EMwmeanByTSS |validation |  0.7760000|very good |
|smaspigg           |EMmeanByTSS  |validation |  0.6166667|very good |
|smaspigg           |EMcaByTSS    |validation |  0.5870000|good      |
|smaspigg           |EMwmeanByTSS |validation |  0.6153333|very good |
|storspigg          |EMmeanByTSS  |validation |  0.6176667|very good |
|storspigg          |EMcaByTSS    |validation |  0.5853333|good      |
|storspigg          |EMwmeanByTSS |validation |  0.6256667|very good |
|stubb              |EMmeanByTSS  |validation |  0.5500000|good      |
|stubb              |EMcaByTSS    |validation |  0.4956667|good      |
|stubb              |EMwmeanByTSS |validation |  0.5486667|good      |
|sutare             |EMmeanByTSS  |validation |  0.7390000|very good |
|sutare             |EMcaByTSS    |validation |  0.6683333|very good |
|sutare             |EMwmeanByTSS |validation |  0.7366667|very good |
|svartsmorbult      |EMmeanByTSS  |validation |  0.6586667|very good |
|svartsmorbult      |EMcaByTSS    |validation |  0.6043333|very good |
|svartsmorbult      |EMwmeanByTSS |validation |  0.6560000|very good |

---

**Reference:** Allouche, O., Tsoar, A., & Kadmon, R. (2006). Assessing the accuracy of species distribution models: prevalence, kappa and the true skill statistic (TSS). *Journal of Applied Ecology* 43(6): 1223-1232.
