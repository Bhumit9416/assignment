# ProDash — Professional Business Management Platform

A modern, sleek full-stack inventory and order management system built with **FastAPI**, **React**, **PostgreSQL**, and **Docker**. Featuring a professional dark theme UI with intuitive analytics and real-time data management.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.11 + FastAPI + SQLAlchemy |
| Frontend | React 18 + React Query + Recharts |
| Database | PostgreSQL 15 |
| Containerization | Docker + Docker Compose |

---

## 🎨 Features & Highlights

### Design & UX
- ✨ **Professional Dark Theme** — Modern, eye-friendly interface with gradient accents
- 🎯 **Intuitive Navigation** — Smooth sidebar navigation with active state indicators
- 📊 **Interactive Dashboard** — Real-time analytics with beautiful stat cards
- ⚡ **Smooth Animations** — Polished hover effects and transitions
- 📱 **Responsive Layout** — Works seamlessly on different screen sizes

### Business Rules Implemented
- ✅ Unique product SKUs enforced at DB + API level
- ✅ Unique customer emails enforced at DB + API level
- ✅ Inventory validation before order creation
- ✅ Automatic stock reduction when orders are placed
- ✅ Stock restoration when orders are deleted
- ✅ Orders CANNOT be created when stock is insufficient

### API Endpoints
- `GET/POST /products/` — List & create products
- `GET/PUT/DELETE /products/{id}` — Manage individual products
- `PATCH /products/{id}/stock` — Adjust stock levels
- `GET/POST /customers/` — List & create customers
- `GET/PUT/DELETE /customers/{id}` — Manage individual customers
- `GET/POST /orders/` — List & create orders
- `GET/DELETE /orders/{id}` — View & delete orders
- `PATCH /orders/{id}/status` — Update order status
- `GET /dashboard/stats` — Aggregated stats
- `GET /health` — Health check

---

## 🚀 Quick Start (Docker Compose)

```bash
# 1. Clone the repo
git clone <your-repo-url>
cd assignment

# 2. Environment variables are pre-configured in .env
# (credentials ready to use)

# 3. Build and run with Docker
docker compose up --build

# 4. Access ProDash
# Frontend   → http://localhost:8080
# Backend    → http://localhost:8000
# API Docs   → http://localhost:8000/docs
# Database   → localhost:5432
```

---

## 🔐 Default Credentials & Access

### Database (PostgreSQL)
```
Host: localhost
Port: 5432
POSTGRES_DB=inventory_db
POSTGRES_USER=inventory_user
POSTGRES_PASSWORD=your_secure_password_here
```

### Backend API
```
URL: http://localhost:8000
Swagger Docs: http://localhost:8000/docs
Health Check: http://localhost:8000/health
```

### Frontend - ProDash
```
URL: http://localhost:8080
API Endpoint: http://localhost:8000
```

### 📊 Docker Services Status
All services auto-start with `docker compose up --build`:

| Service | Container | Port | Status |
|---------|-----------|------|--------|
| **Database** | inventory_db | 5432 | ✅ Running |
| **Backend** | inventory_backend | 8000 | ✅ Running |
| **Frontend** | inventory_frontend | 8080 | ✅ Running |

---

## Local Development (Without Docker)

### Backend
```bash
cd backend
pip install -r requirements.txt
export DATABASE_URL="postgresql://inventory_user:Bhumit123@localhost:5432/inventory_db"
uvicorn main:app --reload --port 8000
```

### Frontend
```bash
cd frontend
npm install --legacy-peer-deps
REACT_APP_API_URL=http://localhost:8000 npm start
# Runs on http://localhost:3000
```

---

## Environment Configuration

All configuration is stored in `.env` file:

```env
# Database
POSTGRES_DB=inventory_db
POSTGRES_USER=inventory_user
POSTGRES_PASSWORD=Bhumit123

# Backend
DATABASE_URL=postgresql://inventory_user:Bhumit123@db:5432/inventory_db

# Frontend
REACT_APP_API_URL=http://localhost:8000
```

---

## Testing the Application

### 1. Test Backend API
```bash
# Health Check
curl http://localhost:8000/health

# Swagger UI (Interactive)
# Open: http://localhost:8000/docs

# Get Products
curl http://localhost:8000/products/

# Get Customers
curl http://localhost:8000/customers/

# Get Orders
curl http://localhost:8000/orders/

# Dashboard Stats
curl http://localhost:8000/dashboard/stats
```

### 2. Test Frontend
- Open http://localhost:8080 in browser
- Navigate through Dashboard, Products, Customers, Orders pages
- Test CRUD operations

