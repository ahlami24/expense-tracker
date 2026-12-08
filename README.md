# Expense Tracker

A full-stack expense tracking application built with **FastAPI and React**. It allows users to record, manage, search, and organize expenses while viewing spending summaries.

## Overview

Expense Tracker is a practical full-stack project focused on building REST APIs, managing relational data, and connecting a React frontend to a Python backend.

## Features

- **Expense Management** – Create, view, update, and delete expenses.
- **Dashboard Summary** – View total spending, expense count, and average expense.
- **Category Filtering** – Organize and filter expenses by category.
- **Search** – Find expenses by title.
- **Sorting & Pagination** – Retrieve expenses with sorting, limits, and offsets.
- **Expense Analytics** – Retrieve spending summaries grouped by category.
- **Input Validation** – Validate expense data using Pydantic.
- **Database Migrations** – Manage database schema changes with Alembic.

## Tech Stack

| Category | Technologies |
|---|---|
| Backend | Python, FastAPI |
| Frontend | React, JavaScript, Vite |
| Database | SQLite |
| Validation | Pydantic |
| Migrations | Alembic |
| Testing | Pytest |
| Version Control | Git, GitHub |

## Project Structure

```text
expense-tracker/
├── backend/
│   ├── alembic/
│   │   └── versions/
│   ├── tests/
│   ├── alembic.ini
│   ├── database.py
│   ├── main.py
│   └── check.py
│
├── frontend/
│   ├── src/
│   │   ├── assets/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js and npm

### 1. Clone the repository

```bash
git clone https://github.com/ahlami24/expense-tracker.git
cd expense-tracker
```

### 2. Start the backend

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install fastapi uvicorn pydantic sqlalchemy alembic pytest httpx
```

Initialize the database:

```bash
alembic upgrade head
```

Start the API:

```bash
uvicorn main:app --reload
```

The backend runs at:

```text
http://localhost:8000
```

Interactive API documentation:

```text
http://localhost:8000/docs
```

### 3. Start the frontend

Open another terminal:

```bash
cd expense-tracker/frontend
npm install
npm run dev
```

Open the local development URL provided by Vite.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/expenses/` | Create an expense |
| GET | `/expenses/` | Retrieve expenses |
| GET | `/expenses/summary` | Retrieve spending summary |
| GET | `/expenses/by-category` | Retrieve category summaries |
| GET | `/expenses/{id}` | Retrieve an expense |
| PUT | `/expenses/{id}` | Update an expense |
| DELETE | `/expenses/{id}` | Delete an expense |

## Running Tests

From the backend directory:

```bash
pytest
```

## What I Practiced

Through this project, I worked on:

- Designing RESTful APIs with FastAPI.
- Building CRUD operations.
- Working with SQLite and SQL queries.
- Validating request data with Pydantic.
- Managing database schema changes with Alembic.
- Connecting a React frontend to a backend API.
- Writing automated backend tests.
- Implementing filtering, sorting, and pagination.

## Author

**Abdulaziz Abdurahman**

- GitHub: [@ahlami24](https://github.com/ahlami24)
- LinkedIn: [abdulaziz-dev1](https://www.linkedin.com/in/abdulaziz-dev1/)
- Email: abdulaziz.afia7@gmail.com
