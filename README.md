# 🚕 NYC Taxi Trips — Exploratory Data Analysis

![python](https://img.shields.io/badge/python-3.14-blue)
![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458)
![seaborn](https://img.shields.io/badge/seaborn-visualization-4C72B0)

Exploratory analysis of ~6,400 real New York City yellow & green taxi trips (March 2019) to understand **when** people ride, **what drives the price**, **who tips**, and **where the money is made**.

👉 **[Open the full notebook with all charts](eda.ipynb)**

## ❓ Business questions

1. ⏰ When are taxis busiest (hour, day)?
2. 💵 What drives the fare?
3. 💳 Who tips, and how much?
4. 🗺️ Which areas generate the most revenue?
5. 🚦 When is traffic slowest?

## 🧹 Data cleaning

- Removed impossible trips: zero distance or fare, duration under 1 min or over 3 h, speed above 80 mph
- Dropped rows missing the payment type or pickup borough
- Engineered features: **trip duration, hour, day of week, speed (mph), tip %**

## 📌 Key insights

- **Demand** follows a daily rhythm: quiet at night, with peaks in the evening.
- **Fare is driven by distance**: a near-linear relationship (strong positive correlation). The number of passengers has almost no effect.
- **Tipping:** card payers tip around 20% of the fare. Cash tips appear as 0 because the meter doesn't record them, a **data artifact** rather than real behavior.
- **Revenue** is heavily concentrated in **Manhattan**.
- **Traffic:** median speed drops sharply during busy daytime hours and is highest in the early morning.

*(Exact figures are computed in the last cell of the notebook.)*

## 🛠️ Tech stack

Python · pandas · NumPy · matplotlib · seaborn · Jupyter

## 🚀 Run it

```bash
git clone https://github.com/TheRealBoubaker/nyc-taxi-eda.git
cd nyc-taxi-eda
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Then open `eda.ipynb` in VS Code or Jupyter and click **Run All**.

## 👤 Author

**Anis Boubaker**: [GitHub](https://github.com/TheRealBoubaker)