# Using the NQ half-hour forecast

This experimental model belongs to the [section 6 experiments](../notebooks/Drafts/README.md). The main comparison uses the [classical classifiers](../notebooks/14_dct_fingerprint.ipynb).

Copy the entire `nq_forecast` directory, including `model_v1.pt`, into the Big Data project. Put its parent directory on the Python import path. In a distributed job ship the package and weights to each Python worker. The inference dependencies are NumPy, pandas and PyTorch. The coursework environment is specified by `pyproject.toml` and `uv.lock`. Prediction runs on CPU.

Load once per worker and call after a complete block closes.

```python
from nq_forecast import load_model, predict_block

model = load_model()
forecast = predict_block(model, minute_bars)
print(forecast["forecast_start"], forecast["probabilities"])
```

`minute_bars` is a pandas DataFrame containing exactly 30 consecutive completed NQ futures minutes in ascending order. Supply timezone-aware **opening** timestamps in `bar_open_time` and numeric `open`, `high`, `low`, `close`, `volume` columns. Prices are NQ index points and volume is minute contract volume. For close-stamped sources subtract one minute first. Validate the timestamp and futures contract/roll conventions of each new source. Align blocks to 09:30 New York local time. The last input block eligible for a forecast starts at 15:00. The fixed weekday clock filter used in training does not implement exchange holidays or early closes. The caller must verify the scheduled next block is available.

The result contains the next block's start and exclusive end, the current high and low, the three probabilities and the most probable label. When the next block has closed, score its last close against these stored boundaries. Equality with either boundary counts as inside. At inference there is no need for future bars or another model-fitting step.

Training, feature comparison, model selection and a historical replay are in [notebook 07](../notebooks/Drafts/07_candle_embeddings.ipynb). To rebuild, execute that notebook from `notebooks/Drafts` with the prepared Kaggle CSV at the repository root. Re-execution replaces the checkpoint. The module implements feature extraction for both training and inference. The checkpoint stores the selected feature variant, class order, weights and training-set scales. The date split is for development validation. Performance on a genuinely later feed is unmeasured.
