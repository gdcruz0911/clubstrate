# Clubstrate

A web platform for UVA students to discover, join, and manage Contracted Independent Organizations (CIOs — UVA's term for registered student clubs). Built as a semester-long team project for CS 3240 (Advanced Software Development) at the University of Virginia.

## Features

- **CIO Pages** — Each club has a dedicated page with a customizable banner, icon, description, dues, commitment level, and time expectations
- **Membership & Join Requests** — Students can request to join a CIO; officers approve or deny requests and manage members
- **Events** — Officers can create and delete CIO events with reminders
- **Discussions & Announcements** — Per-CIO posts with nested comments, likes, image attachments, and tagging
- **Real-time Direct Messaging** — Friend-to-friend DMs powered by Django Channels (WebSockets)
- **Friends System** — Send/accept/decline friend requests, view a friends list, and chat in real time
- **User Profiles** — Custom user model with pronouns, profile picture, and a profile edit page
- **Role System** — Four roles: Viewer, Member, CIO Officer, User Administrator
- **Admin Panel** — Role admins can manage user roles and CIO memberships site-wide
- **Google OAuth** — Login with a Google account via django-allauth
- **AWS S3 Media Storage** — Production media files stored on S3; local filesystem used in development

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Django 4.2 |
| Real-time | Django Channels 4, Daphne (ASGI) |
| Database | PostgreSQL (production), SQLite (local dev) |
| Auth | django-allauth (Google OAuth) |
| Media Storage | AWS S3 (django-storages + boto3) |
| Static Files | WhiteNoise |
| Image Processing | Pillow |
| Deployment | Heroku (Daphne + Procfile) |

## Project Structure

```
clubstrate/
├── cio_website/        # Django project settings and ASGI config
├── cios/               # CIOs, memberships, join requests, events
├── discussions/        # Posts, announcements, comments
├── users/              # Custom user model, profiles, friends, DMs, roles
├── templates/          # Shared base templates
├── image_utils.py      # Shared image processing helpers
├── manage.py
├── requirements.txt
└── Procfile
```

## Local Setup

**Prerequisites:** Python 3.11+, pip

```bash
# 1. Clone and enter the repo
git clone https://github.com/gdcruz0911/clubstrate.git
cd clubstrate

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set environment variables (create a .env file or export directly)
#    See Environment Variables section below

# 5. Run migrations
python manage.py migrate

# 6. Start the development server
python manage.py runserver
```

Visit `http://localhost:8000`.

## Environment Variables

| Variable | Description |
|---|---|
| `SECRET_KEY` | Django secret key |
| `DEBUG` | Set to `True` for local dev |
| `DATABASE_URL` | PostgreSQL connection string (optional locally — defaults to SQLite) |
| `AWS_ACCESS_KEY_ID` | AWS credentials for S3 media storage |
| `AWS_SECRET_ACCESS_KEY` | AWS credentials for S3 media storage |
| `AWS_STORAGE_BUCKET_NAME` | S3 bucket name |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID (django-allauth) |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |

## Deployment

The app is configured for Heroku with a `Procfile` that runs Daphne (required for WebSocket support):

```
web: daphne -b 0.0.0.0 -p ${PORT:-8000} cio_website.asgi:application
release: python manage.py migrate
```

---

Built by Team A-08 — University of Virginia, CS 3240, Spring 2026.
