# FarmCare Backend API - Public Demo

A modern FastAPI backend for an agricultural marketplace platform, showcasing clean architecture and best practices.

## 🌟 Features

- **Modern FastAPI Framework**: Type hints, automatic docs, async/await
- **Clean Architecture**: Separated models, services, and routers
- **Authentication & Authorization**: JWT-based auth with role management
- **Database**: SQLAlchemy with Alembic migrations
- **Payment Integration**: Payment gateway integration (Paystack)
- **SMS Notifications**: OTP verification system
- **File Storage**: Google Cloud Storage integration
- **Testing**: Comprehensive test suite with pytest
- **Deployment**: Docker + Kubernetes ready

## 📁 Project Structure

```
backend/
├── app/
│   ├── models/          # SQLAlchemy database models
│   ├── schemas/         # Pydantic request/response schemas
│   ├── routers/         # FastAPI route handlers
│   ├── services/        # Business logic layer
│   ├── utils/           # Utilities (auth, storage, etc.)
│   ├── config.py        # App configuration
│   ├── database.py      # Database setup
│   └── main.py          # FastAPI application
├── alembic/             # Database migrations
├── tests/               # Test suite
├── requirements.txt     # Dependencies
└── Dockerfile          # Container setup
```

## 🚀 Key Components

### Models
- **User Management**: Users, farmer profiles, authentication
- **Product Catalog**: Products, categories, images, reviews
- **Order System**: Orders, cart items, order tracking
- **Logging**: Farm activities, financial logs
- **Payments**: Payment records and transactions

### Services
- **Authentication**: JWT token management, password hashing
- **Payment Processing**: Secure payment handling
- **SMS Integration**: OTP verification
- **File Storage**: Cloud-based image management
- **Logging**: Activity and financial tracking

### API Endpoints
- `POST /auth/register` - User registration with OTP
- `POST /auth/login` - User authentication
- `GET /products` - Product listing with pagination
- `POST /products` - Create new product (farmers)
- `GET /orders` - Order management
- `POST /payments/initialize` - Payment processing
- `GET /logs` - Farm activity logs

## 🛠 Technology Stack

- **Backend**: FastAPI, Python 3.8+
- **Database**: PostgreSQL (production) / SQLite (development)
- **ORM**: SQLAlchemy with async support
- **Authentication**: JWT tokens with bcrypt hashing
- **File Storage**: Google Cloud Storage
- **Payments**: Paystack integration
- **SMS**: Africa's Talking API
- **Testing**: pytest with async support
- **Deployment**: Docker, Kubernetes, Google Cloud Run

## 📖 Key Features Demonstrated

### 1. Clean Architecture
```python
# Separated concerns with clear layers
app/
├── models/     # Data layer
├── schemas/    # API contracts
├── services/   # Business logic
├── routers/    # HTTP handlers
└── utils/      # Cross-cutting concerns
```

### 2. Modern Python Patterns
```python
# Type hints and Pydantic models
class ProductCreate(BaseModel):
    name: str
    description: Optional[str] = None
    price: float
    category_id: int
    
# Async/await throughout
async def get_products(
    skip: int = 0, 
    limit: int = 20,
    db: AsyncSession = Depends(get_db)
) -> List[Product]:
```

### 3. Robust Authentication
```python
# JWT-based auth with role management
@router.post("/register")
async def register_user(
    user_data: UserCreate,
    db: AsyncSession = Depends(get_db)
):
    # OTP verification + secure password hashing
```

### 4. Payment Integration
```python
# Secure payment processing
@router.post("/payments/initialize")
async def initialize_payment(
    payment_data: PaymentCreate,
    current_user: User = Depends(get_current_user)
):
    # Payment gateway integration
```

### 5. File Storage
```python
# Cloud storage with fallback
async def upload_product_image(
    image: UploadFile,
    gcs_storage: GCSStorage
) -> str:
    # Google Cloud Storage integration
```

## 🧪 Testing

Comprehensive test suite covering:
- Authentication flows
- Product CRUD operations
- Payment processing
- File upload functionality
- Database operations

## 🚢 Deployment

Ready for production with:
- Docker containerization
- Kubernetes manifests
- CI/CD pipeline setup
- Environment-based configuration
- Health checks and monitoring

## 📄 License

This is a demonstration project showcasing modern backend development practices.

---

**Note**: This is a public demo version with sensitive data removed. The actual implementation includes production-grade security, monitoring, and additional features.