### 3. Database Connection
```bash
# Connect to PostgreSQL
psql -h localhost -U inventory_user -d inventory_db
# Password: Bhumit123
```

---

## Stopping Docker Services

```bash
# Stop all containers
docker compose down

# Stop and remove volumes (wipe database)
docker compose down -v

# View logs
docker compose logs -f

# Check running containers
docker ps
```

---

## Deployment Guide

### Backend → Render.com (Free)

1. Push backend folder to GitHub
2. Create new **Web Service** on Render
3. Set **Build Command**: `pip install -r requirements.txt`
4. Set **Start Command**: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Add environment variable: `DATABASE_URL` → your Render PostgreSQL URL
6. Add **PostgreSQL** database on Render (free tier)

### Frontend → Vercel / Netlify (Free)

**Vercel:**
```bash
npm install -g vercel
cd frontend
REACT_APP_API_URL=https://your-backend.onrender.com npm run build
vercel --prod
```

**Netlify:**
1. Set build command: `npm run build`
2. Set publish directory: `build`
3. Add env var: `REACT_APP_API_URL=https://your-backend.onrender.com`

### Docker Hub

```bash
# Build and push backend image
docker build -t yourdockerhub/inventory-backend:latest ./backend
docker push yourdockerhub/inventory-backend:latest

# Build and push frontend image
docker build \
  --build-arg REACT_APP_API_URL=https://your-backend-url \
  -t yourdockerhub/inventory-frontend:latest ./frontend
docker push yourdockerhub/inventory-frontend:latest
```

---

## API Documentation

ProDash comes with interactive API documentation. After starting the backend, visit:

- **Swagger UI** (Interactive): http://localhost:8000/docs
- **ReDoc** (Alternative View): http://localhost:8000/redoc
- **Health Check**: http://localhost:8000/health

---

## Project Structure

```
assignment/
├── backend/                    # FastAPI Backend
│   ├── main.py                # API routes & app
│   ├── models.py              # Database models
│   ├── schemas.py             # Request/response schemas
│   ├── crud.py                # Database operations
│   ├── database.py            # DB connection
│   ├── requirements.txt       # Python dependencies
│   └── Dockerfile             # Container config
├── frontend/                   # React + Vite Frontend (ProDash UI)
│   ├── src/
│   │   ├── App.jsx            # Main app component
│   │   ├── styles.css         # Global dark theme styles
│   │   ├── components/
│   │   │   └── Layout.jsx     # Navigation sidebar
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Products.jsx
│   │   │   ├── Customers.jsx
│   │   │   └── Orders.jsx
│   │   └── utils/
│   │       └── api.js         # API client
│   ├── Dockerfile             # Container config
│   ├── nginx.conf             # Web server config
│   └── package.json           # NPM dependencies
├── docker-compose.yml         # Multi-container setup
├── .env                       # Environment variables
└── README.md                  # This file
```

---

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `POSTGRES_DB` | Database name | `inventory_db` |
| `POSTGRES_USER` | Database user | `inventory_user` |
| `POSTGRES_PASSWORD` | Database password | `Bhumit123` |
| `DATABASE_URL` | Full DB connection string | `postgresql://inventory_user:Bhumit123@db:5432/inventory_db` |
| `REACT_APP_API_URL` | Backend API URL for frontend | `http://localhost:8000` |

---

## Troubleshooting

### Port Already in Use
```bash
# Check what's using the port
netstat -ano | findstr :8080  # Windows
lsof -i :8080                 # macOS/Linux

# Kill the process or change port in docker-compose.yml
```

### Database Connection Error
```bash
# Verify PostgreSQL is running
docker ps | grep postgres

# Check database logs
docker compose logs db

# Reset database
docker compose down -v
docker compose up -d
```

### Frontend Not Connecting to Backend
- Verify `REACT_APP_API_URL=http://localhost:8000` in `.env`
- Check backend is running: `curl http://localhost:8000/health`
- Check browser console for CORS errors
- Ensure backend is fully started before frontend loads

### Container Build Issues
```bash
# Rebuild from scratch
docker compose build --no-cache
docker compose up

# View build logs
docker compose logs -f backend
docker compose logs -f frontend
```

### Services Not Starting
```bash
# Check all services
docker compose ps

# View full logs
docker compose logs

# Restart all services
docker compose restart
```

---

## Support & Contact

For issues or questions:
1. Check the Troubleshooting section above
2. Review Docker logs: `docker compose logs`
3. Verify all containers are running: `docker ps`
4. Test API health: `curl http://localhost:8000/health`
5. Review API docs: http://localhost:8000/docs
