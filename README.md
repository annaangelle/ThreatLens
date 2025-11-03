# ThreatLens — Intelligent Threat & Risk Dashboard
AI-driven cybersecurity dashboard that collects, classifies, and visualizes potential digital threats in real time.  
Built with **FastAPI**, **React**, and **Hugging Face Transformers**, it combines full-stack engineering, data science, and cybersecurity principles.

## Tech Stack
- **Backend:** FastAPI, PostgreSQL, SQLAlchemy, JWT Auth
- **Frontend:** React, Tailwind, Chart.js
- **AI:** Transformers, scikit-learn
- **Deployment:** Docker, AWS EC2



## Backend Dependencies
Install the backend environment:
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app:app --reload
