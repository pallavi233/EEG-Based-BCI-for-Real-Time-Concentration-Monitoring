# EEG-Based-BCI-for-Real-Time-Concentration-Monitoring

A real-time **Brain–Computer Interface (BCI)** prototype designed to monitor **user concentration levels** by analyzing EEG/bio-signal data.  
The system captures raw physiological signals, processes them using **Python**, and applies a **Machine Learning model** to classify concentration states.

⚠️ This project is an **educational and experimental implementation**, not a medical-grade system.

---

## 📌 Project Overview

This project demonstrates how EEG-like physiological signals can be used to estimate a person’s **level of concentration** in real time.  
By integrating **signal acquisition**, **data preprocessing**, and **machine learning**, the system predicts whether the user is in a **focused or non-focused state**.

The project showcases the fundamentals of:
- Brain–Computer Interfaces (BCI)
- Signal-based classification
- Hardware–software integration

---

## 🎯 Objectives

- Acquire EEG / bio-signal data using external sensors
- Preprocess and normalize incoming signal values
- Apply a trained Machine Learning model for concentration detection
- Perform real-time or offline prediction of concentration levels
- Understand the practical workflow of BCI systems

---

## 🧩 Project Structure

EEG-Based-BCI-for-Real-Time-Concentration-Monitoring/
│
├── collect.py # Script to collect EEG/bio-signal data
├── jaw_clench.py # Signal processing & feature handling module
├── prediction.py # ML-based concentration prediction script
├── prediction.ipynb # Notebook for analysis and testing
├── model.pkl # Pre-trained ML classification model
├── scaler.pkl # Data scaler used during training
├── signal.csv # Sample EEG/bio-signal dataset
│
└── signal/
└── signal.ino # Arduino code for real-time signal acquisition


---

## 🛠️ Technologies Used

### Hardware
- Arduino Uno / Nano  
- EEG / EMG / Muscle Sensor (experimental setup)
- Electrode pads
- USB cable for serial communication

### Software
- Python 3
- Arduino IDE
- Jupyter Notebook

### Python Libraries
- NumPy
- Pandas
- Scikit-learn
- PySerial

---

## ⚙️ System Workflow



EEG / Bio-Signal Sensor
↓
Arduino (signal.ino)
↓
Python Data Collection (collect.py)
↓
Signal Dataset (signal.csv)
↓
Feature Scaling (scaler.pkl)
↓
ML Model (model.pkl)
↓
Concentration Level Prediction


---

## 🚀 How to Run the Project

### 1️⃣ Prerequisites

- Install Python 3
- Install Arduino IDE
- Connect the sensor to the Arduino
- Upload `signal.ino` to Arduino

---

### 2️⃣ Install Required Python Libraries

```bash
pip install numpy pandas scikit-learn pyserial

3️⃣ Collect Signal Data (Optional)
python collect.py


This script reads signal values from the Arduino and stores them in a CSV file.

4️⃣ Run Concentration Prediction
python prediction.py


The script:

Loads the trained model and scaler

Processes incoming signal data

Outputs the predicted concentration level

5️⃣ Analyze Using Notebook (Optional)
jupyter notebook prediction.ipynb


Used for visualization, testing, and understanding model behavior.

📊 Dataset Description

Dataset consists of numerical EEG/bio-signal readings

Each row represents one timestamped signal instance

Data is normalized before being passed to the ML model

📌 Output

Predicts focused or non-focused concentration state

Demonstrates real-time or offline classification of mental activity

⚠️ Limitations

Requires external hardware for real-time operation

No GUI or web-based dashboard included

Model retraining script is not provided

Prediction accuracy depends on sensor quality and placement

🔮 Future Enhancements

Add real-time concentration visualization dashboard

Implement advanced deep learning models

Include automated model training pipeline

Extend system to detect multiple mental states

Deploy as a desktop or web application


