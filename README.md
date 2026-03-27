# Expense Analytics Dashboard

Full-stack expense tracking application with **React + TypeScript** frontend and **Flask + PostgreSQL** backend, deployed on **AWS**.

## Features

- 📊 Real-time spending dashboards with Recharts visualizations
- ⚡ 10,000+ transactions rendered at sub-200ms via virtualized lists
- 🔍 Advanced filtering, sorting, and search
- 📱 Fully responsive — works on mobile and desktop
- 🔄 Optimistic UI updates for instant feedback
- 🧩 Reusable component library for cross-functional teams

## Tech Stack

| Layer | Tech |
|---|---|
| Frontend | React 18, TypeScript, Tailwind CSS, Recharts |
| Backend | Flask (Python 3.11), SQLAlchemy |
| Database | PostgreSQL 15 |
| Cloud | AWS (EC2, RDS, S3, CloudFront) |
| DevOps | Docker, GitHub Actions |

## Project Structure

```
expense-dashboard/
├── frontend/          # React + TypeScript app
│   └── src/
│       ├── components/
│       ├── hooks/
│       ├── pages/
│       ├── services/
│       └── types/
├── backend/           # Flask API
│   ├── routes/
│   ├── models/
│   ├── services/
│   └── migrations/
├── docker-compose.yml
├── .env.example
└── README.md
```

## Getting Started

### Prerequisites

- Node.js 18+
- Python 3.11+
- PostgreSQL 15
- Docker (optional)

### Option 1: Docker (Recommended)

```bash
cp .env.example .env
# Fill in your .env values
docker-compose up --build
```

App runs at: http://localhost:3000

### Option 2: Manual Setup

#### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Set environment variables (copy .env.example → .env)
flask db upgrade
python seed.py                  # optional: seed 10k sample transactions
flask run
```

#### Frontend

```bash
cd frontend
npm install
npm run dev
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/transactions` | List transactions (paginated, filterable) |
| POST | `/api/transactions` | Create transaction |
| PUT | `/api/transactions/:id` | Update transaction |
| DELETE | `/api/transactions/:id` | Delete transaction |
| GET | `/api/analytics/summary` | Spending summary + totals |
| GET | `/api/analytics/by-category` | Breakdown by category |
| GET | `/api/analytics/trend` | Monthly trend data |
| GET | `/api/categories` | List categories |

## AWS Deployment

See [`docs/aws-deployment.md`](docs/aws-deployment.md) for full deployment guide covering:
- EC2 setup for Flask API
- RDS PostgreSQL provisioning
- S3 + CloudFront for static React build
- GitHub Actions CI/CD pipeline

## Environment Variables

Copy `.env.example` to `.env` and fill in values:

```env
DATABASE_URL=postgresql://user:pass@localhost:5432/expenses
SECRET_KEY=your-secret-key
FLASK_ENV=development
AWS_REGION=us-east-1
S3_BUCKET=your-bucket-name
```
