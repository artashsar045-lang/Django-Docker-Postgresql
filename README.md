# Django + Docker + PostgreSQL

This project runs a Django application with PostgreSQL using Docker Compose.

Everything is containerized — no need to install Python or PostgreSQL locally.

---

## 🛠 Tech Stack

- Django
- PostgreSQL 15
- Docker
- Docker Compose

---

## 📁 Project Structure

.
├── Dockerfile  
├── docker-compose.yml  
├── requirements.txt  
├── manage.py  
├── config/  
├── blog/  
├── .env  
└── README.md  

---

## 🐳 Services

### 1️⃣ db
- Image: postgres:15
- Uses `.env` for database credentials
- Persistent volume: `postgres_data`

### 2️⃣ web
- Built from local Dockerfile
- Runs: `python manage.py runserver 0.0.0.0:8000`
- Uses `.env`
- Depends on `db`
- Exposes port `8000`

---

## ⚙️ Environment Variables

Create a `.env` file in the project root:

```
POSTGRES_DB=postgres
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_HOST=db
POSTGRES_PORT=5432
```

Make sure your Django `settings.py` uses these variables.

---

## 🚀 How To Run

Build and start containers:

```bash
docker compose up --build
```

Open browser:

```
http://localhost:8000
```

---

## 🛑 Stop Project

```bash
docker compose down
```

To remove volumes too:

```bash
docker compose down -v
```

---

## 🗄 Database

PostgreSQL runs inside container `db`.

Django connects using:

```
HOST = db
PORT = 5432
```

Because Docker services communicate using service name as host.

---

## 🔁 Run Migrations

```bash
docker compose exec web python manage.py migrate
```

Create superuser:

```bash
docker compose exec web python manage.py createsuperuser
```

---

## 💾 Data Persistence

Database data is stored in Docker volume:

```
postgres_data
```

Even if containers stop, your database remains safe.

---

## 🌍 Deployment Idea

For production:

- Replace runserver with Gunicorn
- Add Nginx
- Use .env for secret keys
- Deploy to VPS
