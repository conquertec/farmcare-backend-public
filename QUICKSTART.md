# 🚀 FarmCare Backend - Quick Start Guide

This is a public demo version of the FarmCare backend API showcasing modern FastAPI development practices.

## 🛠 Setup Instructions

### 1. Prerequisites
- Python 3.8+
- pip or conda
- (Optional) PostgreSQL for production

### 2. Installation

```bash
# Clone or download the project
cd backend-public

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Configuration

```bash
# Copy environment file
cp .env.example .env

# Edit .env file with your settings:
# - Database URL
# - JWT secret key
# - API keys (PayStack, SMS, GCS)
```

### 4. Database Setup

```bash
# Initialize database migrations
alembic upgrade head

# (Optional) Create sample data
python scripts/seed_categories.py
```

### 5. Run the Application

```bash
# Development server
uvicorn app.main:app --reload --port 8000

# Production server
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

### 6. Access the API

- **API Documentation**: http://localhost:8000/docs
- **Alternative Docs**: http://localhost:8000/redoc
- **Health Check**: http://localhost:8000/health

## 📚 API Endpoints

### Authentication
- `POST /auth/register` - User registration
- `POST /auth/login` - User login
- `POST /auth/verify-otp` - OTP verification

### Products
- `GET /products` - List products
- `POST /products` - Create product (farmers only)
- `GET /products/{id}` - Get product details
- `PUT /products/{id}` - Update product

### Orders
- `GET /orders` - User's orders
- `POST /orders` - Create new order
- `GET /orders/{id}` - Order details

### Payments
- `POST /payments/initialize` - Initialize payment
- `POST /payments/verify` - Verify payment
- `GET /payments/history` - Payment history

## 🧪 Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app

# Run specific test file
pytest tests/test_auth.py
```

## 🐳 Docker Deployment

```bash
# Build image
docker build -t farmcare-backend .

# Run container
docker run -p 8000:8000 farmcare-backend
```

## 📁 Project Structure

```
backend-public/
├── app/
│   ├── models/         # Database models
│   ├── routers/        # API endpoints
│   ├── schemas/        # Request/response models
│   ├── services/       # Business logic
│   ├── utils/          # Utilities
│   ├── config.py       # Configuration
│   ├── database.py     # Database setup
│   └── main.py         # FastAPI app
├── alembic/            # Database migrations
├── tests/              # Test suite
├── requirements.txt    # Dependencies
├── Dockerfile          # Container setup
└── .env.example        # Environment template
```

## 🔧 Key Features Demonstrated

- **Modern FastAPI**: Type hints, automatic docs, async/await
- **Clean Architecture**: Separated layers and concerns
- **Database**: SQLAlchemy with async support
- **Authentication**: JWT with role-based access
- **File Storage**: Google Cloud Storage integration
- **Payments**: Payment gateway integration
- **SMS**: Notification system
- **Testing**: Comprehensive test suite
- **Deployment**: Docker and cloud-ready

## 📖 Learning Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [SQLAlchemy Async](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)
- [Pydantic Models](https://docs.pydantic.dev/)
- [Alembic Migrations](https://alembic.sqlalchemy.org/)

## 🚨 Important Notes

- This is a **demo version** with sensitive data removed
- Replace all placeholder API keys with your actual credentials
- Use strong JWT secrets in production
- Configure proper database for production use
- Set up monitoring and logging for production deployment

## 📞 Support

This demo showcases backend development best practices. For production deployment:
- Use environment variables for all secrets
- Set up proper logging and monitoring
- Configure backup and disaster recovery
- Implement rate limiting and security headers
- Use HTTPS in production