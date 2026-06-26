# DocVault

**Smart Document Management Platform**

DocVault is a professionally branded, standalone PDF Management Kit designed for organizing, annotating, and sharing your PDF documents securely. It offers a premium SaaS experience, allowing users to effortlessly build collections, securely store files, and collaborate.

## Features

- **Store PDFs Securely**: Upload and securely manage all your PDF documents in one central vault.
- **Create Collections**: Group related documents together into smart collections for effortless organization.
- **Annotate Documents**: Add highlights, notes, and annotations directly on your PDFs within the browser.
- **Share With Teams**: Securely share access to specific documents or entire collections with other users.
- **Modern UI/UX**: Enjoy a sleek, responsive, and dynamic interface designed for modern teams.
- **Multi-Factor Authentication**: Built-in security with WebAuthn and TOTP support.

## Screenshots

*(Placeholders for screenshots)*
- `docs/assets/dashboard.png`
- `docs/assets/viewer.png`
- `docs/assets/collections.png`

## Tech Stack

- **Frontend**: HTML5, Tailwind CSS (v4), Alpine.js, HTMX
- **Backend**: Python, Django (v5)
- **Database**: PostgreSQL (Production) / SQLite (Development)

## Project Structure

```text
DocVault/
├── pdfding/          # Main Django application directory
│   ├── core/         # Settings and routing
│   ├── pdf/          # Core PDF management logic and views
│   ├── users/        # Authentication and user profiles
│   ├── static/       # Frontend assets (CSS, JS, Images)
│   └── templates/    # Django HTML templates
├── docs/             # Deployment and supplementary documentation
└── ...               # Configuration files (pyproject.toml, package.json, etc.)
```

## Prerequisites

Required Software:
- **Node.js**: v18 or higher (for frontend dependencies)
- **Python**: v3.12 or higher
- **PostgreSQL**: v14 or higher (for production)

---

## Local Development Setup

Follow these steps to set up DocVault locally without Docker.

### Step 1: Clone Repository

```bash
git clone https://github.com/mrmn2/PdfDing.git docvault
cd docvault
```

### Step 2: Install Backend Dependencies

It's recommended to use a virtual environment or Poetry.

Using Poetry:
```bash
poetry install
```

Using Pip:
```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Create a `.env` file in the root directory (or inside `pdfding/` depending on your runner).

```env
DEBUG=True
SECRET_KEY=your-super-secret-development-key
DATABASE_TYPE=SQLITE
```

### Step 4: Configure PostgreSQL (Optional for Local)

If you wish to use PostgreSQL locally instead of SQLite:
1. Create a database named `docvault`.
2. Update your `.env` file:
   ```env
   DATABASE_TYPE=POSTGRES
   POSTGRES_NAME=docvault
   POSTGRES_USER=youruser
   POSTGRES_PASSWORD=yourpassword
   POSTGRES_HOST=127.0.0.1
   POSTGRES_PORT=5432
   ```

Run database migrations:
```bash
python manage.py migrate
```

### Step 5: Install Frontend Dependencies

```bash
npm install
npm run build
```

### Step 6: Start Backend

Navigate to the `pdfding` directory and start the Django development server:

```bash
cd pdfding
python manage.py runserver
```

### Step 7: Access Application

Open your browser and navigate to:
**Local URL**: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

---

## Environment Variables

| Variable | Purpose | Required | Default Value |
|----------|---------|----------|---------------|
| `DEBUG` | Enables Django debug mode. Set to `False` in production. | No | `False` |
| `SECRET_KEY` | Secret key for cryptographic signing. | **Yes** (Prod) | None |
| `DATABASE_TYPE` | Specifies the database engine (`SQLITE` or `POSTGRES`). | No | `SQLITE` |
| `POSTGRES_NAME` | Name of the PostgreSQL database. | No | `pdfding` |
| `POSTGRES_USER` | PostgreSQL user. | No | `pdfding` |
| `POSTGRES_PASSWORD`| PostgreSQL password. | No | `password` |
| `POSTGRES_HOST` | PostgreSQL host address. | No | `postgres` |
| `POSTGRES_PORT` | PostgreSQL connection port. | No | `5432` |
| `DATA_DIR` | Directory path for storing local SQLite DB and media. | No | Base directory |

---

## Troubleshooting

### 1. Database Connection Failed
**Issue**: Application crashes on startup complaining about `psycopg2` or connection refused.
**Solution**: Ensure your PostgreSQL service is running and credentials in `.env` match your database setup. If using SQLite, ensure `DATABASE_TYPE` is empty or set to `SQLITE`.

### 2. Migration Errors
**Issue**: `django.db.utils.OperationalError: no such table`
**Solution**: Run `python manage.py migrate` before starting the server to ensure all tables are created.

### 3. Missing Environment Variables
**Issue**: `KeyError` or configuration errors on startup.
**Solution**: Check your `.env` file against the environment variables table. `SECRET_KEY` is required in production.

### 4. Frontend Build Errors
**Issue**: Missing styling or missing JS errors.
**Solution**: Ensure you have run `npm install` and `npm run build` in the root directory to copy Alpine and HTMX scripts to the static directory.

### 5. Authentication Setup Issues
**Issue**: Unable to register or login.
**Solution**: Ensure the database is properly migrated. Check console logs for email backend output (default development behavior prints emails to the terminal).
