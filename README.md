# What Sets the Price of an Airbnb in San Francisco?
CMPE 255 Data Mining, course project

## Files
| File | What it is |
|---|---|
| `airbnb_sf_price_analysis.ipynb` | The full analysis (cleaning, EDA, 10 research questions, feature selection, models), with outputs saved |
| `report/Airbnb_SF_Price_Report.docx` / `.pdf` | Final report: 7-page main body plus appendix |
| `data/listings.csv.gz` | Inside Airbnb San Francisco listings, snapshot 14 Sep 2026 |
| `data/reviews.csv` | Inside Airbnb San Francisco reviews summary (listing id + date), same snapshot |
| `figures/` | All charts produced by the notebook |
| `model_comparison.csv` | Model results table written by the notebook |

## Data source
Inside Airbnb, San Francisco, California: https://insideairbnb.com/get-the-data/
- listings: https://data.insideairbnb.com/united-states/ca/san-francisco/2026-09-14/data/listings.csv.gz
- reviews: https://data.insideairbnb.com/united-states/ca/san-francisco/2026-09-14/data/reviews.csv

Inside Airbnb replaces old snapshots over time. If these links stop working, use the copies in `data/`.

## How to run

### Google Colab
Either:
- **Read the data from the web:** set the first code cell to
  `DATA_PATH = "https://data.insideairbnb.com/united-states/ca/san-francisco/2026-09-14/data/listings.csv.gz"`
  The reviews path is built from it automatically. Or:
- **Upload the files:** click the folder icon, then the upload icon, and upload both `listings.csv.gz` and `reviews.csv`. Then set
  `DATA_PATH = "listings.csv.gz"`

Then choose **Runtime → Run all**.

### Local Jupyter
```
pip install "pandas>=2.0" numpy matplotlib "seaborn>=0.13" scipy "scikit-learn>=1.2" jupyter
jupyter notebook airbnb_sf_price_analysis.ipynb
```
Keep the folder layout above and use **Kernel → Restart & Run All**. A full run takes about a minute.

`reviews.csv` must be in the same folder as `listings.csv.gz` (the notebook swaps the file name in `DATA_PATH`).

Tested with Python 3.13, pandas 3.0.5, NumPy 2.5.3, matplotlib 3.11.2, seaborn 0.13.2, SciPy 1.18.1 and scikit-learn 1.9.1. Random seeds are fixed (`random_state=42`), so a re-run gives the same numbers. On older pandas versions, a few tables may label text columns `object` instead of `str`.

Apriori and the ARIMA-style model are written in the notebook itself with pandas and scikit-learn, so no extra packages (mlxtend, statsmodels, nltk) are needed.

## Notebook outline
1. Introduction
2. Data loading and overview
3. Cleaning and preparation
4. Exploratory analysis
5. Research questions: RQ1-RQ5 (t-test / ANOVA / chi-square), 5.6 hotel-room check, RQ7 association rules (Apriori), RQ8 clustering (k-means + hierarchical), RQ9 text mining (TF-IDF), RQ10 time series (merge with reviews, seasonality, ARIMA-style forecast)
6. Feature selection (correlation, F-test, mutual information, Lasso, RFE, PCA) and models (linear regression pipeline + random forest); RQ6 feature importance
7. Conclusions, stakeholders, limitations, future work
8. References
