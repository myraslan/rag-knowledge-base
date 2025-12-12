# FastAPI RAG System

[![CI](https://github.com/YOUR_USERNAME/rag-system/actions/workflows/ci.yml/badge.svg)](https://github.com/YOUR_USERNAME/rag-system/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

A production-ready Retrieval-Augmented Generation system built with FastAPI.

## Features
- 📄 Document ingestion and processing
- 🔍 Vector embeddings with semantic search
- 🤖 LLM-powered question answering
- 🚀 RESTful API with automatic docs
- 📊 Production-ready monitoring and logging
- 🔒 Type-safe with Pydantic
- ✅ Comprehensive test coverage

## Quick Start

### Prerequisites
- Python 3.11+
- PostgreSQL 15+ with pgvector extension
- Git

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/rag-system.git
cd rag-system
```

2. Create and activate virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Configure environment:
```bash
cp .env.example .env
# Edit .env with your configuration
```

5. Run the application:
```bash
uvicorn app.main:app --reload
```

6. Access API documentation: http://localhost:8000/docs

## Development

### Setup Development Environment
```bash
# Install dev dependencies
pip install -r requirements-dev.txt

# Install pre-commit hooks (optional)
pre-commit install
```

### Code Quality
```bash
# Format code
black app/ tests/

# Lint
ruff check app/ tests/

# Type check
mypy app/

# Run tests
pytest tests/ -v --cov=app
```

### Git Workflow
```bash
# Create feature branch
git checkout -b feature/your-feature

# Make changes and commit
git add .
git commit -m "feat(scope): description"

# Push and create PR
git push origin feature/your-feature
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## Project Structure
```
rag-system/
├── app/
│   ├── api/              # API endpoints
│   ├── core/             # Core business logic
│   ├── db/               # Database models and connections
│   ├── services/         # Service layer
│   ├── config.py         # Configuration
│   └── main.py           # Application entry point
├── tests/                # Test suite
├── .github/              # GitHub Actions workflows
├── requirements.txt      # Production dependencies
└── requirements-dev.txt  # Development dependencies
```

## API Documentation

Interactive API docs available at:
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## Environment Variables

See `.env.example` for all configuration options.

## Testing
```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app --cov-report=html

# Run specific test file
pytest tests/test_main.py -v
```

## Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for deployment instructions (coming in Step 10).

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our development process and how to submit pull requests.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Project Status

🚀 **Step 2/10: Git Setup & Version Control Complete**

### Completed Steps
- ✅ Step 1: Project Setup & Structure
- ✅ Step 2: Git Setup & Version Control

### Next Steps
- 🔄 Step 3: Database Setup (PostgreSQL + pgvector)
- ⏳ Step 4: Document Ingestion
- ⏳ Step 5: Embedding Generation
- ⏳ Step 6: Retrieval System
- ⏳ Step 7: Generation Endpoint
- ⏳ Step 8: Testing Suite
- ⏳ Step 9: Monitoring & Observability
- ⏳ Step 10: Containerization & Deployment