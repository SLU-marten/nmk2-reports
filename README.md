# SLU NMK2 — SDM körningsöversikt 250 m (2026-05-24)

Habitatmodell (Species Distribution Model) för 20 kustfiskarter i svenska
kustvatten, körd på 250 m upplösning. Publiceras som statiska HTML-filer
via GitHub Pages.

## Snabblänkar

- **[Körningsöversikt (alla 20 arter)](run_overview.html)** — start här
- Enskilda artrapporter under `<art>/species_report.html`, t.ex.
  [abborre](abborre/species_report.html), [gädda](gadda/species_report.html),
  [gös](gos/species_report.html)

## Innehåll i körningsöversikten

| Flik | Innehåll |
|---|---|
| **Overview** | Run summary med per-art validation-metrics, cross-species performance heatmap, variable importance heatmap |
| **Data** | Observationsdata-flöde + interaktiv karta (representativ art) |
| **Predictors** | Prediktor-stack med VIF / correlations / kartor (samma för alla arter) |
| **Model** | Sidomeny med val av art → laddar artens Model-flik i iframe (Setup / Tuning / Performance / Variable importance / Response curves / Maps) |

## Tekniska detaljer

- Modelleringsramverk: [biomod2](https://biomodhub.github.io/biomod2/) 4.3.4.5
- Algoritmer: GLM, GAM, RF, XGBOOST
- Ensembles: EMmean, EMcv, EMca, EMwmean (TSS &ge; 0.3 filter)
- Tröskelvärden för binarisering: TSS-optimal (Allouche 2006), P10 (Liu 2013), MinTP (Pearson 2007)
- Cross-validation: 3 × 70/30 stratified split
- Hyperparameter-tuning: Optuna (XGBOOST/RF), AIC-stepwise (GLM), bam-grid (GAM)
- Predictor-extraction: EPSG:3006 (SWEREF99 TM)
- Källkod: [github.com/redisland11/NMK2](https://github.com/redisland11/NMK2)

## Användning av rapporten

Öppna `run_overview.html` i en modern webbläsare (Chrome, Firefox, Edge).
Hela mappen är portabel — varje art-mapp innehåller en självgående
`species_report.html` som även fungerar fristående utanför körningsöversikten.

Tre binära tröskelvärden finns per art i `<art>/ensemble_binary*.tif`:

- `ensemble_binary.tif` — TSS-optimal (realised habitat, balanced)
- `ensemble_binary_p10.tif` — P10 (potential habitat, conservation default)
- `ensemble_binary_mintp.tif` — MinTP (maximal envelope, precautionary)

Se Threshold-kortet på Overview-fliken i varje art-rapport för cutoff-värden
och referenser.

## Genererad

Run ID: `run_250m_20sp_2026-05-24` · Resolution: 250 m · 20 arter
