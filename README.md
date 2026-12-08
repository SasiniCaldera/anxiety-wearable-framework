# Anxiety Detection from Consumer-Wearable Data
A personalised, label-free, explainable framework that detects anxiety-linked
days as deviations from an individual's own physiological baseline. For each
person, an LSTM autoencoder is trained on their normal days; days that are
reconstructed poorly are flagged as anomalies, and SHAP explains which
physiological signal drove each flag.

## Data
This project uses the **LifeSnaps** dataset (Fitbit, 71 participants)

## Features (9 daily signals)
Resting heart rate, HRV (RMSSD), sleep duration, step count, breathing rate,
sleep efficiency, nightly skin temperature, skin-temperature variation, and
blood-oxygen saturation (SpO2).

## Requirements
Python with: pandas, numpy, scikit-learn, tensorflow/keras, shap, matplotlib.

## How to run
1. Download LifeSnaps and set the dataset path in the first cell of each notebook.
2. Run the notebooks.

## Note
This is a research prototype and a decision-support / screening tool — not a
diagnostic one. It is intended to support, not replace, clinical assessment.
