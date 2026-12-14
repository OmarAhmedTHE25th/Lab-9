# Lab 9 - Course Management API

Udemy-style Course Management REST API built with Node.js, Express.js, Express Router, and MongoDB (Mongoose).

## Project Structure

```
.
├── server.js
├── routes/
│   └── courseRouter.js
├── models/
│   └── Course.js
├── .env.example
└── package.json
```

## Setup

```bash
npm install
cp .env.example .env
# Update MONGODB_URI in .env with your MongoDB connection string
npm start
```

## API Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `POST` | `/api/courses` | Create a new course |
| `GET` | `/api/courses` | Get all courses (optional `?category=...`) |
| `GET` | `/api/courses/:id` | Get a single course by ID |
| `PUT` | `/api/courses/:id` | Update a course by ID |
| `DELETE` | `/api/courses/:id` | Delete a course by ID |
