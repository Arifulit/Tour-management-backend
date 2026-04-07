# PH Tour Management System Backend

An enterprise-ready backend API for a tour management platform. This project is built with Node.js, Express, TypeScript, MongoDB, Redis, Passport, Cloudinary, and SSLCommerz to support tour discovery, booking, authentication, file uploads, email workflows, and payment processing.

## Overview

The application provides a modular REST API for managing users, tours, divisions, bookings, OTP-based verification, payment flows, and dashboard statistics. It also includes Google OAuth login, JWT-based authentication, Redis integration, and a structured error-handling layer.

## Features

- User registration, authentication, and role-based access control
- Google OAuth and local passport authentication
- Tour, division, and booking management
- OTP flow for secure verification and password recovery
- SSLCommerz payment integration
- Cloudinary-based image upload and deletion
- Redis connection for fast session/cache workflows
- Zod request validation with centralized error handling
- Super admin seeding on startup

## Tech Stack

- Runtime: Node.js
- Language: TypeScript
- Framework: Express.js
- Database: MongoDB with Mongoose
- Authentication: Passport, JWT, bcryptjs
- File Storage: Cloudinary, Multer
- Cache / Session Support: Redis, express-session
- Email: Nodemailer
- Validation: Zod
- Payments: SSLCommerz

## Project Structure

```
src/
  app/
    config/
    errorHelpers/
    helpers/
    interfaces/
    middlewares/
    modules/
    routes/
    utils/
  app.ts
  server.ts
```

## Prerequisites

- Node.js 18 or later
- MongoDB database
- Redis instance
- Cloudinary account
- Google OAuth credentials
- SSLCommerz merchant credentials
- SMTP credentials for email delivery

## Installation

```bash
git clone <your-repo-url>
cd ph-tour-management-system-backend
npm install
```

## Environment Variables

Create a `.env` file in the project root and configure the following values:

```env
PORT=5000
NODE_ENV=development
DB_URL=mongodb://127.0.0.1:27017/ph-tour-management

BCRYPT_SALT_ROUND=12
JWT_ACCESS_SECRET=your-access-secret
JWT_ACCESS_EXPIRES=1d
JWT_REFRESH_SECRET=your-refresh-secret
JWT_REFRESH_EXPIRES=30d

SUPER_ADMIN_EMAIL=admin@example.com
SUPER_ADMIN_PASSWORD=admin-password

GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GOOGLE_CALLBACK_URL=http://localhost:5000/api/v1/auth/google/callback
EXPRESS_SESSION_SECRET=your-session-secret
FRONTEND_URL=http://localhost:5173

SSL_STORE_ID=your-store-id
SSL_STORE_PASS=your-store-password
SSL_PAYMENT_API=https://sandbox.sslcommerz.com/gwprocess/v4/api.php
SSL_VALIDATION_API=https://sandbox.sslcommerz.com/validator/api/validationserverAPI.php
SSL_SUCCESS_FRONTEND_URL=http://localhost:5173/payment/success
SSL_FAIL_FRONTEND_URL=http://localhost:5173/payment/fail
SSL_CANCEL_FRONTEND_URL=http://localhost:5173/payment/cancel
SSL_SUCCESS_BACKEND_URL=http://localhost:5000/api/v1/payment/success
SSL_FAIL_BACKEND_URL=http://localhost:5000/api/v1/payment/fail
SSL_CANCEL_BACKEND_URL=http://localhost:5000/api/v1/payment/cancel
SSL_IPN_URL=http://localhost:5000/api/v1/payment/ipn

CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-cloudinary-api-key
CLOUDINARY_API_SECRET=your-cloudinary-api-secret

SMTP_USER=your-smtp-user
SMTP_PASS=your-smtp-password
SMTP_PORT=587
SMTP_HOST=smtp.gmail.com
SMTP_FROM=no-reply@example.com

REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_USERNAME=default
REDIS_PASSWORD=your-redis-password
```

## Available Scripts

```bash
npm run dev      # Start the server in development mode
npm run build    # Compile TypeScript into dist/
npm start        # Run the production build
npm run lint     # Run ESLint on the src directory
```

## Running the Project

### Development

```bash
npm run dev
```

### Production

```bash
npm run build
npm start
```

## API Modules

The API is mounted under `/api/v1` and includes the following modules:

- `/auth` - login, registration, Google OAuth, password reset
- `/user` - user management and profile operations
- `/tour` - tour CRUD and tour-related workflows
- `/division` - division management
- `/booking` - booking creation and management
- `/payment` - payment lifecycle and callbacks
- `/otp` - OTP generation and verification
- `/stats` - dashboard and reporting statistics

## Main Integrations

- MongoDB for persistent data storage
- Redis for fast access and session-related workflows
- Cloudinary for image hosting
- SSLCommerz for online payment processing
- Google OAuth for social login
- Nodemailer for email delivery

## Postman Collection

A ready-made Postman collection is included in the repository:

- Backend PH Tour Management APIs.postman_collection.json

Import it into Postman to explore and test the endpoints quickly.

## Notes

- The server starts by connecting to Redis, connecting to MongoDB, and seeding the super admin account.
- Validation and error handling are centralized to keep API responses consistent.
- Make sure all required environment variables are present before running the app.

## License

ISC