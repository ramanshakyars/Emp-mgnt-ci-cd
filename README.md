# Employee Management App

A simple CRUD application for practicing DevOps and CI/CD concepts.

## Project Structure

- frontend/: React 19 + Vite + Material UI application
- backend/: Spring Boot 3 + Java 17 + MongoDB API

## Prerequisites

- Java 17+
- Maven 3.8+
- Node.js 18+
- MongoDB running locally on port 27017

## Backend Setup

1. Start MongoDB locally.
2. From the backend directory, run:
   ```bash
   mvn spring-boot:run
   ```
3. The API will be available at http://localhost:8080.

## Frontend Setup

1. From the frontend directory, run:
   ```bash
   npm install
   npm run dev
   ```
2. Open http://localhost:5173.

## Login Credentials

- Email: admin@example.com
- Password: admin123

## Notes

- This project intentionally keeps the business logic simple.
- Docker, CI/CD, and deployment files are intentionally not included.
