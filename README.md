# Smart City Cloud Analytics

Author: RAG-io
Year: 2025  
License: MIT License

Smart City Cloud Analytics is a cloud-ready data analytics and visualization platform that processes multiple smart city datasets such as Air Quality, Crime, and ICT Infrastructure.  
It includes an interactive dashboard built using Flask and Plotly, and is designed in a modular way so it can easily extend into cloud services like AWS, Spark, or Kafka.

---

## 📁 Project Structure

rag-smart-city/
├── app/ # Flask backend
│ ├── app.py # main server file
│ ├── templates/ # HTML files
│ └── static/ # CSS, JS, images
│
├── data/ # Raw CSV datasets
│ ├── AirQuality.csv
│ ├── crime.csv
│ └── ICT_Subdimension_Dataset.csv
│
├── cloud/ # Cloud integration modules (AWS/GCP/Azure)
│
├── scripts/ # ETL, preprocessing, Spark jobs
│
├── notebooks/ # Jupyter notebooks
│
├── processed/ # cleaned or transformed output data
│
├── LICENSE # MIT License (author: Ragh)
├── run_local.bat # Windows run script
└── README.md # Documentation

---

## ⚙️ Installation & Setup

### 1️⃣ Create Virtual Environment

python -m venv .venv

### 2️⃣ Activate Environment

Windows:
..venv\Scripts\activate

### 3️⃣ Install Dependencies

pip install flask pandas numpy plotly pyarrow

### 4️⃣ Run the Application

Option A — Double-click `run_local.bat`

Option B — Manual:
cd app
python app.py

---

## 🌟 Features

- Air Quality Analytics
- Crime Data Visualization
- ICT Infrastructure Dashboard
- Interactive Plotly Charts
- Cloud-ready modular design
- Extendable to Spark, Kafka, AWS, etc.

---

## 🧪 Future Enhancements

- AWS S3 Integration
- Spark-based Big Data Processing
- Kafka Real-time Streaming
- Authentication (Login System)
- Additional KPIs & visual dashboards

---

## 📝 License

This project is licensed under the MIT License.  
Includes adapted components from the original MIT-licensed work by **Dhanush7602**.

---
