# AutoValue AI — SUV Price Prediction Web App

## Folder Structure
```
autovalue_ai/
├── app.py                          ← Flask backend (main file)
├── requirements.txt                ← Python dependencies
├── models/
│   ├── xgboost_car_price_model.pkl ← Trained XGBoost model
│   ├── scaler.pkl                  ← StandardScaler (kept for reference)
│   └── feature_columns.json        ← Feature order used during training
└── templates/
    └── index.html                  ← Frontend (your landing page)
```

## Run Locally

### Step 1 — Install dependencies
```bash
pip install -r requirements.txt
```

### Step 2 — Start Flask server
```bash
python app.py
```

### Step 3 — Open browser
```
http://localhost:5000
```

## How Prediction Works
1. User fills Brand, Year, KM, Fuel, Transmission, Owner in the form
2. JavaScript sends POST request to `/predict` with JSON data
3. Flask builds the 28-feature vector (same pipeline as Colab training)
4. XGBoost predicts log(price) → expm1() converts back to ₹
5. Result + low/high range returned as JSON → displayed on page

## Deploy to Render (Free Cloud Hosting)
1. Push this folder to GitHub
2. Go to render.com → New Web Service → connect your repo
3. Build command: `pip install -r requirements.txt`
4. Start command: `gunicorn app:app`
5. Done — live URL in 2 minutes

## Notes
- Model trained on 273 Hyderabad SUV listings
- XGBoost Test R² = 0.85 | MAE = ₹1.41 Lakhs
- All 28 features auto-computed from 6 user inputs (brand, year, km, fuel, trans, owner)
