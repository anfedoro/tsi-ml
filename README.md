# NQ half-hour classification

After a complete 30-minute block, will the next block close above its high, below its low or inside the range? Equality counts as inside. The main question is whether minute closes help once the current block's geometry is known.

## Reproduce the analysis

1. Download [TGT Analytics' NQ Futures dataset](https://www.kaggle.com/datasets/tgtanalytics/nq-futures-1min-bar-2022-2025). Extract `Dataset_NQ_1min_2022_2025.csv` into the directory containing this README, `pyproject.toml` and `uv.lock`. Keep the original file unchanged.
2. With uv installed, run the following commands in this directory. The working environment uses Python 3.13.

```sh
uv sync --locked --python 3.13
uv run --locked jupyter lab
```

3. Open each notebook from its own directory in JupyterLab. Select the project Python kernel and use **Restart Kernel and Run All Cells**. Paths in the notebooks are relative to their own directories. Run the notebooks in the order below.

| Notebook | What to check |
|---|---|
| [00 - Prepare](notebooks/00_data_preparation.ipynb) | Check the source hash and 1,048,575 records. Write or replace the derived file `nq22-25_kaggle_1min_ny_wallclock.csv` next to the original. |
| [01 - Explore](notebooks/01_preliminary_analysis.ipynb) | Verify 9,752 complete blocks, 8,983 adjacent pairs, the three-class prior, unusual ranges and a worked example. The six-class appendix is separate. |
| [11 - Test the assumed path](notebooks/11_classical_models.ipynb) | Compare block geometry with and without the 119 assumed movements. Inspect the confusion matrices. |
| [14 - Compare inputs](notebooks/14_dct_fingerprint.ipynb) | Compare four fixed classifiers across Geometry, + Closes and + DCT 4. Other cutoffs and LightGBM are exploratory. Read the paired session intervals. |
| [12b - Tune](notebooks/12b_relative_close_dct_tuning.ipynb) | Compare fixed, grid and Optuna settings on the two extended feature sets. Full execution runs 216 fits. |

Each model notebook reads the output of 00 directly.

The expected raw SHA-256 is `1577e60a7feab411e49da7a56c7052a64738cd1757cfd60aa11fd783ff43b60b`. If it differs, check the dataset version before comparing results. The notebooks assume New York minute-close timestamps and select weekday bars starting at 09:30 through 15:59. They do not use an exchange holiday calendar.

## Exploratory experiments

The [experiment archive](notebooks/Drafts/README.md) contains the five Transformer studies cited in section 6. The shared candle encoder and its checkpoint are used only for the exploratory comparisons. You can read the saved results without retraining.

## Check the results

The date split uses seed 42. There are 7,200 training and 1,783 validation pairs on 611 and 153 dates. The constant class benchmark scores 0.2301 macro F1 and 0.5272 accuracy. The fixed tree using geometry and four DCT terms scores 0.4151 macro F1. The same dates were inspected repeatedly. This is a development comparison, with no independent future-period test.
