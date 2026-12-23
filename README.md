# Video game sales: PS3 by genre

Which genres sold best on the PlayStation 3? Built from a dataset of 64,016 video game records (1980-2024) with Python (Pandas) and Power BI.

![PS3 sales by genre](chart.png)

## Key insights

- **Action** leads on PS3 with 191.66 million units, just ahead of **Shooter** (189.53 million) and **Sports** (153.41 million).
- The best-selling record in the dataset is Grand Theft Auto V on PS3, with 20.32 million units.

## What the notebook does

1. Converts the date columns from text to real dates.
2. Selects PS3 games and sums total sales by genre.
3. Exports the result to Excel and draws the chart.

## Limits of the data

Only 18,922 of the 64,016 records have a total sales figure. The rest are empty and are not counted in the totals.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook index.ipynb
```

## Power BI

`Data/Data.pbix` is the Power BI version of the report. After re-running the notebook, open it in Power BI Desktop, point it to the exported Excel file if asked, and press **Refresh**.
