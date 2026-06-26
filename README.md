# Skill Exchange Platform for College

A web-based platform built using Python, Django, and ShaktiDB (PostgreSQL) that allows college students to swap, teach, and learn skills from each other.

## Features
- **Student Profile Management:** List skills offered and skills to learn.
- **Skill Swap Marketplace:** Browse and search skills posted by other students.
- **Exchange Requests:** Send and receive requests to swap skills with status tracking.
- **Review System:** Rate and review exchanges once completed.

## Tech Stack
- **Backend:** Python, Django
- **Database:** ShaktiDB (PostgreSQL compatible)
- **Frontend:** HTML5, CSS3 (Vanilla CSS, Modern Responsive Design), Javascript

## Getting Started

### Prerequisites
- Python 3.8+
- PostgreSQL or ShaktiDB database server
- Virtualenv (recommended)

### Installation
1. Clone or copy the project files to your workspace.
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Set up database environment variables in a `.env` file (see Configuration section below).
5. Run migrations to initialize the database:
   ```bash
   python manage.py makemigrations accounts exchanges
   python manage.py migrate
   ```
6. Create a superuser to access the Django Admin:
   ```bash
   python manage.py createsuperuser
   ```
7. Start the development server:
   ```bash
   python manage.py runserver
   ```

## Configuration
Create a `.env` file in the project root directory and add your ShaktiDB/Postgres credentials:
```env
DB_NAME=shakthidb
DB_USER=your_username
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=5432
SECRET_KEY=your-django-secret-key
DEBUG=True
```
If no `.env` file is present, the app falls back to a local SQLite database (`db.sqlite3`) for quick development.
