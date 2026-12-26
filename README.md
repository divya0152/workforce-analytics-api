# Workforce Analytics API

A secure and modular RESTful API built using Flask and PostgreSQL to manage employee information, analyze workforce data, and implement enterprise-oriented authentication and data security mechanisms.

## Overview

The Workforce Analytics API is a backend application designed to manage organizational workforce data and provide analytical insights through RESTful endpoints.

The project combines employee management, relational database operations, workforce analytics, and secure authentication in a modular architecture.

## Key Features

### Employee Management
- Create, retrieve, update, and delete employee records
- Manage employee information using RESTful APIs
- Support pagination for efficient data retrieval
- Organize employees through relational database models

### Workforce Analytics
- Department-wise employee analysis
- Employee salary and workforce data aggregation
- Data retrieval using PostgreSQL queries
- Structured analytical responses in JSON format

### Authentication and Security
- Secure user registration and login
- Password hashing
- JWT-based authentication
- RS256 asymmetric digital signatures
- Public-key-based JWT signature verification
- Protected API endpoints
- Employee data encryption using AES-GCM
- HMAC-based data integrity protection

### Database Management
- PostgreSQL integration
- SQLAlchemy ORM
- Flask-Migrate database migrations
- Relational database models
- Database schema version management

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | REST API framework |
| PostgreSQL | Relational database |
| SQLAlchemy | Object-relational mapping |
| Flask-Migrate | Database migrations |
| JWT | Token-based authentication |
| RS256 | Digital signature algorithm |
| AES-GCM | Data encryption |
| HMAC | Data integrity verification |
| Postman | API testing |
| python-dotenv | Environment configuration |

## Project Architecture

The application follows a modular architecture that separates routing, business logic, database configuration, and data models.

```text
workforce-analytics-api/
│
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── database.py
│   │
│   ├── models/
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
├── .env.example
├── .gitignore
├── requirements.txt
├── run.py
└── README.md
```

The structure may evolve as additional authentication, security, and testing modules are introduced.

## Authentication Workflow

1. A user registers with their credentials.
2. The password is hashed before being stored in PostgreSQL.
3. The user submits login credentials.
4. The server verifies the password.
5. The server generates an RS256-signed JWT using a private key.
6. The client sends the JWT in the Authorization header.
7. The server verifies the signature using the public key.
8. Authorized requests can access protected resources.

```text
User Login
    │
    ▼
Verify Credentials
    │
    ▼
Generate RS256 JWT
    │
    ▼
Send Bearer Token
    │
    ▼
Validate Signature and Expiration
    │
    ▼
Access Protected API
```

### Example Authorization Header

```http
Authorization: Bearer <access_token>
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/workforce-analytics-api.git
cd workforce-analytics-api
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

Create a `.env` file using `.env.example` as a reference.

```env
DATABASE_URL=postgresql://username:password@localhost:5432/workforce_db
SECRET_KEY=replace_with_a_secure_secret
```

Use your local database credentials and configure the additional encryption and JWT settings required by your implementation. Never commit real credentials or private keys.

### 6. Configure the database

```bash
flask db upgrade
```

### 7. Run the application

```bash
python run.py
```

The API runs locally at:

```text
http://127.0.0.1:5000
```

## API Testing

API endpoints can be tested using Postman.

For protected endpoints:

1. Authenticate using the login endpoint.
2. Copy the generated access token.
3. Select Bearer Token authorization in Postman.
4. Send the request with the access token.
5. Verify the response and HTTP status code.

### Example Protected Endpoint

```http
GET /api/employees
```

Authorization:

```http
Bearer <access_token>
```

Expected successful response:

```http
200 OK
```

### Common HTTP Status Codes

| Status code | Description |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 400 | Invalid request |
| 401 | Missing, invalid, or expired authentication |
| 403 | Insufficient permissions |
| 404 | Resource not found |
| 500 | Internal server error |

## Security Considerations

- Passwords are hashed before database storage.
- JWTs are signed using the RS256 algorithm.
- Private signing keys are not exposed to clients.
- Token expiration is validated.
- Sensitive configuration is stored using environment variables.
- Confidential employee information must not be included in public repositories.
- HTTPS is required for secure production deployment.

JWT signing protects token integrity but does not encrypt its payload.

## Future Enhancements

- Role-Based Access Control (RBAC)
- Advanced workforce analytics
- Employee performance trend analysis
- Workforce dashboards
- Automated testing using pytest
- Docker containerization
- CI/CD using GitHub Actions
- Production deployment
- Refresh token management

## Project Status

Actively under development.

## Learning Objectives

This project demonstrates practical experience in:

- REST API design
- Flask backend development
- PostgreSQL database management
- Object-relational mapping
- Authentication and authorization
- Cryptographic security
- Modular software architecture
- API testing and debugging

## Author

Developed as a practical backend engineering and workforce analytics project.
