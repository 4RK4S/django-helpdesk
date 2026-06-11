# Django Helpdesk

Django Helpdesk is a simple helpdesk ticket system built with Django and SQLite.
It is designed as a clean junior-level portfolio project that demonstrates basic
Django models, admin configuration, forms, class-based views, templates, and CRUD
operations.

## Features

- List helpdesk tickets
- View ticket details
- Create new tickets
- Update existing tickets
- Delete tickets
- Manage tickets in the Django admin

## Ticket Fields

- `id`
- `title`
- `description`
- `status`: Open, In Progress, Closed
- `priority`: Low, Medium, High
- `created_at`
- `updated_at`

## Installation

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Run Migrations

```bash
python manage.py migrate
```

## Create a Superuser

```bash
python manage.py createsuperuser
```

## Run the Server

```bash
python manage.py runserver
```

Open the project in your browser:

```text
http://127.0.0.1:8000/
```

Open the Django admin:

```text
http://127.0.0.1:8000/admin/
```
