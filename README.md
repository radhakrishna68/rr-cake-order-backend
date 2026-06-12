# Cake Order API (Python + FastAPI + MongoDB)

Backend for the [cake-order-app](https://github.com/radhakrishna-codes/cake-order-app) frontend.

## Setup

1. Copy the example env file and add your MongoDB credentials:

```bash
cp .env.example .env
```

2. Create a virtual environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

3. Run the API:

```bash
uvicorn app.main:app --reload --port 8000
```

- API docs: http://localhost:8000/docs
- Health check: http://localhost:8000/health

## Environment variables (`.env`)

| Variable | Description |
|----------|-------------|
| `MONGODB_URI` | MongoDB Atlas connection string |
| `MONGODB_DB_NAME` | Database name (default: `cake_order_app`) |
| `CORS_ORIGINS` | Comma-separated frontend URLs |

## API endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/orders` | List all orders |
| `GET` | `/api/orders/{id}` | Get one order |
| `POST` | `/api/orders` | Create order |
| `PUT` | `/api/orders/{id}` | Update order |
| `DELETE` | `/api/orders/{id}` | Delete order |
| `POST` | `/api/uploads` | Upload reference image |
