# DocVault Deployment Guide

This guide outlines how to deploy DocVault to various production environments.

## General Production Recommendations

Before deploying, ensure you configure the following environment variables:
- `DEBUG=False`
- `SECRET_KEY` (must be a strong, randomly generated string)
- `DATABASE_TYPE=POSTGRES`
- PostgreSQL connection credentials (`POSTGRES_NAME`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT`)
- `ALLOWED_HOSTS` (your production domains)

---

## Deploying on VPS / Ubuntu Server

1. **Install Prerequisites**:
   ```bash
   sudo apt update
   sudo apt install python3-pip python3-venv postgresql postgresql-contrib nginx
   ```

2. **Database Setup**:
   ```sql
   CREATE DATABASE docvault;
   CREATE USER docvaultuser WITH PASSWORD 'strongpassword';
   ALTER ROLE docvaultuser SET client_encoding TO 'utf8';
   ALTER ROLE docvaultuser SET default_transaction_isolation TO 'read committed';
   ALTER ROLE docvaultuser SET timezone TO 'UTC';
   GRANT ALL PRIVILEGES ON DATABASE docvault TO docvaultuser;
   ```

3. **Application Setup**:
   Clone the repository, set up a virtual environment, and install dependencies.
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   npm install && npm run build
   ```

4. **Static Files & Migrations**:
   ```bash
   python manage.py collectstatic --noinput
   python manage.py migrate
   ```

5. **Gunicorn Setup**:
   Configure a Systemd service file (`/etc/systemd/system/docvault.service`):
   ```ini
   [Unit]
   Description=gunicorn daemon for DocVault
   After=network.target

   [Service]
   User=www-data
   Group=www-data
   WorkingDirectory=/path/to/DocVault/pdfding
   EnvironmentFile=/path/to/DocVault/.env
   ExecStart=/path/to/DocVault/venv/bin/gunicorn --workers 3 --bind unix:/path/to/DocVault/docvault.sock core.wsgi:application

   [Install]
   WantedBy=multi-user.target
   ```

6. **Reverse Proxy (Nginx) & SSL**:
   Configure Nginx to proxy traffic to Gunicorn and serve static files. Use Certbot to generate a free SSL certificate.

---

## Deploying on PaaS (Railway / Render / DigitalOcean App Platform)

PaaS providers make deployment simple by building directly from your repository.

### Render
1. Create a new **PostgreSQL Database** on Render.
2. Create a new **Web Service**.
3. Connect your GitHub repository.
4. Set the build command:
   ```bash
   npm install && npm run build && pip install -r requirements.txt && python pdfding/manage.py collectstatic --noinput && python pdfding/manage.py migrate
   ```
5. Set the start command:
   ```bash
   cd pdfding && gunicorn core.wsgi:application --bind 0.0.0.0:$PORT
   ```
6. Add the environment variables from the PostgreSQL database provided by Render.

### Railway
1. Click **New Project** -> **Deploy from GitHub repo**.
2. Add a **PostgreSQL** plugin to your project.
3. Railway will automatically detect the Python environment. Ensure you configure a custom build command if frontend assets are missing, or use a `railway.json` to define build and start steps similar to Render.
4. Map the PostgreSQL variables provided by Railway to the `POSTGRES_*` environment variables required by DocVault.
