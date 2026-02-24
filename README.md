# 🩺 Health Symptom Checker -- Backend

## 🔗 Repository

https://github.com/Kalyani812002/health-symptom-backend

## 🚀 Project Description

Backend API for the Health Symptom Checker application. It receives
symptoms from the frontend, processes them using business logic, and
returns possible health condition suggestions with recommendations.

## 🛠 Tech Stack

-   Node.js
-   Express.js
-   JavaScript
-   REST API

## 📦 Installation & Setup

``` bash
git clone https://github.com/Kalyani812002/health-symptom-backend.git
cd health-symptom-backend
npm install
```

Create a `.env` file:

    PORT=5000
    # DATABASE_URL=your_database_string

Start the server:

``` bash
npm start
```

## 📡 API Endpoints

### POST /api/symptoms

Send symptoms to analyze.

Example Request:

``` json
{
  "symptoms": ["fever", "cough"]
}
```

### GET /api/analyze

Returns analyzed health suggestions.

## 🧠 Logic

The backend processes user symptoms using rule-based or AI-based logic
and returns matched conditions with general recommendations.

## 👩‍💻 Author

Kalyani Kadam Full Stack Developer

## 📜 License

MIT
