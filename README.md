# NexusCare AI

NexusCare AI is a comprehensive, unified API engine and frontend application designed for real-time patient telemetry and AI-driven clinical monitoring. It leverages WebSockets for live data streaming and Groq AI for advanced clinical analysis, helping medical professionals monitor patient vitals efficiently and react swiftly to critical alerts.

## 🚀 Key Features

- **Real-Time Patient Telemetry:** Live streaming of simulated patient vital signs using WebSockets and Redis Pub/Sub.
- **AI Clinical Copilot:** Integrated with Groq AI to process patient data batches and generate intelligent clinical alerts and insights.
- **Patient Management System:** Secure endpoints to manage patient records, demographics, and histories.
- **Secure Authentication:** JWT-based user authentication and role management using FastAPI and Passlib.
- **Modern Dashboard:** A sleek, responsive frontend dashboard built with React, Vite, and Tailwind CSS.
- **Data Visualization:** Real-time interactive charts powered by Recharts.

## 🛠️ Technology Stack

### Frontend
- **Framework:** React 18 with Vite
- **Styling:** Tailwind CSS & Framer Motion
- **State Management:** Zustand
- **Charting:** Recharts
- **Icons:** Lucide React

### Backend
- **Framework:** FastAPI (Python)
- **Database:** SQLite with SQLAlchemy ORM and Alembic (migrations)
- **Real-Time Messaging:** WebSockets & Redis
- **AI Integration:** Groq API
- **Authentication:** PyJWT, Passlib (Bcrypt)
- **Server:** Uvicorn

## 📂 Project Structure

```
Aetheris/
├── backend/            # FastAPI backend application
│   ├── ai_copilot/     # AI analysis and batch processor
│   ├── auth/           # Authentication logic
│   ├── core/           # Database and settings configuration
│   ├── monitor/        # Real-time WebSocket monitoring and simulation
│   └── patients/       # Patient management API
├── src/                # React frontend application
├── alembic/            # Database migrations
├── docker-compose.yml  # Docker services configuration (Redis & Backend)
├── requirements.txt    # Python dependencies
├── package.json        # Node.js dependencies
└── seed.py             # Database seeding script
```

## 🏁 Getting Started

### Prerequisites
- Node.js (v18+)
- Python (3.10+)
- Docker (for running the Redis container)
- A Groq API key (for the AI Copilot features)

### 1. Environment Setup
Create a `.env` file in the root directory based on `.env.example`:
```bash
cp .env.example .env
```
Ensure you fill in your `GROQ_API_KEY` and other necessary secrets in the `.env` file.

### 2. Backend Setup
Set up your Python virtual environment and install dependencies:
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
```

Run database migrations and seed the database with initial mock data:
```bash
alembic upgrade head
python seed.py
```

### 3. Start Infrastructure (Redis)
Start the Redis server using Docker Compose (this is required for WebSockets and pub/sub):
```bash
docker-compose up -d redis
```

### 4. Run the Application

**Start the Backend Server:**
```bash
# From the root directory
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

**Start the Frontend Development Server:**
Open a new terminal window:
```bash
npm install
npm run dev
```
The frontend will be accessible at `http://localhost:5173`.

## 🐳 Docker Deployment (Optional)

You can spin up the entire backend and Redis infrastructure using Docker Compose:
```bash
docker-compose up -d
```
This will start Redis on port `6379` and the FastAPI backend on port `8000`.

## 📜 License
This project is proprietary.
