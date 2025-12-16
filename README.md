# Analytics API Pipeline

> Own your own data pipeline and build an Analytics API from scratch

A production-ready API microservice for harnessing time-series data to analyze traffic of any web application. This tutorial takes you step-by-step through building a robust analytics platform from the ground up.

## 🎯 Overview

This project demonstrates how to build a complete analytics data pipeline and RESTful API service capable of ingesting, storing, and querying time-series traffic data. Perfect for developers who want to understand the internals of analytics systems and avoid vendor lock-in.

## 🕹️ Key Technologies

- **Python** - Core programming language
- **FastAPI** - High-performance async web framework
- **SQLModel + SQLAlchemy** - Type-safe ORM with SQL flexibility
- **TimescaleDB** - PostgreSQL-based time-series database
- **Docker** - Containerization for consistent deployments

## ✨ Features

- 📊 Real-time traffic data ingestion
- ⚡ Fast time-series queries optimized with TimescaleDB
- 🔄 RESTful API endpoints for data access
- 🏗️ Production-ready architecture
- 🐳 Fully containerized with Docker
- 📈 Scalable microservice design
- 🔒 Type-safe database operations

## 🚀 Quick Start

### Prerequisites

- Docker and Docker Compose
- Python 3.9+
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/analytics-api-pipeline.git
   cd analytics-api-pipeline
   ```

2. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

3. **Start the services**
   ```bash
   docker-compose up -d
   ```

4. **Run database migrations**
   ```bash
   docker-compose exec api python -m alembic upgrade head
   ```

5. **Access the API**
   - API Documentation: http://localhost:8000/docs
   - Alternative Docs: http://localhost:8000/redoc

## 📚 API Documentation

Once running, visit the interactive API documentation at `/docs` to explore all available endpoints:

- `POST /events` - Ingest traffic events
- `GET /analytics/traffic` - Query traffic data
- `GET /analytics/summary` - Get aggregated statistics
- `GET /health` - Service health check

## 🏗️ Project Structure

```
.
├── app/
│   ├── api/              # API route handlers
│   ├── core/             # Core configuration
│   ├── models/           # SQLModel database models
│   ├── schemas/          # Pydantic schemas
│   └── services/         # Business logic
├── tests/                # Test suite
├── alembic/              # Database migrations
├── docker-compose.yml    # Docker orchestration
├── Dockerfile            # Container definition
└── requirements.txt      # Python dependencies
```

## 🛠️ Development

### Local Development Setup

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Run locally
uvicorn app.main:app --reload
```

### Running Tests

```bash
pytest
```

### Database Migrations

```bash
# Create a new migration
alembic revision --autogenerate -m "description"

# Apply migrations
alembic upgrade head

# Rollback
alembic downgrade -1
```

## 📊 Example Usage

### Ingesting Traffic Data

```python
import requests

# Send a page view event
event = {
    "event_type": "pageview",
    "url": "https://example.com/blog",
    "timestamp": "2024-01-15T10:30:00Z",
    "user_id": "user123",
    "metadata": {
        "referrer": "https://google.com",
        "user_agent": "Mozilla/5.0..."
    }
}

response = requests.post("http://localhost:8000/events", json=event)
```

### Querying Analytics

```python
# Get traffic for the last 24 hours
params = {
    "start_date": "2024-01-14T00:00:00Z",
    "end_date": "2024-01-15T00:00:00Z",
    "interval": "1h"
}

response = requests.get("http://localhost:8000/analytics/traffic", params=params)
data = response.json()
```

## 🔧 Configuration

Key configuration options in `.env`:

```env
DATABASE_URL=postgresql://user:password@timescaledb:5432/analytics
API_HOST=0.0.0.0
API_PORT=8000
LOG_LEVEL=info
```

## 🐳 Docker Services

- **api** - FastAPI application (port 8000)
- **timescaledb** - TimescaleDB database (port 5432)

## 📈 Performance Considerations

- TimescaleDB hypertables automatically partition data by time
- Continuous aggregates for pre-computed rollups
- Connection pooling for database efficiency
- Async request handling with FastAPI

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- FastAPI for the excellent async framework
- TimescaleDB for powerful time-series capabilities
- SQLModel for the intuitive ORM experience

## 📧 Contact

- Project Link: [https://github.com/yourusername/analytics-api-pipeline](https://github.com/yourusername/analytics-api-pipeline)
- Issues: [https://github.com/yourusername/analytics-api-pipeline/issues](https://github.com/yourusername/analytics-api-pipeline/issues)

---

⭐ If you find this project helpful, please consider giving it a star!
