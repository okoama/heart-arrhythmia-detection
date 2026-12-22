# Heart Arrhythmia Detection from ECG Signals
Train a 1D CNN to classify individual heartbeats, and evaluate it on patients the model has never seen.

## Stack
Python

wfdb

SciPy

PyTorch

scikit-learn

## Data
MIT-BIH Arrhythmia on PhysioNet: 48 half-hour ECG recording from 47 patients, with every beat annotated by cardiologists

## Comparison
|Run|Weights|Dropout|Macro F1|V recall|V precision|S recall|S precision|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|RF baseline|balanced|n/a|0.27|0.59|0.3|0.03|0.03|
|CNN v1|full|no|0.25|0.87|0.31|0.32|0.04|