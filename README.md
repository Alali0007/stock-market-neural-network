📈 Stock Market Direction Prediction with Neural Networks
🔹 Project Overview

This project builds a neural network model to predict whether Apple (AAPL) stock will rise by more than 0.2% on the following trading day using historical market data and technical indicators.

The objective was not to “guarantee” market prediction, but to design a realistic, properly validated machine learning pipeline for financial time-series classification.

🔹 Data Source

Yahoo Finance (via yfinance)

Daily AAPL price data (2015 – Present)

🔹 Feature Engineering

The following technical indicators were engineered:

Close Price

5-Day Moving Average (MA_5)

10-Day Moving Average (MA_10)

1-Day Return

5-Day Volatility (rolling standard deviation of returns)

5-Day Momentum

Trading Volume

A threshold-based target was defined:

Target = 1 if tomorrow’s return > 0.2%, else 0

This approach reduces noise from small market fluctuations.

🔹 Methodology

Time-based 80/20 train-test split (no data leakage)

Feature scaling using StandardScaler

Feedforward Neural Network (Keras / TensorFlow)

Binary cross-entropy loss

Adam optimizer

Evaluation using accuracy, confusion matrix, and classification report

🔹 Model Architecture

Input Layer: 7 features
Hidden Layer 1: 32 neurons (ReLU)
Hidden Layer 2: 16 neurons (ReLU)
Output Layer: 1 neuron (Sigmoid)

Total parameters: 801

🔹 Results

Test Accuracy: 53.1%

Confusion Matrix:

Strong performance identifying low-return days

Lower recall for high-return days

Demonstrates the difficulty of financial forecasting

While accuracy appears modest, even small predictive edges (above 50%) can be meaningful in financial contexts when combined with risk management strategies.

🔹 Key Learnings

Financial markets are highly noisy and difficult to predict

Proper time-based validation is critical

Feature engineering significantly impacts model performance

Threshold-based targets can reduce classification noise

Honest evaluation is more valuable than inflated metrics

🔹 Technologies Used

Python

Pandas

NumPy

Scikit-learn

TensorFlow / Keras

yfinance

Matplotlib

🔹 Future Improvements

Implement LSTM sequence models

Walk-forward validation

Backtesting strategy integration

Feature expansion using technical indicators (RSI, MACD)

How To Run
pip install -r requirements.txt

Open the notebook in /notebooks/ and run all cells.

Author

Princewill Efanga
MSc Data Science