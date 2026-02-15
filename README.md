"# Aircraft-Vibration-XAI" 

## Features

- Random Forest classification model for risk prediction
- SHAP for global model explanation
- LIME for local prediction explanation
- Sensor-based risk analysis
- Model saving using Joblib
- End-to-end ML pipeline implementation

---

## Dataset

The dataset contains aircraft engine sensor readings:

- vibration_x
- vibration_y
- vibration_z
- temperature
- rpm
- pressure
- risk (0 = Safe, 1 = Risk)

Each row represents a snapshot of aircraft engine condition.

---

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- SHAP
- LIME
- Joblib
- Jupyter Notebook

---

## How to Run

### Clone the Repository

```bash
git clone https://github.com/DileepkumarGorle/Aircraft-Vibration-XAI
cd Aircraft-Vibration-XAI

### Create Virtual Environment
python -m venv venv
venv\Scripts\activate

### Install Requirements
pip install -r requirements.txt

### Run Jupyter Notebook
jupyter notebook

### Open and Execute
notebooks/aircraft_vibration_analysis.ipynb

### Model Saving
model/vibration_model.pkl

### It can be loaded using:
import joblib
model = joblib.load("model/vibration_model.pkl")

### Project Workflow
Sensor Data
→ Data Cleaning (Pandas)
→ Exploratory Data Analysis
→ Train-Test Split
→ Random Forest Model
→ Risk Prediction
→ SHAP (Global Explanation)
→ LIME (Local Explanation)

### Future Improvements
Time-series modeling (LSTM)
Real-time sensor streaming
Deployment as web application
Integration with aircraft maintenance systems

### Author

Gorle DileepKumar
Aspiring Machine Learning Engineer | Data Science Enthusiast

