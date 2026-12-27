# E-commerce Backend API

NestJS + MongoDB/Mongoose REST API for the ING3 Backend Web Development project.

## Team

- Mohamed Rayen Laimich — ING3A
- Gharbi Zied — ING3A

## Technologies

- NestJS
- MongoDB Atlas
- Mongoose
- Swagger
- Postman

## Installation

```bash
npm install --legacy-peer-deps
```

## Environment variables

Create a local `.env` file (never commit it):

```
PORT=3000
MONGODB_URI=your_mongodb_connection_string
```

## Run

```bash
npm run start:dev
```

## Swagger

http://localhost:3000/api

## Users routes

| Method | Route      | Description      |
| ------ | ---------- | ---------------- |
| POST   | /users     | Create a user    |
| GET    | /users/:id | Get a user by id |

## Postman

Import `postman_collection.json` into Postman to test all routes.
