# CosInterview - Docker Compose Setup

This project uses Docker Compose to run a full-stack application with:
- **Angular** - Frontend framework
- **NestJS** - Backend framework
- **PostgreSQL** - Database
- **Redis** - Caching layer

## Prerequisites

- Docker Desktop (or Docker Engine + Docker Compose)
- Git

## Project Structure

```
.
├── docker-compose.yml
├── backend/          # NestJS application
│   ├── Dockerfile
│   └── ...
├── frontend/         # Angular application
│   ├── Dockerfile
│   └── ...
└── README.md
```

## Getting Started

### 1. Clone/Setup Project Structure

Make sure you have:
- `backend/` directory with your NestJS application
- `frontend/` directory with your Angular application

### 2. Start All Services

```bash
docker-compose up -d
```

This will start all services:
- PostgreSQL on port `5432`
- Redis on port `6379`
- NestJS API on port `3000`
- Angular app on port `4200`

### 3. View Logs

```bash
# View all logs
docker-compose logs -f

# View specific service logs
docker-compose logs -f nestjs
docker-compose logs -f angular
docker-compose logs -f postgres
docker-compose logs -f redis
```

### 4. Stop Services

```bash
docker-compose down
```

To also remove volumes (database data):

```bash
docker-compose down -v
```

## Service URLs

- **Angular Frontend**: http://localhost:4200
- **NestJS API**: http://localhost:3000
- **PostgreSQL**: localhost:5432
- **Redis**: localhost:6379

## Environment Variables

### Backend (NestJS)

The backend service uses these environment variables:
- `DATABASE_HOST=postgres`
- `DATABASE_PORT=5432`
- `DATABASE_USER=postgres`
- `DATABASE_PASSWORD=postgres`
- `DATABASE_NAME=cosinterview_db`
- `REDIS_HOST=redis`
- `REDIS_PORT=6379`
- `PORT=3000`

### Frontend (Angular)

The frontend service uses:
- `API_URL=http://localhost:3000`
- `NODE_ENV=development`

You can modify these in the `docker-compose.yml` file or create `.env` files for each service.

## Database Access

To connect to PostgreSQL from your host machine:
- **Host**: localhost
- **Port**: 5432
- **Username**: postgres
- **Password**: postgres
- **Database**: cosinterview_db

## Redis Access

To connect to Redis from your host machine:
- **Host**: localhost
- **Port**: 6379

## Development Tips

1. **Hot Reload**: Both Angular and NestJS are configured with hot reload via volume mounts
2. **Database Persistence**: PostgreSQL data is persisted in a Docker volume
3. **Network**: All services are on the same Docker network (`app-network`) and can communicate using service names

## Troubleshooting

### Services won't start
- Check if ports 3000, 4200, 5432, and 6379 are available
- Run `docker-compose down -v` and try again

### Database connection issues
- Ensure PostgreSQL service is healthy before NestJS starts
- Check environment variables in `docker-compose.yml`

### Frontend can't connect to backend
- Verify `API_URL` environment variable
- Check if NestJS is running and accessible

## Commands Reference

```bash
# Build and start services
docker-compose up -d --build

# Rebuild specific service
docker-compose build nestjs
docker-compose build angular

# Restart specific service
docker-compose restart nestjs

# Stop services
docker-compose stop

# Remove containers
docker-compose down

# View service status
docker-compose ps
```

