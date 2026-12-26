# House Price Prediction

A beginner-friendly Flask web application that estimates residential property prices in **Bangalore** and **Hyderabad** using a trained machine-learning model.

## What the application does

1. The user selects a city and location.
2. The user enters the built-up area, number of bedrooms, and resale status.
3. The user optionally selects available amenities.
4. Flask converts the inputs into the model's required feature format.
5. A Gradient Boosting model predicts the estimated market price.
6. The interface shows the result and the top three model features that influenced it.

## Features

- City and location dropdowns
- Area, BHK, and resale-property inputs
- 19 optional amenity selections
- Luxury score calculated from 0 to 19
- Indian currency formatting
- Top-three feature contribution summary
- Responsive Bootstrap interface

## How it works

| Step | Input or process | Output |
| --- | --- | --- |
| 1 | City and location | Location target value and city indicator |
| 2 | Area and bedrooms | Core property size features |
| 3 | Resale status | Whether the property is new or previously owned |
| 4 | Selected amenities | Luxury score from 0 to 19 |
| 5 | Ordered feature vector | A property price estimate |

The model receives these features in a fixed order:

| Feature | Meaning |
| --- | --- |
| `Area` | Built-up area in square feet |
| `No. of Bedrooms` | Number of bedrooms (BHK) |
| `Resale` | `1` for resale property; `0` for a new property |
| `Luxury_Score` | Number of selected amenities |
| `Loc_Value` | Target-encoded average value for the location |
| `City_Hyderabad` | `1` for Hyderabad; `0` for Bangalore |

## Model results

| Model | R² score |
| --- | ---: |
| Linear Regression | 79.36% |
| Gradient Boosting | 84.64% |

The trained Gradient Boosting model is used by the web application because it achieved the better score.

## Project structure

```text
House-Price-Prediction/
├── server.py                 # Flask routes and prediction logic
├── templates/
│   └── app.html              # Web form and result interface
├── data/
│   └── houses.csv            # Source property dataset
├── model/
│   ├── house_price_model.pickle
│   ├── model_columns.json
│   ├── location_stats.json
│   └── locations_by_city.json
├── notebooks/
│   ├── real_estate(final).ipynb
│   ├── real_estate.ipynb
│   └── field_project.ipynb
├── requirements.txt
└── README.md
```

## Application routes

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/` | Shows the property form |
| `GET` | `/get_locations/<city>` | Returns locations for the selected city |
| `POST` | `/predict` | Predicts the property price |

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/velagamanikanta9428-sudo/House-Price-Prediction.git
cd House-Price-Prediction
```

### 2. Create a virtual environment

**Windows**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS or Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies and start Flask

```bash
python -m pip install -r requirements.txt
python server.py
```

Open `http://127.0.0.1:5000` in a browser.

## Notebook guide

- `notebooks/real_estate(final).ipynb` - final cleaning, feature engineering, model comparison, and artifact creation.
- `notebooks/real_estate.ipynb` - earlier exploratory analysis and development work.
- `notebooks/field_project.ipynb` - additional project analysis.

## Data and model artifacts

- `data/houses.csv` contains the source property records.
- `model/house_price_model.pickle` contains the trained Gradient Boosting model.
- `model/model_columns.json` defines the exact prediction input order.
- `model/location_stats.json` contains the target-encoded value for each location.
- `model/locations_by_city.json` supplies the city/location dropdown options.

## Author

Velaga Manikanta Sai
