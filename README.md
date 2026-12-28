# Workforce Analytics API

**A secure, modular RESTful API built with Flask and PostgreSQL for employee management, workforce analytics, and enterprise-oriented data security.**

![Python](https://img.shields.io/badge/Python-3.14-blue)
![Flask](https://img.shields.io/badge/Flask-3.x-black)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-blue)
![SQLAlchemy](https://img.shields.io/badge/ORM-SQLAlchemy-red)
![JWT](https://img.shields.io/badge/Auth-JWT-orange)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

---

## Overview

Workforce Analytics API is a backend application designed to manage employee information, handle organizational data, and generate workforce-related analytical insights.

The application uses Flask for REST API development and PostgreSQL for relational data storage. It follows a modular monolithic architecture with separate layers for API routes, business logic, database models, and configuration.

The project also implements authentication and security mechanisms, including JWT-based authentication using RS256, password hashing, AES-GCM encryption, and HMAC-based integrity verification.

## Key Features

### 1. Employee Management
- Create employee records.
- Retrieve employee information.
- Update employee details.
- Delete employee records.
- Filter and paginate employee data.

### 2. Workforce Analytics
- Department-wise employee analysis.
- Employee salary analysis.
- Workforce data aggregation.
- Structured JSON responses.
- PostgreSQL-based analytical queries.

### 3. Authentication and Security
- User registration and login.
- Secure password hashing.
- JWT-based authentication.
- RS256 asymmetric digital signatures.
- JWT signature and expiration validation.
- Protected API endpoints.
- AES-GCM employee data encryption.
- HMAC-based data integrity verification.

### 4. Database Management
- PostgreSQL integration.
- SQLAlchemy ORM.
- Flask-Migrate database migrations.
- Relational database models.
- Foreign key relationships.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | REST API framework |
| PostgreSQL | Relational database |
| SQLAlchemy | Object Relational Mapping |
| Flask-Migrate | Database migrations |
| PyJWT | JWT generation and validation |
| RS256 | Asymmetric digital signatures |
| Werkzeug | Password hashing |
| AES-GCM | Data encryption |
| HMAC | Data integrity verification |
| Postman | API testing |
| python-dotenv | Environment configuration |

## System Architecture

The application follows a **Modular Monolithic Architecture with Layered Separation of Responsibilities**.

This architecture separates request handling, business logic, data access, and database management into independent modules.

### Architecture Diagram

```text
              +----------------------+
              |     Client Layer     |
              |   Postman / Frontend |
              +----------+-----------+
                         |
                    HTTP Request
                         |
                         v
              +----------------------+
              |      Route Layer     |
              |  Flask REST Endpoints|
              |  Authentication      |
              +----------+-----------+
                         |
                         v
              +----------------------+
              |     Service Layer    |
              |     Business Logic   |
              | CRUD / Analytics     |
              +----------+-----------+
                         |
                         v
              +----------------------+
              |   Data Access Layer  |
              |    SQLAlchemy ORM    |
              | Models / Queries     |
              +----------+-----------+
                         |
                         v
              +----------------------+
              |    Database Layer    |
              |      PostgreSQL      |
              | Employees / Users    |
              | Departments / Reviews|
              +----------------------+
```

### Architecture Layers

| Layer | Responsibility |
|---|---|
| Client Layer | Sends API requests and receives responses |
| Route Layer | Handles API endpoints, authentication, and request processing |
| Service Layer | Implements business logic and analytical operations |
| Data Access Layer | Manages ORM models, queries, and relationships |
| Database Layer | Stores and manages relational data |

### Architectural Benefits
- Separation of concerns.
- Improved maintainability.
- Reusable business logic.
- Easier testing and debugging.
- Modular code organization.
- Better security management.

## Project Structure

```text
workforce-analytics-api/
│
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── database.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── employee.py
│   │   ├── department.py
│   │   └── performance.py
│   │
│   ├── routes/
│   │   ├── employee_routes.py
│   │   ├── analytics_routes.py
│   │   └── performance_routes.py
│   │
│   └── services/
│       ├── employee_service.py
│       └── analytics_service.py
│
├── tests/
│   └── test_api.py
│
├── migrations/
├── .env.example
├── .gitignore
├── requirements.txt
├── run.py
└── README.md
```

*Note: Update this tree to match your actual repository, including any authentication, encryption, or security modules.*

## Authentication Workflow

The API uses JWT-based authentication with RS256 digital signatures.

### Authentication Process

1. User submits registration details.
2. Password is hashed before database storage.
3. User submits login credentials.
4. Flask verifies the credentials.
5. The server generates a JWT using the RS256 private key.
6. The client receives the access token.
7. The client sends the token with protected API requests.
8. The server validates the token using the RS256 public key.
9. Authorized requests can access protected resources.

### Authentication Flow

```text
        User Login
             |
             v
     Verify Credentials
             |
             v
       Generate JWT
        (RS256)
             |
             v
       Return Token
             |
             v
     Client Sends Token
             |
             v
      JWT Validation
      (Public Key)
             |
             v
      Protected API
             |
             v
       JSON Response
```

### Example Authorization Header

```http
Authorization: Bearer <access_token>
```

**Security Note:** JWT signatures ensure token integrity but do not encrypt the token payload. Sensitive information should never be stored in JWT claims.

## Database Design

The application uses PostgreSQL as its relational database.

Core entities include:

- Employees
- Departments
- Users
- Performance Reviews

SQLAlchemy ORM manages database models and relationships, while Flask-Migrate manages database schema changes.

## Getting Started

### Prerequisites

Install the following:

- Python 3.12 or later.
- PostgreSQL.
- Git.
- Postman.

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/workforce-analytics-api.git
cd workforce-analytics-api
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

**Windows PowerShell**

```powershell
.\venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file using `.env.example` as a reference.

Example:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/workforce_db
SECRET_KEY=your_secret_key
```

Configure all additional JWT and encryption settings required by the application.

Never commit actual credentials, signing keys, or encryption keys.

### 6. Configure PostgreSQL

Create the application database:

```sql
CREATE DATABASE workforce_db;
```

Update the database connection string in your `.env` file.

### 7. Run Database Migrations

```bash
flask db upgrade
```

### 8. Start the Flask Application

```bash
python run.py
```

The application will be available at:

```text
http://127.0.0.1:5000
```

## API Testing

Postman is used to test API endpoints and verify HTTP responses.

### Example: Retrieve Employees

**Request**

```http
GET /api/employees
```

**Authorization**

```http
Authorization: Bearer <access_token>
```

**Expected successful response**

```http
200 OK
```

The API returns employee records in JSON format.

### Common HTTP Status Codes

| Status Code | Description |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 400 | Invalid request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Resource not found |
| 500 | Internal server error |

## Database Migrations

Flask-Migrate is used to manage database schema changes.

Common commands:

```bash
flask db init
flask db migrate -m "Initial migration"
flask db upgrade
```

## Security Considerations

- Passwords are stored as secure hashes.
- JWTs are digitally signed using RS256.
- Private signing keys are kept confidential.
- Token expiration is validated.
- Sensitive configuration is managed through environment variables.
- Employee data encryption uses AES-GCM.
- HMAC is used for data integrity verification.
- Production deployment should use HTTPS.

## Future Enhancements

- Role-Based Access Control (RBAC).
- Advanced workforce analytics.
- Employee performance trend analysis.
- Automated API testing using pytest.
- Docker containerization.
- CI/CD using GitHub Actions.
- Production deployment.
- Refresh token management.
- API rate limiting.

## Project Status

**Actively under development.**

## Learning Outcomes

This project demonstrates practical implementation and understanding of:

- Python backend development.
- RESTful API design.
- Flask application architecture.
- PostgreSQL and SQL.
- SQLAlchemy ORM.
- Database migrations.
- JWT authentication.
- RS256 digital signatures.
- Password hashing.
- Data encryption and integrity.
- API testing using Postman.
----------------------------
## API Documentation

The Workforce Analytics API includes 13 registered API operations covering
employee management, advanced employee queries, salary analytics,
department analytics, and performance ranking.

- [API Catalog and Route Reference](docs/Workforce_Analytics_API_Catalog.pdf)

The catalog includes HTTP methods, endpoints, operation purposes,
verification status, and upcoming API development.

## Author

Developed as a practical backend engineering and workforce analytics project.

---

*This project is intended for educational and portfolio demonstration purposes. Do not publish proprietary company code, confidential employee data, or internal credentials.*
