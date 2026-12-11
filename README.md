# Sport.ba

A full-stack sports league and facility management platform developed by a student team for the Software Engineering course at the Faculty of Electrical Engineering, University of Sarajevo.

## Portfolio demo

[Open Sport.ba](https://sportba-portfolio.onrender.com)

The demo includes a sample league, teams, fixtures, and results. Email and match predictions are unavailable in the public demo. The first visit may take a moment while the free service starts.

Render runs the React frontend and Express API together in a Docker container from the `portfolio-demo` branch. The demo uses its own Neon PostgreSQL database and Render Redis instance. The [original team deployment on Railway](https://sportmanager-frontend-production.up.railway.app/) is no longer reachable.

## Key features

- Manage teams, leagues, fixtures, results, and standings.
- Browse facilities, book time slots, and reserve individual or group training.
- Receive real-time notifications and export PDF reports.
- Manage users and permissions for the different roles.
- Request match predictions through a separate FastAPI service.

## Tech stack

### Frontend

- React 19 and Vite
- React Router, TanStack Query, Axios
- Tailwind CSS, Framer Motion
- Vitest and Testing Library

### Backend

- Node.js and Express
- PostgreSQL with Prisma ORM
- JWT authentication, bcrypt, Zod validation
- Socket.IO for real-time updates
- Redis and Bull/BullMQ for background work
- Jest and Supertest

### AI and infrastructure

- Python and FastAPI prediction service
- Docker and Docker Compose
- Nginx reverse proxy
- Railway/Render deployment configuration

## Repository structure

```text
SI---Grupa-6/
├── Projekat/
│   ├── frontend/       React client
│   ├── backend/        Express API, Prisma schema, and tests
│   ├── ai-service/     FastAPI prediction service
│   ├── nginx/          Reverse-proxy configuration
│   └── docker-compose.yml
├── Sprint1/ ... Sprint11/
│                       Planning, architecture, testing, reviews, and release documentation
└── README.md
```

## Getting started with Docker

### Prerequisites

- Docker
- Docker Compose

1. Move into the application directory:

```bash
cd Projekat
```

2. Create the required local environment files from the provided examples:

```bash
cp backend/.env.example backend/.env
cp ai-service/.env.example ai-service/.env
```

Set `DATABASE_URL` in both files to point to the Compose database service (`db`). Set `JWT_SECRET` and `FRONTEND_URL` in the backend file. Email configuration is optional.

3. Start the stack:

```bash
docker compose up --build
```

The default local endpoints are:

- Frontend: [http://localhost](http://localhost)
- Backend API: [http://localhost:3000](http://localhost:3000)
- AI service: [http://localhost:8000](http://localhost:8000)

## Local development

### Backend

```bash
cd Projekat/backend
npm install
npx prisma generate
npx prisma migrate dev
npm run dev
```

### Frontend

```bash
cd Projekat/frontend
npm install
npm run dev
```

PostgreSQL and Redis must be available, and the backend environment variables must point to them.

## Testing

Backend tests:

```bash
cd Projekat/backend
npm test
npm run test:coverage
```

Frontend tests:

```bash
cd Projekat/frontend
npm test
```

## Team

Developed by Group 6 for the Software Engineering course. The sprint folders document the team's decisions, testing, and releases.
