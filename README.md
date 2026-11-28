# Spot vs Contract buying: was the good price a good deal?

My answer to the Iluma Alliance case study. In short: Spot buying pays off for durable materials (11–14% cheaper) but loses money on perishable raw materials, where storage and write-off turn a 15% discount into a 42% loss. Three oversized Spot orders, 72% of Spot spend, should be confirmed before drawing any overall verdict.

- `Iluma_Spot_vs_Contract_writeup.pdf`: the write-up (Tasks 1–2 on pages 1–2, AI note on page 3). Start here.
- `analysis.ipynb`: where every number comes from. Section 4 walks through one order by hand.
- `po_level_results.csv` and `data_quality_log.csv`: the result per order line and the 13 data issues found.
- The four `*_SAMPLE` files are the original inputs.

To reproduce, run all cells of the notebook in this folder (Python 3, pandas, numpy, matplotlib, openpyxl). The two assumptions I had to make, write-off rate and consumption model, are parameters in the second cell.
