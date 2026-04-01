# taskflow-pro-2

> TaskFlow Pro 2: Project management with Kanban boards, Gantt charts, and team collaboration

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
PHP, Laravel, MongoDB, Redis

## 🏗️ Architecture
Three-tier architecture: PHP, Laravel backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/taskflow-pro-2
cd taskflow-pro-2

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
