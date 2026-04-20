# 🚦 Real-Time Traffic Congestion Prediction System

A Machine Learning-based web application that predicts real-time traffic congestion levels using traffic data such as speed and time.

🔗 **Live App:** https://realtime-traffic-congestion.streamlit.app/

---

## 📌 Project Overview

This project uses a **Random Forest Machine Learning model** to analyze traffic data and predict congestion levels. It is deployed using **Streamlit**, allowing users to interact with the system through a web interface.

---

## 🎯 Key Features

* 📊 Data preprocessing using Pandas
* ⏱️ Time-based feature extraction (hour of day)
* 🤖 Machine Learning model (Random Forest Classifier)
* 📈 Traffic congestion prediction
* 🌐 Real-time API integration (TomTom API)
* 🖥️ Interactive web interface using Streamlit
* 🔐 Secure API key management using Streamlit Secrets

---

## 🛠️ Tech Stack

* **Programming Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-learn, Streamlit
* **API:** TomTom Traffic API
* **Tools:** Git, GitHub, VS Code

---

## 📁 Project Structure

```
Traffic-Congestion/
│
├── app.py                # Streamlit app (main file)
├── train_model.py        # Model training script
├── prediction.py         # Prediction logic
├── traffic_api.py        # API integration
├── requirements.txt      # Dependencies
├── README.md             # Documentation
```

---

## ⚙️ How It Works

1. Load traffic dataset
2. Clean and preprocess data
3. Extract features (e.g., hour, speed)
4. Train Random Forest model
5. Predict congestion level
6. Display results on Streamlit UI

---


## 📊 Future Improvements

* 📍 Live traffic map visualization
* 📱 Mobile-friendly UI
* 🔄 Real-time data streaming
* 🧠 Advanced ML models (Deep Learning)

---

## 👨‍💻 Author

**Ujval Patel**

---

## ⭐ Acknowledgment

This project is developed for educational purposes and demonstrates the use of Machine Learning and real-time APIs in traffic prediction systems.
