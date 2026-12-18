# Secure Communication Platform

A full-stack communication application designed to provide user authentication, real-time messaging, and secure file handling using modern web technologies and cryptographic techniques.

## Overview

The Secure Communication Platform combines a React frontend with a FastAPI backend to provide a communication environment with authentication, messaging, and encryption-related functionality.

The application uses a hybrid encryption approach that combines AES-GCM symmetric encryption with RSA-OAEP asymmetric encryption.

## Features

- **User Authentication**: User registration, login, and JWT-based authentication.
- **User Management**: User profiles and user discovery.
- **Messaging**: Conversation and message management.
- **Real-Time Communication**: WebSocket-based communication.
- **Hybrid Encryption**: AES-256-GCM for message encryption and RSA-OAEP for AES key protection.
- **Secure File Handling**: Dedicated file-management API and frontend cryptographic modules.
- **Database Management**: SQLAlchemy ORM and Alembic database migrations.
- **Protected Routes**: Authentication-based frontend route protection.

## Technology Stack

| Component | Technologies |
| --- | --- |
| Frontend | React 19, Vite |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL, SQLAlchemy |
| Authentication | JWT, Argon2 |
| Encryption | AES-GCM, RSA-OAEP, Python Cryptography |
| Real-Time Communication | WebSockets |
| Database Migrations | Alembic |
| HTTP Client | Axios |
| Deployment Configuration | Netlify |

## Project Structure

```text
Secure-Communication-Platform/
│
├── backend/
│   ├── app/
│   │   ├── api/        # API routes
│   │   ├── auth/       # Authentication utilities
│   │   ├── core/       # Application configuration
│   │   ├── database/   # Database connection
│   │   ├── models/     # Database models
│   │   ├── schemas/    # Request and response schemas
│   │   └── services/   # Business logic and cryptography
│   ├── alembic/        # Database migrations
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/ # Reusable UI components
│   │   ├── contexts/   # Application contexts
│   │   ├── crypto/     # Encryption modules
│   │   ├── layouts/    # Layouts and protected routes
│   │   ├── pages/      # Application pages
│   │   └── services/   # API communication
│   └── package.json
│
├── netlify.toml
└── README.md
```

## Getting Started

### Prerequisites

Install the following before running the application:

- Python 3.10 or later
- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/rakeshmeesala95536-svg/Secure-Communication-Platform.git
cd Secure-Communication-Platform
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend directory.

Configure the following variables with your own local PostgreSQL credentials and a securely generated secret key:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/database_name
SECRET_KEY=your_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
ENCRYPTED_FILE_STORAGE_DIR=encrypted_uploads
```

Do not commit `.env` files or expose secret keys and database credentials.

### 4. Run the Backend

From the backend directory:

```bash
uvicorn app.main:app --reload
```

Backend API:
http://127.0.0.1:8000

Interactive API documentation:
http://127.0.0.1:8000/docs

Configure the PostgreSQL database and apply the required Alembic migrations before using database-dependent features.

### 5. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file in the frontend directory:

```env
VITE_API_URL=http://127.0.0.1:8000
```

Start the development server:

```bash
npm run dev
```

Frontend development server:
http://localhost:5173

## Encryption Approach

The application contains the following cryptographic components:

- **AES-256-GCM**: Encrypts and decrypts message content using a symmetric key.
- **RSA-OAEP**: Protects AES keys using asymmetric encryption.
- **Hybrid Encryption**: Encrypts message content with AES and encrypts the AES key for the sender and receiver using their public keys.
- **Key Management**: Frontend modules manage the storage and retrieval of cryptographic keys.

These describe the implemented cryptographic mechanisms, not an independent security audit or guarantee of end-to-end security.

## API Overview

The backend contains API modules for:

- Authentication
- User management
- Chat and conversations
- Real-time communication
- File handling

The API also provides a health-check endpoint at `/health`.

## Future Improvements

- Add comprehensive automated testing.
- Improve error handling and application monitoring.
- Strengthen key backup and recovery workflows.
- Add security testing and independent cryptographic review.
- Improve deployment and production configuration.
- Expand documentation and API examples.

## Acknowledgement

This repository is based on the original Secure Communication Platform project by [Nikilsai](https://github.com/Nikilsai/Secure-Communication-Platform).

This repository has been separately initialized and maintained. Refer to the original project and its license for source attribution and usage terms.
