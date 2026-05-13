# Backend Ledger System

A secure ledger-based banking backend system built using Node.js, Express.js, and MongoDB. The project implements account management, balance tracking, and transactional fund transfer workflows using immutable ledger entries and idempotent transaction handling.

## Features

* JWT-based Authentication & Authorization
* Secure User Registration and Login
* Token Blacklisting for Logout Handling
* Account Creation and Balance Management
* Immutable Double-Entry Ledger System
* Idempotent Transaction Processing
* MongoDB Session-Based Transactions
* Dynamic Balance Computation using Aggregation Pipelines
* Email Notifications for Registration and Transactions
* RESTful API Architecture
* Middleware-Based Route Protection

---

# Tech Stack

## Backend

* Node.js
* Express.js

## Database

* MongoDB
* Mongoose

## Authentication & Security

* JWT (JSON Web Tokens)
* bcrypt
* Token Blacklisting

## Additional Services

* Nodemailer

---

# Project Architecture

The project follows a modular backend architecture:

```bash
src/
│
├── controllers/
├── models/
├── routes/
├── middleware/
├── services/
├── config/
└── app.js
```

---

# Core Backend Concepts Implemented

## 1. Ledger-Based Banking Architecture

Instead of storing balances directly in the account model, balances are dynamically computed from immutable CREDIT and DEBIT ledger entries.

This ensures:

* Auditability
* Transaction history integrity
* Accurate balance derivation
* Safer financial transaction handling

---

## 2. Idempotent Transactions

Every transaction requires an `idempotencyKey`.

This prevents duplicate transaction execution in cases like:

* Network retries
* Client refreshes
* Duplicate API requests

---

## 3. MongoDB Transactions & Sessions

MongoDB sessions are used to ensure atomic transaction execution.

Transaction Flow:

1. Validate request
2. Validate idempotency key
3. Verify account status
4. Compute sender balance
5. Create pending transaction
6. Create debit ledger entry
7. Create credit ledger entry
8. Mark transaction completed
9. Commit transaction session
10. Send notification email

---

## 4. Immutable Ledger Entries

Ledger entries cannot be modified or deleted.

Mongoose middleware hooks are used to prevent:

* updateOne
* deleteOne
* findOneAndUpdate
* deleteMany
* updateMany

This mimics real-world accounting systems where ledger records remain immutable.

---

# API Endpoints

## Authentication Routes

| Method | Endpoint             | Description   |
| ------ | -------------------- | ------------- |
| POST   | `/api/auth/register` | Register user |
| POST   | `/api/auth/login`    | Login user    |
| POST   | `/api/auth/logout`   | Logout user   |

---

## Account Routes

| Method | Endpoint                           | Description         |
| ------ | ---------------------------------- | ------------------- |
| POST   | `/api/accounts/`                   | Create account      |
| GET    | `/api/accounts/`                   | Get user accounts   |
| GET    | `/api/accounts/balance/:accountId` | Get account balance |

---

## Transaction Routes

| Method | Endpoint                                 | Description       |
| ------ | ---------------------------------------- | ----------------- |
| POST   | `/api/transactions/`                     | Transfer funds    |
| POST   | `/api/transactions/system/initial-funds` | Add initial funds |

---

# Database Models

## User Model

* Name
* Email
* Password

## Account Model

* User Reference
* Status
* Currency

## Transaction Model

* From Account
* To Account
* Amount
* Status
* Idempotency Key

## Ledger Model

* Account Reference
* Transaction Reference
* Amount
* CREDIT / DEBIT Type

## Blacklisted Token Model

* Token Storage
* Automatic TTL Expiration

---

# Security Features

* JWT Authentication
* Route Protection Middleware
* Token Blacklisting
* Password Hashing
* Immutable Ledger Protection
* Account Status Validation
* Duplicate Transaction Prevention

---

# Installation & Setup

## Clone Repository

```bash
git clone https://github.com/nishant-kumar-5173/Backend-Ledger-system.git
cd Backend-Ledger-system
```

## Install Dependencies

```bash
npm install
```

## Environment Variables

Create a `.env` file:

```env
PORT=3000
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
EMAIL_USER=your_email
EMAIL_PASS=your_password
```

## Run Server

```bash
npm start
```

---

# Learning Outcomes

Through this project, I learned:

* Backend system architecture
* REST API design
* Authentication & Authorization
* MongoDB transactions
* Ledger-based financial systems
* Idempotency handling
* Aggregation pipelines
* Middleware architecture
* Mongoose schema design
* Secure backend development

---

# Future Improvements

* Rate Limiting
* Dockerization
* Redis Caching
* Unit & Integration Testing
* Microservices Architecture
* Transaction Reversal Workflow
* API Documentation using Swagger
* CI/CD Integration

---

# Author

Nishant Kumar

GitHub: [https://github.com/nishant-kumar-5173](https://github.com/nishant-kumar-5173)
