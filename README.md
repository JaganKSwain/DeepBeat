# DeepBeat: ECG Arrhythmia Classification using a Hybrid CNN-LSTM
This repository contains the PyTorch implementation of a hybrid deep learning model (CNN-LSTM) to classify heartbeat signals into five distinct arrhythmia categories. The model is trained on the MIT-BIH Arrhythmia Dataset and is optimized for high recall on dangerous arrhythmia types, making it an effective proof-of-concept for an AI-powered clinical screening tool.

## 🚀 Project Overview
The goal of this project is to accurately classify individual heartbeats into the 5 AAMI (Association for the Advancement of Medical Instrumentation) classes. The core of this project is a hybrid architecture that leverages the strengths of both Convolutional Neural Networks (CNNs) and Recurrent Neural Networks (LSTMs).

## 🧠 CNNs (The Spatial Feature Extractor): 
The 1D convolutional layers are used to identify complex spatial patterns and local features within the heartbeat signal. This is how the model learns to "see" the distinct morphology of the P-wave, QRS complex, and T-wave.

## ⌛ LSTM (The Temporal Sequence Analyzer): 
A Bidirectional LSTM network is stacked on top of the CNN. It analyzes the sequence of features extracted by the CNN, allowing it to understand temporal dependencies and the rhythm context of the heartbeat.

## 📊 Performance & Results
The model's primary goal is high sensitivity (Recall) for the minority dangerous classes. The final evaluation on the unseen 21,892-sample test set demonstrates its effectiveness as a "safety-first" screening tool.

Overall Accuracy: 96%

Weighted F1-Score: 96%

High Recall on Critical Classes: The model successfully identifies 95% of 'Ventricular Ectopic' beats and 89% of 'Supraventricular Ectopic' beats.

Classification Report (Test Set)
|                              | precision | recall | f1-score | support |
|------------------------------|-----------|--------|----------|---------|
| Normal Beat (N)              | 1.00      | 0.95   | 0.97     | 18118   |
| Supraventricular Ectopic (S) | 0.46      | 0.89   | 0.61     | 556     |
| Ventricular Ectopic (V)      | 0.94      | 0.95   | 0.94     | 1448    |
| Fusion Beat (F)              | 0.47      | 0.95   | 0.63     | 162     |
| Unknown Beat (Q)             | 0.97      | 0.99   | 0.98     | 1608    |
|                              |           |        |          |         |
| accuracy                     |           |        | 0.96     | 21892   |
| macro avg                    | 0.77      | 0.95   | 0.83     | 21892   |
| weighted avg                 | 0.97      | 0.96   | 0.96     | 21892   |
