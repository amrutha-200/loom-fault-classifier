# Loom Fault Classifier from Vibration Data

## Project Overview
This project focuses on identifying different loom operating conditions using vibration data. It audits and cleans the available WAV recordings, extracts 17 time-domain and frequency-domain features, and uses a Random Forest classifier to distinguish four conditions: `normal`, `bearing_wear`, `belt_slip`, and `misalignment`.

A total of 201 cleaned and labelled recordings were used for feature extraction and model evaluation. The actual sampling rate of each recording was obtained from its WAV file header.

## Project Files
- `loom_vibration_starter.ipynb` – Contains data auditing, cleaning, exploratory plots, feature extraction, and model evaluation.
- `features.csv` – Extracted feature dataset containing 201 rows and 19 columns.
- `cleaning_log.md` – Documents the data cleaning rules and decisions.

## How to Run
1. Open `loom_vibration_starter.ipynb` using Google Colab or Jupyter Notebook.
2. Place the original dataset files (`loom_recordings_sep2026.csv` and the `wav/` folder) in the working directory.
3. Run all notebook cells in order using **Runtime → Restart and run all** in Google Colab.

*Note: The original dataset files must be available separately before running the notebook.*

## Model Performance
Two validation methods were used to evaluate the Random Forest classifier:

- **Stratified 5-Fold Cross-Validation**
  - Accuracy: **95.52%**
  - Macro F1-score: **0.94**
- **80/20 Stratified Hold-Out Split**
  - Accuracy: **95.12%**
  - Macro F1-score: **0.94**

The model performed well in identifying misalignment and belt slip. Bearing wear was comparatively more difficult to identify, with recall values of **0.81** in cross-validation and **0.67** in the hold-out evaluation.

## Future Improvements
- Experiment with `class_weight="balanced"` or resampling techniques to improve bearing wear detection.
- Explore additional time-frequency features, such as envelope spectrum and kurtosis-based features.
- Improve the separation between early bearing wear and normal vibration.
- Evaluate the model using additional recordings from different looms.
