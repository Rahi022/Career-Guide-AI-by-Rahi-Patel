# Career Guide AI 🚀
### AI-Powered Personalized Career Guidance Platform

Career Guide AI is an intelligent career guidance platform designed to help individuals explore career opportunities, identify relevant skills, and discover structured learning paths based on their interests and career goals.

The project integrates a React.js frontend with a Python FastAPI backend and an AI-powered recommendation workflow to deliver personalized career guidance.

## 🌟 Key Features

- **AI-Powered Career Recommendations:** Generates career suggestions based on user input.
- **Personalized Career Guidance:** Provides relevant career insights and recommendations.
- **Skill Analysis:** Helps users understand skills required for different career paths.
- **Learning Roadmaps:** Offers structured learning guidance.
- **User Authentication:** Registration and login functionality.
- **Resume Upload:** Supports uploading resumes.
- **Career History:** Stores career queries and generated responses.
- **Interactive Interface:** Simple and user-friendly frontend.
- **PDF Reports:** Downloadable career guidance reports.

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, Vite, JavaScript |
| Styling | HTML5, CSS3 |
| Backend | Python, FastAPI |
| API Integration | Axios, REST APIs |
| AI Integration | Relay |
| Database | SQLite, SQLAlchemy |
| Authentication | JWT, Passlib |
| PDF Generation | jsPDF |
| Frontend Hosting | Vercel |
| Backend Hosting | Render |

## 🏗️ System Architecture

```text
             USER
               |
               v
       REACT.JS FRONTEND
          (VERCEL)
               |
               v
         REST API CALLS
               |
               v
        PYTHON FASTAPI
          (RENDER)
               |
        +------+------+
        |      |      |
        v      v      v
       AI   DATABASE  AUTH
    INTEGRATION SQLITE  JWT
        |
        v
 CAREER RECOMMENDATIONS
        |
        v
   RESULTS TO USER
```

## 📂 Project Structure

```text
Career-Guide-AI-by-Rahi-Patel/
│
├── backend/
│   ├── main.py
│   ├── ai_client.py
│   ├── auth.py
│   ├── database.py
│   ├── models.py
│   ├── resume.py
│   ├── user_routes.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── api.js
│   │   └── main.jsx
│   │
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## ⚙️ Local Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Rahi022/Career-Guide-AI-by-Rahi-Patel.git
cd Career-Guide-AI-by-Rahi-Patel
```

### 2. Start the Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Backend: `http://localhost:8000`

API Documentation: `http://localhost:8000/docs`

### 3. Start the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend: `http://localhost:5173`

Configure the frontend API URL and backend environment variables before running the application.

## 🌐 Deployment

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |

### Live Application

- **Frontend:** [Add your Vercel deployment URL]
- **Backend:** [Add your Render deployment URL]
- **API Documentation:** [Add your Render URL]/docs

## 🎯 Project Objective

The primary objective of Career Guide AI is to simplify career exploration by combining artificial intelligence, personalized recommendations, and structured learning guidance into one accessible platform.

## 👨‍💻 Developed By

**Rahi Patel**

GitHub: [@Rahi022](https://github.com/Rahi022)
## 📄 License

This project is developed for educational and internship purposes.
