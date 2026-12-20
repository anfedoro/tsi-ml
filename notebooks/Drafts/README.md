# Exploratory experiments

These notebooks document alternative ways to predict where the next NQ half-hour closes. Start with the [main workflow](../../README.md) to reproduce the report. [Notebook 14](../14_dct_fingerprint.ipynb) supplies the **main feature comparison** in sections 5 and 7.

## Transformer experiments in section 6

| Notebook | Question | Where to look |
|---|---|---|
| [03 - Attention on 119 movements](03_attention_draft.ipynb) | Can a four-layer encoder distinguish the outcomes from an assumed intraminute path? | Compare class counts with the probability distributions. |
| [07 - Numeric candle embeddings](07_candle_embeddings.ipynb) | Does adding volume to the gap, body and wicks help? | In "Validate and export", compare log loss with the confusion matrix. The price-only model chose Inside for 1,782 of 1,783 validation pairs despite a log loss of 0.9416. |
| [08 - Candle shape tokens](08_candle_shape_tokens.ipynb) | What changes when a discrete shape ID replaces the continuous inputs? | Compare the token model with the saved model from 07 on the same dates. |
| [09 - Attention settings](09_attention_settings.ipynb) | Do masking, depth, head count, normalization or dropout change the predictions? | Read the scores alongside the matrices for each configuration. |
| [17 - Event positions](17_event_transformer.ipynb) | Does the timing of events within the block or session help? | Compare the three seeds, the reversal check and the extra session coordinates. |

The same validation dates informed several choices, including the stopping epoch. A lower log loss can coexist with predictions concentrated in a single class. These runs did not establish a consistent advantage over the classical classifiers.

## Reproducing a run

Use the [project environment](../../README.md) and run [00 - Kaggle preparation](../00_data_preparation.ipynb) first. Open each notebook in its own directory.

- Notebook 03 explicitly selects Apple's MPS device. Its saved results include the probability diagnostics.
- Notebooks 07, 08 and 09 use the [shared candle encoder](../../nq_forecast/README.md). Running 07 replaces the local model_v1.pt checkpoint. To reproduce the reference comparison in 08 and 09, use the price-only checkpoint included in this repository.
- Notebook 17 builds its event flags from the prepared minute data. It runs independently of the candle checkpoint.
