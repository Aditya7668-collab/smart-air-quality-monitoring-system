# smart-air-quality-monitoring-system
A Machine Learning-based Air Quality Monitoring Dashboard built using **Python**, **Streamlit**, and **Scikit-learn**. The application predicts the Air Quality Index (AQI), provides analytics, generates reports, and offers health recommendations based on air pollution levels.

---

## 📌 Features

- 🔮 AQI Prediction using Machine Learning
- 📊 Interactive Dashboard
- 📈 Data Analytics with Plotly
- 📑 AQI Report Generation
- 💡 Health Advice Based on AQI
- 🌍 User-Friendly Streamlit Interface

---

## 🛠️ Technologies Used

- Python
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- Plotly
- Matplotlib
- Pickle

---

## 📁 Project Structure

```
SMARTAIRQUALITYMONITORING/
│
├── dashboard/
│   ├── app.py
│   ├── pages/
│   │   ├── prediction.py
│   │   ├── analytics.py
│   │   └── report.py
│
├── dataset/
│   └── delhi_ncr_aqi_dataset.csv
│
├── models/
│   ├── air_quality_model.pkl
│   └── scaler.pkl
│
├── notebooks/
│   ├── EDA.ipynb
│   └── Model_Training.ipynb
│
├── src/
│   └── aqi_calculator.py
│
├── requirements.txt
└── README.md
