# Rainfall Analysis and Planting Advisory

## Project Summary

A farmer-support NGO sends SMS planting advice to five Kenyan counties (Nairobi, Nakuru, Kisumu, Mombasa and Machakos). This project cleans a hand-typed Machakos rainfall record, analyses monthly rainfall with NumPy (annual totals, monthly averages, wettest months, dry months and best two-month planting windows) and writes the results to `rainfall_summary.csv`.

## How to Run the Notebook

1. Clone the repository: `git clone https://github.com/JacklineMacharia/plp-da-a2-rainfall-advisory.git`
2. Install the dependencies: `pip install -r requirements.txt` (plus `jupyter` to open the notebook).
3. Open `rainfall_analysis.ipynb`, choose **Kernel > Restart & Run All**, and the notebook will regenerate `rainfall_summary.csv`.

## Planting Advisory

- Nairobi, Nakuru, Kisumu and Mombasa should plant at the start of the April-May rains, which are the wettest two-month window in all four counties.
- Machakos should plant for the November-December short rains and use drought-tolerant crops, since it has six dry months (below 50 mm).
- Two Machakos readings (April and September) were invalid and estimated, so Machakos totals and dry-month counts should be treated with caution until the station confirms them.

## Files

- `rainfall_analysis.ipynb`: cleaning, NumPy analysis, advisory and data-quality notes
- `rainfall_summary.csv`: one row per county
- `requirements.txt`: Python dependencies
