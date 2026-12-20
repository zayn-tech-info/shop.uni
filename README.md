# Shop.Uni

A campus marketplace built with a separate frontend and backend, where students can create accounts and list items for sale. It is the early version of the marketplace work that later grew into Shopydash.

## Features

- User accounts with hashed passwords (bcrypt) and JWT authentication in cookies
- Product listings with image uploads through Cloudinary
- Email notifications with Nodemailer
- Hardened API: Helmet headers, rate limiting, XSS and parameter-pollution protection, CORS, and cookie parsing
- Request logging with Morgan and environment-based configuration

## Tech stack

- Frontend: React (in `frontend/`)
- Backend: Node.js, Express (in `backend/`)
- Database: MongoDB with Mongoose
- Media: Cloudinary
- Email: Nodemailer

## How it works

The React client calls the Express REST API for accounts and listings. The API validates and sanitizes input, stores data in MongoDB, uploads listing images to Cloudinary, and sends account emails through Nodemailer.

## Getting started

Backend:

```bash
cd backend
npm install
npm run dev
```

Configure the database connection, JWT secret, Cloudinary, and email credentials in a `.env` file in `backend/`.

Frontend:

```bash
cd frontend
npm install
npm run dev
```
