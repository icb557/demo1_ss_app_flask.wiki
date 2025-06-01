# Developer Guide - Life Organizer

This guide provides instructions for setting up and running the Life Organizer application in both development and production environments.

## Prerequisites

Before you begin, ensure you have the following installed:

### For Both Operating Systems

- Python 3.8 or higher
- PostgreSQL 13 or higher
- Git

### For Linux

- python3-venv
- python3-dev
- build-essential
- libpq-dev

### For Windows

- Microsoft Visual C++ 14.0 or higher

## Setting Up the Development Environment

### Linux Setup

1. Clone the repository:

    ```bash
    git clone <repository-url>
    cd flask-app
    ```

2. Create and activate virtual environment:

    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

3. Install dependencies:

    ```bash
    pip install -r requirements.txt
    ```

4. Set up PostgreSQL:

    ```bash
    sudo -u postgres psql
    CREATE DATABASE life_organizer;
    CREATE USER <user> WITH PASSWORD '<password>';
    GRANT ALL PRIVILEGES ON DATABASE life_organizer TO <user>;
    ```

5. Set environment variables:

    ```bash
    export FLASK_APP=app
    export FLASK_ENV=development
    export DATABASE_URL="postgresql://<user>:<password>@localhost/life_organizer"
    ```

6. Initialize the database:

    ```bash
    flask db upgrade
    ```

7. Run the development server:

    ```bash
    flask run
    ```

### Windows Setup

1. Clone the repository:

    ```cmd
    git clone <repository-url>
    cd flask-app
    ```

2. Create and activate virtual environment:

    ```cmd
    python -m venv venv
    venv\Scripts\activate
    ```

3. Install dependencies:

    ```cmd
    pip install -r requirements.txt
    ```

4. Set up PostgreSQL:

    - Install PostgreSQL from the official website
    - Open pgAdmin or psql command prompt

    ```sql
    CREATE DATABASE life_organizer;
    CREATE USER <user> WITH PASSWORD '<password>';
    GRANT ALL PRIVILEGES ON DATABASE life_organizer TO <user>;
    ```

5. Set environment variables:

    ```cmd
    set FLASK_APP=app
    set FLASK_ENV=development
    set DATABASE_URL=postgresql://<user>:<password>@localhost/life_organizer
    ```

6. Initialize the database:

    ```cmd
    flask db upgrade
    ```

7. Run the development server:

    ```cmd
    flask run
    ```

## Production Deployment

### Linux Production Setup with Gunicorn

1. Install Gunicorn:

    ```bash
    pip install gunicorn
    ```

2. Set production environment variables:

    ```bash
    export FLASK_APP=app
    export FLASK_ENV=production
    export DATABASE_URL="postgresql://<user>:<password>@localhost/life_organizer"
    export SECRET_KEY="your-secret-key-here"
    ```

3. Run with Gunicorn:

    ```bash
    # Basic run (3 workers, listening on port 8000)
    gunicorn --workers 3 --bind 0.0.0.0:8000 app:app

    # Or with more options for better performance
    gunicorn --workers 3 --bind 0.0.0.0:8000 --timeout 60 --access-logfile '-' --error-logfile '-' app:app
    ```

   Note:
   - The number of workers can be adjusted based on your server's CPU cores (typically 2-4 × num_cores)
   - Default port is 8000, you can change it as needed
   - Add `--daemon` flag to run in background

## Environment Variables

The application requires the following environment variables:

- `FLASK_APP`: Set to "app"
- `FLASK_ENV`: "development" or "production"
- `DATABASE_URL`: PostgreSQL connection string
- `SECRET_KEY`: Secret key for session management (in production)

## Database Migrations

To manage database changes:

1. Create a new migration:

    ```bash
    flask db migrate -m "Description of changes"
    ```

2. Apply migrations:

    ```bash
    flask db upgrade
    ```

3. Rollback migrations:

    ```bash
    flask db downgrade
    ```

## Running Tests

```bash
pytest
```

To run with coverage:

```bash
pytest --cov=app tests/
```

## Common Issues and Solutions

1. **Database Connection Error**
   - Verify PostgreSQL is running
   - Check database credentials
   - Ensure database exists

2. **Module Import Errors**
   - Verify virtual environment is activated
   - Reinstall requirements
   - Check Python version compatibility

3. **Permission Issues (Linux)**
   - Check file permissions
   - Verify user permissions in PostgreSQL
   - Check log file permissions

