# orange-saglik-sigortasi-regresyon
Orange3 data mining workflow for preprocessing, BMI feature engineering, regression model comparison, and prediction export.


# Orange3 Data Mining Workflow

Final exam data mining project built in **Orange3** with a single-canvas workflow split into training/evaluation and prediction branches.

## Workflow Overview
- **Data Prep & Feature Engineering:** `File` → `Unique` → `Feature Constructor` (e.g., `BMI` calculation) → `Edit Domain` → `Select Columns` → `Impute`
- **Model Evaluation:** `Data Sampler` → `Linear Regression`, `Tree`, `Random Forest` → `Test and Score`
- **Prediction Branch:** `File` (prediction input) → `Predictions` → `Select Columns` → `Edit Domain` (renaming output to `Tahmin`) → `Save Data`

## Expected Local Deliverables (Not Committed)
- `2302009005_Akis.ows`
- `2302009005_Temiz_Veri.xlsx`
- `2302009005_Tahminler.xlsx` (20 rows)
- `2302009005_Rapor.pdf`
- `2302009005_Sunum.pptx`

## Notes
- Keep `.ows` in the same folder as the source Excel files locally so widget file paths resolve without broken links.
