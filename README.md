# Experiment 10: CRUD Operations on Database using Node.js + Express.js Backend

This project demonstrates how to perform CRUD operations (Create, Read, Update, Delete) using Node.js, Express.js, and MongoDB.

## Objective

- Build REST APIs using Node.js and Express.js
- Connect backend with MongoDB database
- Perform Create, Read, Update, Delete operations
- Test APIs using Postman
- Understand backend routing and controllers

## Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- Postman

## Project Structure

experiment10/
|- server.js
|- .env
|- package.json
|- models/
|  |- Student.js
|- routes/
|  |- studentRoutes.js
|- README.md

## Installation and Run

1. Open terminal in the project folder.
2. Install dependencies:

   npm install

3. Ensure MongoDB is running locally.
4. Start server in development mode:

   npm run dev

Server URL:

http://localhost:5000

## API Endpoints

Base URL: http://localhost:5000/api/students

### 1) Create Record

- Method: POST
- Endpoint: /api/students
- Body (JSON):

{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "course": "BCA"
}

### 2) Read All Records

- Method: GET
- Endpoint: /api/students

### 3) Read Single Record

- Method: GET
- Endpoint: /api/students/:id

### 4) Update Record

- Method: PUT
- Endpoint: /api/students/:id
- Body (JSON example):

{
  "name": "Rahul Sharma",
  "email": "rahul@gmail.com",
  "course": "MCA"
}

### 5) Delete Record

- Method: DELETE
- Endpoint: /api/students/:id

## Required Screenshots Checklist

Capture these screenshots for submission:

- MongoDB Connected message in terminal
- Create Record API success response (Postman)
- Read All Records API response (Postman)
- Update Record API success response (Postman)
- Delete Record API success response (Postman)
- Database collection view in MongoDB Compass / shell

## Notes for Submission

- This backend fulfills all CRUD requirements for Experiment 10.
- Tested endpoints can be attached as Postman screenshots.
- Submit your details before deadline: 24 April.
