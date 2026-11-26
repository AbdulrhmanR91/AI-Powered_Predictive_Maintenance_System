# AI-Powered Predictive Maintenance System

A machine-learning web application that predicts potential machine failures and estimates the probabilities of different failure types from operational parameters.

## Project Overview

This project explores how predictive maintenance can help identify potential equipment failures before they happen. It was developed as the practical part of a team project during the **Nokia Summer Internship Program 2024**.

The application uses a trained **Random Forest classifier** and a **Flask** web interface. Users enter machine operating parameters and receive a predicted failure class together with the model's class probabilities.

## Features

- Predicts the most likely failure class from machine operating parameters.
- Displays the predicted class probability and probabilities for all supported classes.
- Provides a browser-based interface for entering machine data.
- Applies the same feature preparation, encoding, and scaling steps used by the trained model.

## Model Inputs

The web form accepts the following inputs:

| Input | Description |
|---|---|
| Type | Machine product type (H, L, or M) |
| Air temperature (°C) | Air temperature |
| Process temperature (°C) | Process temperature |
| Rotational speed (rpm) | Machine rotational speed |
| Torque (Nm) | Operating torque |
| Tool wear (min) | Tool wear time |

The application derives the temperature difference from process temperature and air temperature before passing the features to the model.

## Predicted Failure Classes

The classifier predicts one of the following classes:

- No Failure
- Heat Dissipation Failure
- Power Failure
- Overstrain Failure
- Tool Wear Failure
- Random Failures

The displayed probabilities are the model's predicted class probabilities; they should not be interpreted as guaranteed real-world failure risks.

## Technologies

- Python
- Flask
- Scikit-learn
- Random Forest
- Pandas and NumPy
- Joblib
- HTML, CSS, and JavaScript
- Jupyter Notebook

## Repository Structure

```text
.
├── app.py
├── Machine Failure Prediction.ipynb
├── predictive_maintenance.csv
├── best_random_forest_model_fast.pkl
├── scaler_fast.pkl
├── label_encoder_fast.pkl
├── requirements.txt
├── templates/
│   └── index.html
└── static/
    └── style.css
```

## Dataset

The project uses the public [AI4I 2020 Predictive Maintenance Dataset](https://www.kaggle.com/datasets/shivamb/machine-predictive-maintenance-classification), available through Kaggle.

The dataset contains 10,000 records with machine operating measurements and failure labels.

**Important scope note:** This is a learning and internship project using a public industrial predictive-maintenance dataset. The model was not trained or validated on Nokia production data, live 5G network telemetry, or actual telecom hardware failure records. The project demonstrates a predictive-maintenance approach; it is not a deployed Nokia network fault-management or automatic self-healing system.

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/AbdulrhmanR91/AI-Powered_Predictive_Maintenance_System.git
cd AI-Powered_Predictive_Maintenance_System
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the Flask application

```bash
python app.py
```

Open the local address shown in the terminal (typically http://127.0.0.1:5000) in your browser.

## Video Demonstration

[Watch the project demonstration](https://youtu.be/iROTd2o-44s)

## My Contribution

As part of a multidisciplinary internship team, I focused on the practical implementation:

- Explored and selected a public predictive-maintenance dataset.
- Developed and evaluated a machine-learning model for failure-type prediction.
- Built the Flask web application and its user interface.
- Integrated the trained model into the application so users can submit machine parameters and view predictions.

## License

This project is licensed under the MIT License. See the repository's license information for details.
