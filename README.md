# House Price Prediction

A Flask web application that estimates residential property prices for Bangalore and Hyderabad using a trained Gradient Boosting machine-learning model.

## Features

- City and location dropdowns loaded from project JSON data
- Property area, BHK count, and resale status inputs
- Luxury amenity selection with a 19-point luxury score
- Estimated price returned in Indian rupees
- Top three model feature contributions displayed after prediction
- Bootstrap-based responsive interface

## Tech Stack

- Python
- Flask
- Scikit-learn
- Pandas
- NumPy
- HTML, CSS, Bootstrap, and JavaScript

## Model

The application loads `house_price_model.pickle` and uses `model_columns.json` to build the prediction input.

| Model | R² Score |
| --- | ---: |
| Linear Regression | 79.36% |
| Gradient Boosting | 84.64% |

The model predicts using area, BHK count, resale status, luxury score, location value, and a Hyderabad/Bangalore city indicator.

## Run Locally

```bash
git clone https://github.com/velagamanikanta9428-sudo/House-Price-Prediction.git
cd House-Price-Prediction
python -m pip install flask numpy scikit-learn
python server.py
```

Open `http://127.0.0.1:5000` in a browser.

The existing `requirements.txt` is an environment export and may contain platform-specific package references. The minimum application dependencies for the commands above are Flask, NumPy, and Scikit-learn.

## Project Structure

| File | Purpose |
| --- | --- |
| `server.py` | Flask routes, feature engineering, prediction, and feature importance |
| `templates/app.html` | Web interface and dynamic location controls |
| `house_price_model.pickle` | Trained Gradient Boosting model |
| `model_columns.json` | Ordered model input features |
| `location_stats.json` | Encoded location values |
| `locations_by_city.json` | Bangalore and Hyderabad location dropdown data |
| `houses.csv` | Source property dataset |
| `real_estate(final).ipynb` | Final data preparation and model training notebook |
| `real_estate.ipynb` | Earlier real-estate analysis notebook |
| `field_project.ipynb` | Field project notebook |

## API Routes

- `GET /` — renders the prediction form
- `GET /get_locations/<city>` — returns locations for the selected city
- `POST /predict` — calculates and renders the estimated property price


## Author 


Velaga Manikanta Sai

