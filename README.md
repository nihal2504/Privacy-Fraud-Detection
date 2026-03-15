# Privacy-Preserving Credit Card Fraud Detection

A Deep Learning system built with **PyTorch** and **Opacus** (by Meta) that utilizes **Differential Privacy** to detect fraudulent transactions while protecting user anonymity.

## The Challenge
Standard machine learning models can "memorize" sensitive training data. In fintech, this is a major privacy risk. This project implements **$\epsilon$-Differential Privacy** to ensure no single transaction can be traced back to a specific individual.

## Tech Stack
* **Framework:** PyTorch
* **Privacy Library:** Opacus (Differential Privacy)
* **Dataset:** Kaggle Credit Card Fraud Detection
* **Analysis:** Scikit-learn, Seaborn

## Results
* **Accuracy:** [Insert your accuracy here, e.g., 99.1%]
* **Privacy Budget ($\epsilon$):** [Insert your epsilon here, e.g., 4.5]
* **Security:** Successfully defended against membership inference by adding Gaussian noise to gradients.

## Why this matters for IIT / Deloitte
This project demonstrates the ability to balance **Model Utility** (catching fraud) with **Data Ethics** (protecting privacy), a core requirement for modern Financial Crime Investigators and Advanced Data Scientists.
