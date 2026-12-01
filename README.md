# MediTrack

MediTrack is a Flask web application for keeping a personal medicine list and schedule. Users can create an account, add medicines with dosages and recurring times, and review their reminders from a dashboard. The project stores account and schedule data in MySQL.

## Features

- Account registration and login, with passwords stored as Werkzeug password hashes.
- A dashboard with medicine and reminder counts.
- Add, edit, remove, and activate or deactivate medicine reminders by day and time.
- A medicine schedule view and an analysis page with reminder counts and charts.
- Profile page with profile photo upload.
- A background job that checks active reminders and emits Socket.IO reminder events. The medicine page also checks displayed schedules in the browser and can show browser notifications when permission is granted and the page is open.

## Tech stack

- Python and Flask with Jinja templates
- MySQL with `mysql-connector-python`
- Flask-SocketIO and APScheduler
- `python-dotenv` for loading local environment variables
- HTML, CSS, JavaScript, Bootstrap, and Chart.js

## Project structure

```text
├── app.py                   # Flask routes, database access, and reminder scheduler
├── database.sql             # MySQL database and table definitions
├── add_profile_pic_column.py# Migration helper for older users tables
├── requirements.txt         # Python dependencies
├── templates/               # Jinja pages for the site
└── static/                  # CSS, JavaScript, and image assets
```

## Getting started

### Prerequisites

- Python
- A running MySQL server and a MySQL account allowed to create/use the project database

### 1. Create and activate a virtual environment

```bash
python -m venv .venv
```

Activate it on macOS/Linux:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Create the database

Run the schema file using a MySQL client. For example:

```bash
mysql -u your_mysql_user -p < database.sql
```

The script creates and selects a database named `healthcare`, then creates the `users`, `medicine`, and `reminder_logs` tables.

### 4. Configure the database connection

Create a `.env` file in the project root:

```dotenv
DB_HOST=localhost
DB_USER=your_mysql_user
DB_PASSWORD=your_mysql_password
DB_NAME=healthcare
```

These are the database variables read by `app.py`. Keep real credentials out of version control; `.env` is listed in `.gitignore`.

### 5. Start the app

```bash
python app.py
```

Open <http://127.0.0.1:5000/> in your browser. The server connects to MySQL when the app starts, so the database and `.env` values need to be available first.

## Usage

Register an account and log in. From the dashboard, open the medicine section to add a medicine name, dosage, one or more times, and the days it should appear. You can edit or remove entries and switch reminders on or off. The analysis page summarizes the stored schedules. Profile photos can be uploaded from the profile editing page.

Browser notifications depend on browser support and notification permission. The browser-side reminder check runs while the medicine page is open. The server also emits a Socket.IO event for scheduled reminders; the current templates do not include a visible Socket.IO event handler.

## Possible improvements

- Add automated tests for account, schedule, and reminder flows.
- Move the Flask session secret into environment configuration and improve deployment configuration.
- Make reminder delivery reliable when the browser is closed, and connect Socket.IO events to a user-facing notification handler.

## Contributing

For a change, create a branch, make a focused update, and open a pull request with a short description of what changed. Include steps to reproduce or verify behavior when relevant.
