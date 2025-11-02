# 🪐 AstroStocks Backend

> **FastAPI Backend for Astrological Stock Market Predictions**

A standalone backend repository that combines Vedic Astrology (Jyotish Shastra) with stock market data to generate AI-driven predictions for different sectors and stocks.

## 📘 Overview

This is the **backend API** component of AstroStocks. It provides REST endpoints for:
- Astrological market analysis
- Planetary transit data
- Sector predictions
- Stock market data integration
- AI-powered insights

> **Note:** This repository is separate from the frontend. The frontend repository should be deployed separately and configured to point to this backend API.

---

## 🚀 Quick Start

### Prerequisites

- Docker & Docker Compose (recommended)
- Python 3.11+
- PostgreSQL database

### Setup with Docker (Recommended)

1. **Clone the repository**
   ```bash
   git clone <your-backend-repo-url>
   cd astrostocks-backend
   ```

2. **Create environment file**
   ```bash
   cp ENV_FILE_TEMPLATE.txt .env
   # Edit .env and add your API keys
   ```

3. **Start services**
   ```bash
   docker-compose up --build
   ```

4. **Run database migrations**
   ```bash
   docker-compose exec api alembic upgrade head
   ```

5. **Access the API**
   - API: http://localhost:8000
   - Interactive Docs: http://localhost:8000/docs
   - ReDoc: http://localhost:8000/redoc

### Setup without Docker (Local Development)

1. **Create virtual environment**
   ```bash
   python3.11 -m venv venv
   source venv/bin/activate
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up PostgreSQL database**
   ```bash
   createdb astrofinance_db
   ```

4. **Create .env file**
   ```bash
   cp ENV_FILE_TEMPLATE.txt .env
   # Update DATABASE_URL and other variables
   ```

5. **Run migrations**
   ```bash
   alembic upgrade head
   ```

6. **Start the application**
   ```bash
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```

---

## 📚 API Documentation

Once the server is running, visit:
- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

### Main Endpoints

- `POST /predict` - Generate market predictions
- `POST /analyze` - Basic sector analysis
- `POST /analyze/enhanced` - Enhanced analysis
- `GET /sectors` - List all sectors
- `GET /data/planetary-transits` - Current planetary positions
- `POST /predict/stream` - Stream predictions (SSE)
- `POST /analyze/stream` - Stream analysis (SSE)

See `API_QUICK_REFERENCE.md` for detailed endpoint documentation.

---

## 🗄️ Database

### Initial Setup

```bash
# Create all tables
python scripts/create_all_tables.py

# Populate sectors
python scripts/populate_sectors.py
```

### Migrations

```bash
# Create migration
alembic revision --autogenerate -m "description"

# Apply migrations
alembic upgrade head

# Rollback
alembic downgrade -1
```

---

## 🌍 Tech Stack

| Component | Technology |
|-----------|-----------|
| Backend | FastAPI (Python 3.11) |
| Database | PostgreSQL 15 |
| ORM | SQLAlchemy 2.0 |
| Migrations | Alembic |
| Validation | Pydantic |
| Astronomy | Swiss Ephemeris (pyswisseph) |
| AI | DeepSeek API |
| Market Data | Alpha Vantage API |

---

## 📝 Environment Variables

Required environment variables (see `ENV_FILE_TEMPLATE.txt`):

```env
DATABASE_URL=postgresql://user:pass@host:5432/dbname
ALPHA_VANTAGE_API_KEY=your_key_here
DEEPSEEK_API_KEY=your_key_here
USE_REAL_EPHEMERIS=true
EPHEMERIS_PATH=./ephe
```

---

## 🚀 Deployment

### Recommended Platforms

- **Render** (Free tier available)
- **Railway** (Free tier available)
- **Fly.io** (Free tier available)
- **AWS/GCP/Azure** (Production)

### Deployment Steps

1. Set environment variables in your hosting platform
2. Ensure PostgreSQL database is accessible
3. Run migrations: `alembic upgrade head`
4. Configure CORS to allow your frontend domain
5. Update frontend `API_URL` to point to deployed backend

---

## 📁 Project Structure

```
astrostocks-backend/
├── app/
│   ├── main.py                 # FastAPI app entry point
│   ├── api/routes/             # API route handlers
│   ├── config/                 # Configuration
│   ├── database/               # Database setup
│   ├── models/                 # SQLAlchemy models
│   ├── schemas/                # Pydantic schemas
│   └── services/               # Business logic
├── alembic/                    # Database migrations
├── scripts/                    # Utility scripts
├── ephe/                       # Ephemeris data files
├── docker-compose.yml
├── Dockerfile
└── requirements.txt
```

---

## 🔗 Related Repositories

- **Frontend**: [astrostocks-frontend](https://github.com/your-username/astrostocks-frontend)

---

## 📄 License

MIT License

---

## 🤝 Contributing

Contributions welcome! Please open an issue or submit a pull request.

---

## 📞 Support

For questions or issues, please open an issue on the repository.
