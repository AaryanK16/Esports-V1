# Esports Tournament Management System V1

A comprehensive platform for organizing, managing, and tracking esports tournaments.

## Features

- **Tournament Management**: Create and manage tournaments with brackets and schedules
- **Team Registration**: Register teams and manage rosters
- **Match Scheduling**: Automated bracket generation and match scheduling
- **Live Scoring**: Real-time score updates and match results
- **Leaderboards**: Track rankings and standings
- **Team Analytics**: Player and team performance statistics

## Tech Stack

### Frontend
- **React**: UI framework
- **Vite**: Build tool and dev server
- **TypeScript**: Type safety
- **Tailwind CSS**: Styling
- **Axios**: HTTP client
- **React Router**: Navigation

### Backend
- **Python**: Core language
- **FastAPI**: Web framework
- **PostgreSQL**: Database
- **SQLAlchemy**: ORM
- **Alembic**: Database migrations
- **Pydantic**: Data validation

## Project Structure

```
Esports-V1/
├── frontend/           # React application
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.tsx
│   ├── public/
│   └── package.json
├── backend/            # Python FastAPI application
│   ├── app/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── database.py
│   │   └── main.py
│   ├── migrations/     # Alembic migrations
│   ├── tests/
│   ├── requirements.txt
│   └── .env.example
├── docs/               # Documentation
└── docker-compose.yml  # Local development setup
```

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.10+
- PostgreSQL 13+

### Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

## API Documentation

Once the backend is running, visit `http://localhost:8000/docs` for interactive API documentation.

## Development

- Frontend runs on `http://localhost:5173`
- Backend API runs on `http://localhost:8000`

## License

MIT

## Contributing

1. Create a feature branch
2. Commit your changes
3. Push to the branch
4. Open a Pull Request
