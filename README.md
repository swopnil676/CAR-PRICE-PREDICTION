# 🚗 Car Price Prediction

A machine learning project that predicts the selling price of a used car using a **Random Forest Regressor**. The project provides a FastAPI backend for predictions and a Streamlit frontend for user interaction.

## 📸 Application Preview

<img width="557" height="800" alt="image" src="https://github.com/user-attachments/assets/2dbcfc39-389b-4f65-a499-ca7b32e3e57b" />

## 🌐 Live Application

🚀 **Streamlit Application:** [Car Price Prediction](https://car-price-prediction-bdxxqvprffszgjrn9bej73.streamlit.app/)

⚙️ **Backend API (FastAPI):** [View API Documentation](https://car-price-prediction-3-ooum.onrender.com/docs)

## ✨ Features

- Predict used car selling prices using a trained Random Forest model.
- FastAPI backend with a REST API.
- Streamlit frontend for entering car details and viewing predictions.
- Input validation using Pydantic.
- Interactive API documentation with Swagger UI.
- Model inference using Pandas and Scikit-learn.
- Real-time prediction results through the deployed application.

## 🛠️ Technologies Used

- **Language:** Python
- **Machine Learning:** Scikit-learn, Random Forest Regressor
- **Backend:** FastAPI, Uvicorn
- **Frontend:** Streamlit
- **Data Processing:** Pandas, NumPy
- **Model Storage:** Joblib

## 📁 Project Structure

```text
CAR-PRICE-PREDICTION/
├── app/
│   ├── main.py
│   ├── model.py
│   └── schema.py
├── assets/
│   └── application-preview.png
├── streamlit_app.py
├── models/
│   ├── random_forest_model.pkl
│   └── feature_column.pkl
├── requirements.txt
├── README.md
└── train.py
```

*Adjust the structure above to match your actual repository.*

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/swopnil676/CAR-PRICE-PREDICTION.git
cd CAR-PRICE-PREDICTION
```

### 2. Create and activate a virtual environment

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```powershell
python -m pip install -r requirements.txt
```

## ▶️ How to Run the Project

Run the backend and frontend in **two separate terminals**.

### 1. Start the FastAPI Backend

Open Terminal 1 in the project root directory:

```powershell
python -m uvicorn app.main:app --reload --port 8000
```

**Local Backend URL:**
http://127.0.0.1:8000

**API Documentation (Swagger UI):**
http://127.0.0.1:8000/docs

### 2. Start the Streamlit Frontend

Open Terminal 2 in the project root directory:

```powershell
python -m streamlit run streamlit_app.py
```

**Local Frontend URL:**
http://localhost:8501

Keep both terminals running while using the application.

## 🧠 How It Works

1. Collect car details such as car name, manufacturing year, present price, kilometers driven, fuel type, seller type, transmission, and ownership.
2. Validate the user inputs.
3. Send the input data from the Streamlit frontend to the FastAPI backend.
4. Process the input features using the trained preprocessing pipeline.
5. Load the trained Random Forest Regressor.
6. Generate the predicted selling price.
7. Display the prediction result in the Streamlit application.

## 🔮 Future Improvements

- Improve prediction accuracy through model evaluation and feature engineering.
- Add more visualizations and model performance metrics.
- Explore advanced regression algorithms such as XGBoost.
- Add automated tests and improved error handling.
- Improve the user interface and experience.

## 👨‍💻 Author

**Swopnil Biswas**

- GitHub: [swopnil676](https://github.com/swopnil676)

---

⭐ If you find this project useful, consider giving the repository a star!
