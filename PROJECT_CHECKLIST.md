## Phase 1: Repository & Setup
**Goal:** Establish clean repo structure and development environment.

- [ ] Create GitHub repo named `AegisAI` with README and Python .gitignore  
- [ ] Clone repo locally (`git clone https://github.com/<username>/AegisAI.git`)  
- [ ] Add folders: `backend/`, `frontend/`, `database/`, `scripts/`  
- [ ] Copy optimized `.gitignore` (Python + React + Docker)  
- [ ] Add placeholder files (`backend/app.py`, `frontend/App.jsx`, `README.md`)  
- [ ] Create and push initial commit  

---

## Phase 2: Backend Environment (FastAPI)
**Goal:** Get the backend server running locally.

- [ ] Navigate to `/backend`  
- [ ] Create virtual environment (`python -m venv venv`)  
- [ ] Activate and install dependencies (`pip install -r requirements.txt`)  
- [ ] Create `app.py` with starter FastAPI code  
- [ ] Run server with `uvicorn app:app --reload`  
- [ ] Visit `http://127.0.0.1:8000` to confirm  
- [ ] Commit: *Initial FastAPI backend setup*  

---

## Phase 3: Database Integration
**Goal:** Connect PostgreSQL and define ORM models.

- [ ] Install and configure PostgreSQL  
- [ ] Create database `aegisai_db`  
- [ ] Create `database.py` for SQLAlchemy connection  
- [ ] Create `models.py` with User, Alert, and Prediction tables  
- [ ] Initialize Alembic migrations (`alembic init migrations`)  
- [ ] Test DB connection with a dummy record  
- [ ] Commit: *Add database models and migrations*  

---

## Phase 4: Authentication System
**Goal:** Secure API with JWT-based authentication.

- [ ] Create `routers/auth.py`  
- [ ] Add register + login routes  
- [ ] Implement password hashing (`bcrypt`) and JWT (`python-jose`)  
- [ ] Store secrets in `.env`  
- [ ] Test using Postman or `httpx`  
- [ ] Commit: *Implement JWT authentication system*  

---

## Phase 5: Alerts CRUD API
**Goal:** Enable CRUD operations for alerts.

- [ ] Create `routers/alerts.py`  
- [ ] Define Alert schema (title, description, severity, timestamp)  
- [ ] Add CRUD routes (GET, POST, PUT, DELETE)  
- [ ] Restrict to user-owned alerts  
- [ ] Test endpoints  
- [ ] Commit: *Add Alerts CRUD API*  

---

## Phase 6: AI/ML Integration
**Goal:** Integrate NLP model to classify threats.

- [ ] Create `ml/model.py` to load transformer model (`distilbert-base-uncased`)  
- [ ] Add `/predict` route in `routers/predictions.py`  
- [ ] Return classification + confidence score  
- [ ] Create `train_model.py` for sample training  
- [ ] Test with sample text  
- [ ] Commit: *Integrate AI text classification*  

---

## Phase 7: Frontend Setup (React + Tailwind)
**Goal:** Create the user interface.

- [ ] Navigate to `/frontend`  
- [ ] Initialize React app (`npx create-react-app .`)  
- [ ] Install dependencies (`axios`, `react-router-dom`, `chart.js`, `tailwindcss`)  
- [ ] Create basic pages (Home, Alerts, Login, Profile)  
- [ ] Add login form + dashboard shell  
- [ ] Commit: *Initialize React frontend*  

---

## Phase 8: Frontend–Backend Connection
**Goal:** Connect frontend to backend APIs.

- [ ] Create `frontend/src/api/axiosConfig.js`  
- [ ] Connect login form → `/auth/login`  
- [ ] Display fetched alerts → `/alerts/`  
- [ ] Handle JWT storage in `localStorage`  
- [ ] Display AI classification dynamically  
- [ ] Commit: *Connect frontend with FastAPI API*  

---

## Phase 9: Data Visualization
**Goal:** Visualize alert data and risk trends.

- [ ] Integrate `chart.js` or `recharts`  
- [ ] Show alert count by severity + time  
- [ ] Add filters by date or keyword  
- [ ] Create "Risk Overview" dashboard section  
- [ ] Commit: *Add data visualization to dashboard*  

---

## Phase 10: Dockerization
**Goal:** Make app portable and production-ready.

- [ ] Create backend `Dockerfile`  
- [ ] Create frontend `Dockerfile`  
- [ ] Create `docker-compose.yml` for combined stack  
- [ ] Test with `docker-compose up`  
- [ ] Commit: *Add Docker setup for full stack*  

---

## Phase 11: Deployment (AWS / Render)
**Goal:** Deploy live version for portfolio.

- [ ] Set up AWS EC2, Lightsail, or Render  
- [ ] Deploy backend (FastAPI + PostgreSQL)  
- [ ] Deploy frontend (React static build via Nginx or Render)  
- [ ] Test live URLs  
- [ ] Commit: *Deployment configuration*  

---

## Phase 12: Final Polish
**Goal:** Present a professional, portfolio-ready project.

- [ ] Update `README.md` with screenshots + demo link  
- [ ] Add project tags (fastapi, react, ai, cybersecurity)  
- [ ] Add optional short demo video  
- [ ] Write resume bullets such as:  
  > • Developed AegisAI, an AI-powered threat analysis dashboard using FastAPI, React, and Hugging Face Transformers.  
- [ ] Push final commit and tag release (`v1.0.0`)  

---

## Final Deliverables
✅ Full-stack app with authentication  
✅ AI-powered classification system  
✅ Responsive React dashboard  
✅ Dockerized & deployed on cloud  
✅ Professional GitHub portfolio entry  

---

