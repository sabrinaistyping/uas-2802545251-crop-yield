# Crop Yield Analysis and Crop Recommendation (India, District Level)

**Name:** Sabrina Eliana Putri
**NIM:** 2802545251
**Class:** LA18
**Course:** Enterprise Analytics (ISYS6933003)

## Case Summary

State-level agricultural planners in India must decide which crops to prioritise for each growing season. This project uses 52 years (1966–2017) of district-level data on weather, soil and agricultural inputs to describe historical yield patterns, predict crop yield with a Random Forest model, and rank the top three crops for each state and season by predicted yield. The Random Forest model reaches an MAE of 502.85 kg/ha and an R² of 0.76 on 2013–2017 data, about 52% less error than a simple baseline.

## Dataset

- **Source:** https://github.com/sid09008mane/crop-yield (file: `crop_yield_dataset_with_provenance.csv`), assembled from the ICRISAT District Level Database, NASA POWER and FAOSTAT.
- **License:** The source repository is released under the MIT License. The underlying ICRISAT data is licensed CC BY 4.0; NASA POWER and FAOSTAT are open data. Attribution to the original sources is retained.
- **Size:** 198,369 rows × 20 columns, 309 districts, 20 states, 21 crops, 1966–2017.

## Key Questions

1. **Descriptive:** Which crops and states have the highest average yield, and how has yield changed over time?
2. **Predictive:** How accurately can crop yield be predicted from weather, soil and input variables, and does the model beat a simple baseline?
3. **Prescriptive:** Which three crops should be prioritised in each state and season?

## Dashboard

- **Public Power BI link (no login needed):** https://app.powerbi.com/view?r=eyJrIjoiYzNkNDkyOGMtMzA2Ni00YTA0LWE5OTQtYWRhM2YxMGE3MmI4IiwidCI6IjM0ODViOTYzLTgyYmEtNGE2Zi04MTBmLWI1Y2MyMjZmZjg5OCIsImMiOjEwfQ%3D%3D
- **Power BI file:** `dashboard/Crop Yield Analysis Dashboard.pbix`
- **Screenshots:** `dashboard/screenshots/`

## Repository Structure

```
uas-2802545251-crop-yield/
├── README.md
├── requirements.txt
├── report/          Final report
├── notebook/        2802545251_analysis.ipynb
├── dashboard/       Power BI file and screenshots
├── data/
│   ├── raw/         crop_yield_dataset_with_provenance.csv
│   └── processed/   Cleaned data and model outputs used by the dashboard
└── pipeline/        data_pipeline.png
```

## How to Run the Notebook

**Locally (Jupyter):**

1. Clone this repository.
2. Install the libraries: `pip install -r requirements.txt`
3. Open `notebook/2802545251_analysis.ipynb` from inside the `notebook/` folder.
4. Run **Kernel → Restart & Run All**. The notebook reads `../data/raw/` and saves its outputs to `../data/processed/`.

**Google Colab:**

1. Upload the notebook to Colab.
2. Upload `crop_yield_dataset_with_provenance.csv` to the Colab file panel and wait until the upload has finished.
3. Run **Runtime → Restart session and run all**. `df.shape` should show `(198369, 20)`.

## Use of AI Tools

Claude (Anthropic) was used to explain the code for presentation preparation, debug a missing prediction cell, suggest additional analysis code (trend chart, feature importance, recommendation uplift, preprocessing summary), redraw the pipeline diagram and guide the Power BI data refresh. All suggestions were reviewed and applied manually, and all results come from running the notebook. Details and example prompts are in Appendix A of the report.
