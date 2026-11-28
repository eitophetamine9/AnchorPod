# AnchorPod

> **A community-driven, anonymous accountability platform designed to combat academic burnout and student isolation through shared daily self-care rhythms.**

[![Django](https://img.shields.io/badge/Django-6.1.1-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Python](https://img.shields.io/badge/Python-3.14-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Architecture](https://img.shields.io/badge/Architecture-Vertical%20Slicing-blueviolet?style=for-the-badge)](#architecture--vertical-slicing)

---

## Overview

Depression and academic burnout heavily isolate students during demanding semesters, making even basic daily self-care tasks feel completely overwhelming. Standard habit trackers rely purely on solitary intrinsic motivation, which is often the first thing to disappear under intense stress.

**AnchorPod** solves this by grouping students into **anonymous pods of 5**. Rather than facing isolated pressure, students check in daily with small, achievable self-care goals while a backend tracks the pod's collective rhythm. To eliminate cyberbullying, social anxiety, and trauma dumping, the platform completely excludes free-text chat—restricting peer interaction strictly to anonymous, pre-approved positive nudges.

---

## Architecture — Vertical Slicing

This application is built in strict adherence to the **CSIT327 Vertical Slicing Architecture (Package-by-Feature)**. Instead of organizing code horizontally by technical layers (controllers, models, views), every business capability is encapsulated as an independent Django feature app:

```text
AnchorPod/
├── manage.py
├── models.py                     # Consolidated master model definitions (Submission Reference)
├── requirements.txt              # Production & dev dependencies
├── anchorpod/                    # Project-level configuration & routing
│   ├── settings.py               # Configured for vertical apps, dotenv, and Supabase DATABASE_URL
│   ├── middleware.py             # UserPrefetchMiddleware (single-query user, profile & settings)
│   ├── urls.py                   # Feature routing, error handlers & development media serving
│   ├── asgi.py
│   └── wsgi.py
├── apps/                         # Feature Apps (Vertical Slices)
│   ├── login/                    # Authentication, login views, logout views, and test cases
│   ├── register/                 # Account registration & profile initialization slice
│   ├── home/                     # Main dashboard, daily attendance check-in, and streak UI
│   ├── profile/                  # Anonymous identity, circular avatar processing, and bio
│   ├── user_settings/            # Dark mode & notification preference toggles
│   ├── pods/                     # 5-member pods, matching engine, streaks & summaries
│   ├── goals/                    # Granular self-care habit items & daily completion logs
│   └── nudges/                   # Pre-approved positive encouragement messaging
├── templates/                    # HTML partitioned strictly by feature
│   ├── base.html                 # Shared layout, header navigation, mini-avatar, theme script
│   ├── landing/landing.html      # Public prospective student discovery & micro-pod overview
│   ├── login/login.html
│   ├── register/register.html
│   ├── home/home.html
│   ├── pods/my_pod.html          # Dedicated 5-person micro-community hub & roster
│   ├── profile/profile.html
│   └── user_settings/settings.html
├── static/                       # Feature-partitioned static assets
│   ├── css/ (site.css, landing/, login/, register/, home/, pods/, profile/, user_settings/)
│   ├── js/  (login/, register/, home/, pods/, profile/, user_settings/)
│   └── images/
└── media/                        # User-uploaded content (auto-cropped avatars under media/profile/)
```

---

## Live & Implemented Features

### 1. Account Authentication (`apps/login`, `apps/register`)
* Student registration enforced with institutional email validation to maintain a closed campus community.
* Secure authentication, session management, and logout with automatic initialization of linked `Profile` and `UserSettings` records.

### 2. Anonymous Pod Profile & Identity (`apps/profile`)
* **Anonymous Pseudonyms**: Students choose anonymous handles (e.g. `Anchor Fox`, `Climate Change`) displayed to pod peers. Real full names remain strictly private.
* **Color Palettes**: Curated accent color swatches for anonymous avatar badges.
* **Profile Picture Upload**:
  * Real-time client-side preview via JavaScript `FileReader`.
  * Server-side image processing via **Pillow**: smartphone EXIF auto-rotation, 1:1 center-square cropping, and Lanczos downscaling to a maximum of 400×400 px (~30–60 KB).
  * Photo removal toggle to seamlessly revert back to anonymous colored initials.

### 3. User Settings & Dark Theme (`apps/user_settings`)
* **Database-Persisted Preferences**: Dark theme and notification preferences stored in Supabase PostgreSQL (eliminates theme leaks across browser tabs).
* **Unsaved Preferences Protection**: Real-time dirty-state tracking with an animated warning banner and `beforeunload` navigation guards to alert students of uncommitted changes.
* **Solid Slate Dark Theme**: Custom dark palette (`#121818`) with warm paper accents and high-contrast typography.

### 4. Dynamic Pod Membership & Community Provisioning (`apps/pods`)
* **Automated Pod Allocation**: Automatically allocates students into balanced pods of 5 (`pod_pod`, `pod_membership`).
* **Simulated Peer Rhythms**: For developer testing and solo evaluation, automatically provisions 4 anonymous student peers (`Northstar`, `Juniper`, `Moss`, `Solace`) with distinct avatar colors, anonymous profiles, and simulated check-ins.
* **Administrative Controls**: Full Django Admin registration for `Pod`, `PodMembership`, `PodStreak`, `PodDailySummary`, and `PodMatchingPreference`.

### 5. Daily Attendance, Streaks & Day Counter (`apps/home`, `apps/pods`)
* **Pod Journey Day Counter**: Live calculation of active days since pod formation (`Day X`), displayed prominently in the dashboard header.
* **Dynamic Consecutive Streak**: Tracks actual consecutive daily check-ins from `home_dailycheckin`, dynamically incrementing from `0 days` to `1 day` and beyond as the student completes their check-in.
* **Interactive 7-Day Week Tracker**: Dynamically mapped Monday-to-Sunday calendar (`M`, `T`, `W`, `T`, `F`, `S`, `S`) with hover tooltips, pending states (coral indicator), and glowing green checkmark transitions (`✓`) upon daily completion.
* **Conic Progress Ring**: Visual completion ring driven by CSS custom properties and conic gradients reflecting the fraction of pod members checked in for the day (e.g. 2/5 -> 3/5).

### 6. Anonymous Peer Nudge System (`apps/nudges`)
* **Anti-Bullying Safeguard**: Strictly eliminates free-text chatting, restricting peer interaction to pre-approved positive encouragement templates (`nudge_template`).
* **Accessible Modal Picker**: Native `<dialog>` modal allowing students to select an encouragement phrase to gently remind un-checked-in peers that their pod is here.
* **Real-Time Notification Banner**: Incoming nudges appear at the top of the recipient's dashboard upon login, with smooth asynchronous AJAX dismissal.
* **Secure API Endpoints**: Endpoints enforce pod boundary validation (rejecting attempts to nudge users outside one's active pod or self-nudging).

### 7. Interactive Self-Care Goals & Habit Engine (`apps/goals`)
* **Foundational Habit Seeding**: Automatically provisions 3 foundational self-care habits for new students (*Drink a glass of water*, *Step outside or breathe fresh air*, *Study or rest for 25 minutes*) mapped across `physical`, `mindfulness`, and `academic` categories.
* **Optimistic UI Checkoffs**: Instant 0ms client-side habit toggle with background Fetch API persistence to Supabase PostgreSQL and automatic error rollback.
* **Category Filtering & In-Place Inline Editing**: Interactive category filter pills (`All`, `Wellness`, `Physical`, `Mindfulness`, `Academic`), double-click / pencil-icon inline habit editing, and inline creation/removal.
* **Habit Consistency CSV Export (`/goals/export/`)**: Downloadable CSV summary of daily check-ins, completed habits, and consistency percentages.

### 8. Supabase PostgreSQL Cloud Integration & Testing
* Connected to hosted **Supabase PostgreSQL** via AWS Tokyo Session Pooler with SSL encryption.
* All **14 physical ERD tables** migrated and live in the public schema.
* Comprehensive automated test suite with passing unit tests across all vertical slices.

### 9. Public Landing Page & Student Discovery (`apps/home`, `templates/landing`)
* **Dedicated Public Landing Experience**: Unauthenticated requests to `/` or `/landing/` render a dedicated landing page designed specifically for university students suffering from academic burnout and isolation.
* **Interactive Hero Pod Mockup**: Live dashboard preview displaying five synchronized student avatars, active study badges, shared streak progress, and an interactive sample nudge trigger.
* **Research-Backed Value Proposition**: Contrasts the bystander effect, notification fatigue, and toxicity of massive campus Discord and WhatsApp servers with AnchorPod's quiet 5-person micro-community model.
* **Three-Step Daily Rhythm Guide**: Outlines the student lifecycle: anonymous schedule matching, one-tap daily attendance check-in, and pre-scripted peer encouragement.
* **Interactive FAQ Accordion**: Addresses student concerns regarding data privacy, zero-chat harassment protection, and dormant pod reshuffling.
* **Frictionless Session Routing**: Authenticated students are automatically routed to their active home dashboard, while prospective visitors can explore features and register within 60 seconds.

### 10. Dedicated Micro-Pod Hub & Member Roster (`apps/pods`, `templates/pods`)
* **Dedicated Pod Screen (`/pod/`, `/pods/`)**: Full-screen micro-community view showcasing the student's assigned 5-person pod, journey tenure, shared unbroken streak, and schedule cadence.
* **Expanded Member Roster**: Displays all 5 pod peers with their anonymous pseudonyms, role badges (Pod Anchor / Member), tenure dates, check-in status pills, personal streaks, and public self-care commitment anchors.
* **Direct Anonymous Nudge Dispatcher**: Native modal integration on individual peer cards allowing students to send pre-approved encouragement directly to specific peers who haven't checked in yet.
* **Collective 7-Day Pod Momentum Strip**: Day-by-day accountability matrix visualizing check-in ratios (e.g. 5/5 full pod completion) across the past week with perfect completion star indicators.
* **Study Rhythm & Schedule Alignment**: Direct preference form allowing students to update their target study window (Morning, Afternoon, Evening, Night Owl) and campus timezone (`pod_matching_preference`).
* **Solidarity Manifesto**: In-screen reminders of the 3 core tenets: showing up for oneself first, zero harassment/toxicity guarantee, and automated dormant pod protection.

### 11. SQL Joins & Subqueries Inspector (`/pod/activity/`)
* **Relational Roster (SQL JOIN)**: Combines `pod_membership`, `auth_user`, `profile_profile`, and `pod_pod` in a single query via Django ORM `select_related()`.
* **Daily Check-In Status (Nested Subquery)**: Filters active pod members against `home_dailycheckin` using Django's `Subquery()` (`WHERE user_id IN (SELECT ...)`).
* **Live SQL Inspector**: Displays cleanly formatted PostgreSQL queries via `sqlparse` alongside Supabase Table Editor & SQL Editor verification queries.

### 12. Automated Pod Reshuffle, Journey History & Reliability
* **Inactive Pod Reshuffle Worker**: `run_pod_reshuffle` service and Django management command (`python manage.py run_pod_reshuffle --days 3`) that rotates inactive members, balances solitary pods, and records audit trails in `pod_reshuffle_log`.
* **Pod Journey & Reshuffle History (`/pod/history/`)**: Chronological timeline displaying pod tenure and reallocation history.
* **Encouragement Vault (`/nudges/vault/`)**: Archive of received positive nudges and sender badges.
* **Performance & Error Handling**: `UserPrefetchMiddleware` eager-loading, persistent DB connections (`conn_max_age=600`), and custom branded `404.html` / `500.html` pages.

---

## Completed Roadmap Milestones

All planned database schema features are now implemented and live in Supabase PostgreSQL:

- [x] **Smart Pod Matching Preference Algorithm (`apps/pods`)**:
  * Python matchmaking engine (`/pod/match/`) grouping solitary students into balanced pods of 5 based on shared time slots (`pod_matching_preference`).
- [x] **Dead Pod Reshuffle Worker (`pod_reshuffle_log`)**:
  * Automated service and management command (`python manage.py run_pod_reshuffle`) to detect inactive accounts (3+ days) and merge active solitary students into healthy pods.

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

A complete master models reference is available in [`models.py`](models.py).

---

## Local Development Setup

### Prerequisites
* Python 3.12+ (tested on Python 3.14)
* Git
* A Supabase project or local PostgreSQL instance

### 1. Clone the Repository
```bash
git clone https://github.com/eitophetamine9/AnchorPod.git
cd AnchorPod
```

### 2. Create and Activate Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Create a `.env` file in the project root:
```ini
DATABASE_URL=postgresql://postgres.[PROJECT-REF]:[YOUR_PASSWORD]@[POOLER-HOST]:5432/postgres
SECRET_KEY=your-django-secret-key
DEBUG=True
```

### 5. Run Database Migrations
```bash
python manage.py migrate
```

### 6. Run the Test Suite
```bash
python manage.py test --keepdb
```

### 7. Start the Development Server
```bash
python manage.py runserver
```
Visit `http://127.0.0.1:8000` in your browser.

---

## Testing

AnchorPod includes automated test cases across all vertical slices:
```bash
# Run all tests
python manage.py test --keepdb

# Run tests for a specific feature app
python manage.py test apps.profile --keepdb
python manage.py test apps.home --keepdb
python manage.py test apps.pods --keepdb
python manage.py test apps.nudges --keepdb
python manage.py test apps.goals --keepdb
```

---

## Course & Academic Metadata

* **Course**: CSIT327 — Information Management 2
* **Instructor**: Joemarie C. Amparo
* **Topic**: Django Vertical Slicing Architecture & Supabase Cloud PostgreSQL Integration
* **Student Author**: [eitophetamine9](https://github.com/eitophetamine9)

