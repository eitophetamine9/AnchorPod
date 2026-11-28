# AnchorPod

> **A community-driven, anonymous accountability platform designed to combat academic burnout and student isolation through shared daily self-care rhythms.**

[![Django](https://img.shields.io/badge/Django-6.1.1-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Python](https://img.shields.io/badge/Python-3.14-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Architecture](https://img.shields.io/badge/Architecture-Vertical%20Slicing-blueviolet?style=for-the-badge)](#architecture--vertical-slicing)

For complete technical documentation, route references, SQL query explanations, and optimization details, see [`documentation.md`](documentation.md).

---

## Overview

Depression and academic burnout heavily isolate students during demanding semesters, making even basic daily self-care tasks feel overwhelming. **AnchorPod** groups students into **anonymous pods of 5**, where members check in daily on small, achievable self-care goals while the backend tracks the pod's collective rhythm. Free-text chat is excluded to eliminate cyberbullying and notification fatigue, restricting peer interaction to anonymous, pre-approved positive nudges.

---

## Architecture — Vertical Slicing

AnchorPod follows the **Vertical Slicing Architecture (Package-by-Feature)**, organizing each business capability into an independent Django app under `apps/` with matching `templates/` and `static/` partitions:

- `anchorpod/` — Project settings, `UserPrefetchMiddleware`, URL routing, and custom `404`/`500` handlers
- `apps/login/` & `apps/register/` — Campus email registration, authentication, and session handling
- `apps/home/` — Public landing page, main dashboard, daily check-in, streaks, and 7-day tracker
- `apps/profile/` — Anonymous pseudonyms, avatar color palettes, and Pillow 1:1 image cropping
- `apps/user_settings/` — Database-persisted dark theme and notification preferences
- `apps/pods/` — 5-member pod allocation, smart matching (`/pod/match/`), SQL Joins & Subqueries inspector (`/pod/activity/`), journey history (`/pod/history/`), and inactive pod reshuffle worker
- `apps/goals/` — Self-care habit engine, optimistic 0ms checkoffs, category filtering, inline editing, and CSV consistency export (`/goals/export/`)
- `apps/nudges/` — Pre-approved positive nudge modal, AJAX notification banners, and Encouragement Vault (`/nudges/vault/`)

---

## Features Summary

- **Anonymous 5-Member Pods & Smart Matching**: Automatic balanced pod allocation, simulated testing peers, schedule/timezone matching (`/pod/match/`), and a dedicated Pod Hub (`/pod/`).
- **Daily Check-Ins & Collective Streaks**: One-tap daily check-in, live `Day X` journey counter, dynamic consecutive streaks, 7-day calendar strip, and conic progress ring.
- **Interactive Habit Engine**: Foundational habit seeding, **0ms Optimistic UI** checkoffs with background Supabase persistence, category filter pills (`All`, `Wellness`, `Physical`, `Mindfulness`, `Academic`), in-place inline habit editing, and downloadable CSV consistency reports (`/goals/export/`).
- **Anti-Bullying Nudge System & Vault**: Pre-approved encouragement templates, accessible `<dialog>` picker, AJAX banner dismissal, and chronological Encouragement Vault (`/nudges/vault/`).
- **Anonymous Profiles & Dark Theme**: Pseudonyms, Pillow-processed circular avatars (EXIF auto-rotation, 400x400 Lanczos crop), and DB-persisted slate dark mode with unsaved-changes guards.
- **SQL Joins & Subqueries Inspector (`/pod/activity/`)**: Live multi-table `select_related()` JOIN roster, nested `Subquery()` check-in analytics, `sqlparse`-formatted SQL, and Supabase verification queries.
- **Automated Pod Reshuffle & Journey History (`/pod/history/`)**: Management command (`python manage.py run_pod_reshuffle --days 3`) to rotate inactive members, rebalance solitary pods, and log audit trails in `pod_reshuffle_log`.
- **Performance & Reliability**: Single-query `UserPrefetchMiddleware`, persistent database connections (`conn_max_age=600`), consolidated goal toggle queries, and custom branded `404.html` / `500.html` pages.

---

## Database Schema (Physical ERD Summary)

The application uses 14 normalized tables hosted on Supabase PostgreSQL:

```text
auth_user (1) ────────── (1) profile_profile
auth_user (1) ────────── (1) user_settings_usersettings
auth_user (1) ────────── (0..1) pod_matching_preference
auth_user (1) ────────── (N) home_dailycheckin
auth_user (1) ────────── (N) pod_membership (N) ────────── (1) pod_pod
auth_user (1) ────────── (N) goal_selfcaregoal (1) ─────── (N) goal_dailycompletion
auth_user (1) ────────── (N) nudge_nudge (N) ───────────── (1) nudge_template
pod_pod   (1) ────────── (1) pod_streak
pod_pod   (1) ────────── (N) pod_daily_summary
pod_pod   (1) ────────── (N) pod_reshuffle_log
```

A consolidated master models reference is available in [`models.py`](models.py).

---

## Local Development Setup

### Prerequisites
* Python 3.12+ (tested on Python 3.13 and 3.14)
* Git
* A Supabase project or local PostgreSQL instance (falls back to SQLite if `DATABASE_URL` is unset)

### Quick Start
```bash
git clone https://github.com/eitophetamine9/AnchorPod.git
cd AnchorPod

# Create and activate a virtual environment (optional if packages are installed globally)
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux

pip install -r requirements.txt
```

Create a `.env` file in the project root:
```ini
DATABASE_URL=postgresql://postgres.[PROJECT-REF]:[YOUR_PASSWORD]@[POOLER-HOST]:5432/postgres
SECRET_KEY=your-django-secret-key
DEBUG=True
```

Run migrations, verify, and start the server:
```bash
python manage.py migrate
python manage.py test --keepdb
python manage.py runserver
```
Visit `http://127.0.0.1:8000` in your browser.

---

## Deployment

AnchorPod is configured for cloud deployment with **Supabase PostgreSQL** and any WSGI-compatible host (e.g., Railway, Render, Fly.io, or a Linux VPS behind Nginx/Gunicorn).

### 1. Production Environment Variables
Configure the following environment variables on your hosting platform:
```ini
DATABASE_URL=postgresql://postgres.[PROJECT-REF]:[YOUR_PASSWORD]@[POOLER-HOST]:6543/postgres
SECRET_KEY=<strong-random-production-secret>
DEBUG=False
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com
```
- `anchorpod/settings.py` automatically parses `DATABASE_URL` with `dj_database_url` (`conn_max_age=600`, `ssl_require=True`).

### 2. Build & Release Commands
```bash
pip install -r requirements.txt
python manage.py migrate --noinput
python manage.py collectstatic --noinput
```

### 3. Application Server
Serve the WSGI application (`anchorpod.wsgi:application`):
```bash
gunicorn anchorpod.wsgi:application --bind 0.0.0.0:$PORT
```

### 4. Scheduled Maintenance Worker (Optional)
Run the inactive pod reshuffle worker on a daily cron or scheduled job:
```bash
python manage.py run_pod_reshuffle --days 3
```

---

## Course & Academic Metadata

* **Course**: CSIT327 — Information Management 2
* **Instructor**: Joemarie C. Amparo
* **Student Author**: [eitophetamine9](https://github.com/eitophetamine9)
