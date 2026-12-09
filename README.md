# Employee Management – CI/CD with Jenkins & Docker

A full-stack Employee Management application with an automated Jenkins CI/CD pipeline.

## Tech Stack
- Frontend: React (Vite)
- Backend: Spring Boot (Java 21)
- Database: MySQL 8
- DevOps: Jenkins, Docker, Docker Compose, AWS EC2, Git/GitHub

## CI/CD Pipeline (Jenkinsfile)
1. Checkout code from GitHub
2. Build backend (Maven)
3. Build frontend (npm)
4. Build Docker images for frontend and backend
5. Deploy containers (backend on port 8081, frontend on port 80)

## Run the database
1. Copy `.env.example` to `.env` and set your own passwords
2. Run: `docker compose up -d`

## Notes
DB credentials are not stored in the repo. Jenkins reads them from a credential named `mysql-creds`.
