# DS471 SMS Spam Detection

The executed notebook extends the team's Stages 1–3 with model training, validation-only model and threshold selection, and held-out comparison. The three estimators are logistic regression, random forest and a TensorFlow/Keras neural network.

## Reproduce

1. Open `DS471_SMS_Spam_Detection_Complete.ipynb` in Colab and run all cells. The official UCI archive is downloaded automatically unless the official archive is in the current working directory as `uci_sms.zip`.
2. For a local run, use Python 3.12 and the dependencies in `requirements.txt`. TensorFlow CPU is sufficient.
3. Inspect `sms_results/tuning_results.csv`, `frozen_choices.json`, and `test_metrics.csv`. Predictions and all three report figures are included. `environment.json` records the execution environment.

## Dataset attribution

Almeida, T., & Hidalgo, J. (2011). *SMS Spam Collection* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CC84. The UCI distribution is licensed CC BY 4.0. The notebook records the original pandas parser and its resulting counts.
