# Smart City Cloud Analytics  
Smart City Cloud Analytics is a modular and cloud-ready data analytics platform  
designed to analyze multiple Smart-City datasets such as Air Quality, Crime  
Statistics, and ICT Infrastructure.  
The project includes an interactive web dashboard, clean architecture, and  
extensibility for cloud services, Spark, streaming pipelines, and more.

---

## Project Structure

```
rag-smart-city/
├── app/                      # Flask backend
│   ├── app.py                # Main server file
│   ├── templates/            # HTML templates
│   └── static/               # CSS, JS, images
├── data/                     # Raw CSV datasets
├── LICENSE                   # MIT License
└── README.md                 # Documentation
```

---

## Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/RAG-io/smart-city-analytics.git
cd smart-city-analytics
````

### 2. Set Up Virtual Environment

Create the virtual environment:

```bash
python -m venv .venv
```

Activate the Virtual Environment:

**Linux & macOS:**

```bash
source .venv/bin/activate
```

**Windows:**

```bash
.\.venv\Scripts\activate
```

### 3. Install Requirements

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
cd app
python app.py
```

The application will be accessible at:
http://127.0.0.1:5000

---

## Features

- Interactive dashboards using Plotly  
- Air Quality analytics  
- Crime data visualization  
- ICT infrastructure insights  

---
## License

This project is licensed under the **MIT License**.  
The LICENSE file contains full licensing details and required credits.

