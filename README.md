# 🎯 Spam Detection Frontend (Streamlit)

A simple and interactive Streamlit web app that detects whether a message is **Spam or Ham (Not Spam)** by calling a deployed FastAPI backend.

This frontend provides a clean UI for real-time spam prediction.

---

# 🚀 Live Demo

👉 [Add Streamlit App Link Here]

---

# 📌 Features

✅ Clean and simple UI  
✅ Real-time spam detection  
✅ Calls FastAPI backend  
✅ Displays prediction results  
✅ Confidence score output  
✅ Portfolio-ready deployment  

---

# 🧠 How It Works

```

User Input
↓
Streamlit UI
↓
FastAPI Backend (Render)
↓
ML Model (TF-IDF + XGBoost)
↓
Prediction Output

```

---

# 📂 Project Structure

```

streamlit-spam-ui/
│
├── app.py
├── requirements.txt
└── README.md

```

---

# ⚙️ Installation & Local Run

## 1️⃣ Clone Repo

```

git clone https://github.com/Balusanu/Spam-detection---Streamlit-Frontend
cd streamlit-spam-ui

```

---

## 2️⃣ Install Dependencies

```

pip install -r requirements.txt

```

---

## 3️⃣ Run App

```

streamlit run app.py

````

---

# 🔗 API Integration

This frontend connects to a deployed FastAPI backend.

Example:

```python
API_URL = "https://your-api.onrender.com/predict"
````

Make sure your backend is live.

---

# ☁️ Deployment

Deployed using **Streamlit Community Cloud**.

Auto-deploy enabled via GitHub integration.

---

# ⚠️ Notes

* First prediction may be slow due to backend cold start
* Depends on backend availability
* Free-tier hosting may spin down after inactivity

---

# 🔮 Future Improvements

* Chat-style interface
* Prediction history log
* Dark mode toggle
* Batch message analysis
* Analytics dashboard

---

# 🛠 Tech Stack

* Python
* Streamlit
* Requests

---

# 👨‍💻 Author

**Balasubramanya C K**