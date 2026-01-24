# AI-Based Intrusion Detection for IoT/IIoT Networks

This project presents a comprehensive machine learning pipeline for detecting and classifying cyber attacks in IoT and IIoT environments using the Edge-IIoTset dataset.

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Results](#results)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Future Work](#future-work)

## Project Overview

The goal of this project is to design, train, and evaluate a multi-class classification model capable of accurately differentiating normal network traffic from five major categories of cyber attacks: DoS/DDoS, Information Gathering, Injection, Man-in-the-Middle (MITM), and Malware. Three supervised machine learning models are compared: Decision Tree, Random Forest, and XGBoost.

## Dataset

This project utilizes the **Edge-IIoTset**, a modern and realistic cybersecurity dataset generated from a physical IoT/IIoT testbed. The specific file used is `ML-EdgeIIoT-dataset.csv`, which contains 157,800 instances and 63 initial features.

## Methodology

1.  **Data Preprocessing:** The raw data was cleaned by removing high-cardinality and irrelevant features. The 15 original attack types were consolidated into 5 broader categories. Categorical features were converted into a numeric format using one-hot encoding.
2.  **Model Training:** The processed data was split into an 80% training set and a 20% testing set.
3.  **Model Evaluation:** Three models (Decision Tree, Random Forest, XGBoost) were trained and evaluated using metrics such as Accuracy, Precision, Recall, and F1-Score.

## Results

The XGBoost classifier was identified as the most effective model, achieving the highest overall performance.

| Model | Overall Accuracy |
| :--- | :--- |
| Decision Tree | 96.45% |
| Random Forest | 96.69% |
| **XGBoost** | **97.08%** |

A key finding was the consistent confusion between 'Injection' and 'Malware' attacks across all models, suggesting overlapping network signatures.

## Repository Structure

```
├── data/                 # Contains the dataset
├── notebooks/            # Jupyter Notebook with all analysis
├── README.md             # This file
└── requirements.txt      # Python dependencies
```

## Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

1.  Clone the repository:
    ```sh
    git clone https://github.com/uChamika52/Edge-IIoT-Intrusion-Detection.git
    cd Edge-IIoT-Intrusion-Detection
    ```
2.  Create and activate a virtual environment (recommended):
    ```sh
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```
3.  Install the required dependencies:
    ```sh
    pip install -r requirements.txt
    ```

### Usage

All the analysis and model training can be found in the Jupyter Notebook.
1.  Navigate to the `/notebooks` directory.
2.  Launch Jupyter: `jupyter notebook`
3.  Open `Data_Preprocessing_and_Model_Training.ipynb` and run the cells sequentially.

## Future Work

- **Automated Mitigation System:** Design a framework to automatically trigger defensive actions (e.g., firewall rules) based on the model's predictions.
- **Zero-Day Threat Detection:** Implement an unsupervised learning model, such as an Autoencoder, trained only on 'Normal' traffic to detect novel and unknown anomalies.
