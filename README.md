# Clubstrate

![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python)
![Django](https://img.shields.io/badge/Django-4.2-green?logo=django)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

A web platform for UVA students to discover, join, and manage Contracted Independent Organizations (CIOs — UVA's term for registered student clubs).

Built as a semester-long team project for CS 3240 (Advanced Software Development) at the University of Virginia, Spring 2026.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

---

## Features

- **CIO Pages** — Customizable club pages with banners, icons, descriptions, dues, and commitment level
- **Membership & Join Requests** — Students request to join; officers approve/deny and manage members
- **Events** — Officers create CIO events; members can set reminders
- **Discussions & Announcements** — Per-CIO posts with nested comments, likes, images, and tags
- **Real-time Direct Messaging** — Friend-to-friend DMs over WebSockets (Django Channels)
- **Friends System** — Send/accept/decline friend requests and chat in real time
- **User Profiles** — Profile pictures, pronouns, and an edit page
- **Role System** — Viewer, Member, CIO Officer, User Administrator
- **Role Admin Panel** — Manage user roles and CIO memberships site-wide
- **Google OAuth** — Sign in with a Google account

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Django 4.2 |
| Real-time | Django Channels 4, Daphne (ASGI) |
| Database | PostgreSQL (production), SQLite (local dev) |
| Auth | django-allauth (Google OAuth) |
| Media Storage | AWS S3 (django-storages + boto3) |
| Static Files | WhiteNoise |
| Deployment | Heroku |

---

## Getting Started

**Prerequisites:** Python 3.11+, pip

```bash
# Clone the repo
git clone https://github.com/gdcruz0911/clubstrate.git
cd clubstrate

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy the example env file and fill in your values
cp .env.example .env

# Apply migrations
python manage.py migrate

# Start the dev server
python manage.py runserver
```

Visit `http://localhost:8000`.

---

## Configuration

Copy `.env.example` to `.env` and set the following variables. Never commit `.env` to version control.

| Variable | Description |
|---|---|
| `SECRET_KEY` | Django secret key |
| `DEBUG` | `True` for local dev, `False` in production |
| `DATABASE_URL` | PostgreSQL URL (omit locally to use SQLite) |
| `AWS_ACCESS_KEY_ID` | AWS key for S3 media storage |
| `AWS_SECRET_ACCESS_KEY` | AWS secret for S3 media storage |
| `AWS_STORAGE_BUCKET_NAME` | S3 bucket name |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |

---

## Project Structure

```
clubstrate/
├── cio_website/        # Django project settings, URLs, ASGI config
├── cios/               # CIOs, memberships, join requests, events
├── discussions/        # Posts, announcements, comments
├── users/              # Auth, profiles, friends, direct messages, roles
├── templates/          # Shared base templates
├── image_utils.py      # Image processing helpers
├── manage.py
├── requirements.txt
└── Procfile
```

---

## Deployment

The app is configured for Heroku. It uses Daphne as the ASGI server (required for WebSocket support).

```
web: daphne -b 0.0.0.0 -p ${PORT:-8000} cio_website.asgi:application
release: python manage.py migrate
```

Set all variables from the [Configuration](#configuration) section as Heroku config vars before deploying.

---

## Contributing

This project was built for a university course and is not actively maintained. Feel free to fork it for your own use.

---

## License

[MIT](LICENSE)
