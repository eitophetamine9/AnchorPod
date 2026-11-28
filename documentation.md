# AnchorPod — Full Technical Documentation

> Comprehensive reference covering AnchorPod's architecture, vertical slices, database schema, SQL Joins & Subqueries implementation, performance optimizations, testing, and deployment.

---

## 1. Project Overview & Design Philosophy

**AnchorPod** is a student wellness and habit consistency web application built with **Django 6.1.1** and **Supabase Cloud PostgreSQL**. Students are grouped into anonymous **5-member micro-accountability pods** where they track daily self-care habits and share quiet daily check-ins.

Core design principles:
1. **Zero Free-Text Chat (Anti-Bullying by Design):** Students cannot send arbitrary messages; peer support uses pre-approved positive encouragement templates (`nudge_template`).
2. **Pseudonymous Privacy:** Real names and emails stay private. Peers only see chosen pseudonyms (e.g. `Anchor E`, `Northstar`) and avatar badges.
3. **Micro-Community Accountability:** 5-member capacity limits prevent the bystander effect common in large Discord/chat servers.
4. **Vertical Slicing Architecture:** Each business capability lives in its own self-contained Django app (`apps/<feature>/`) with corresponding `templates/<feature>/` and `static/<type>/<feature>/`.

---

## 2. Directory Structure

```text
AnchorPod/
├── manage.py
├── models.py                             # Consolidated master model reference
├── requirements.txt                      # Python dependencies
├── README.md                             # Project overview & quick start
├── documentation.md                      # Full technical documentation (this file)
├── anchorpod/                            # Project configuration
│   ├── settings.py                       # Env config, Supabase DATABASE_URL, middleware, apps
│   ├── middleware.py                     # UserPrefetchMiddleware (single-query auth/profile/settings)
│   ├── urls.py                           # Root URL routing, media serving, 404/500 handlers
│   ├── views.py                          # Custom 404 and 500 error views
│   ├── asgi.py
│   └── wsgi.py                           # WSGI entrypoint (anchorpod.wsgi:application)
├── apps/                                 # Vertical Slice Feature Apps
│   ├── login/                            # Sign-in, logout, session views & tests
│   ├── register/                         # Campus email validation & user onboarding
│   ├── home/                             # Landing page, dashboard, daily check-in
│   ├── profile/                          # Pseudonyms, color swatches, Pillow avatar cropping
│   ├── user_settings/                    # Dark theme & notification preference persistence
│   ├── pods/                             # 5-member pods, matching, SQL inspector, reshuffle & history
│   ├── goals/                            # Habit CRUD, optimistic toggles, filters, CSV export
│   └── nudges/                           # Pre-approved nudges, modal dispatch & Encouragement Vault
├── templates/                            # Feature-partitioned HTML templates
│   ├── base.html                         # Shared header, navigation, dark-mode bootstrap
│   ├── 404.html / 500.html               # Branded error recovery pages
│   ├── landing/landing.html              # Public landing page
│   ├── login/ / register/                # Auth pages
│   ├── home/home.html                    # Main student dashboard
│   ├── pods/                             # my_pod.html, match.html, activity.html, history.html
│   ├── nudges/vault.html                 # Encouragement Vault archive
│   ├── profile/profile.html              # Profile & avatar editor
│   └── user_settings/settings.html       # Settings & theme controls
└── static/                               # Feature-partitioned CSS & JS
    ├── css/                              # site.css + feature stylesheets
    └── js/                               # Feature JavaScript modules
```

---

## 3. Feature Modules & URL Reference

### 3.1 Authentication & Onboarding (`apps/login`, `apps/register`)
- **Routes:** `/login/`, `/logout/`, `/register/`
- **Behavior:**
  - Enforces campus email validation on registration.
  - Automatically initializes linked `Profile` and `UserSettings` records upon signup.
  - Provides backward-compatible non-namespaced URL aliases in `anchorpod/urls.py`.

### 3.2 Public Landing & Main Dashboard (`apps/home`)
- **Routes:** `/` (`home:home`), `/landing/` (`home:landing`), `/check-in/` (`home:check_in`), `/nudge/` (`home:nudge`)
- **Behavior:**
  - Unauthenticated requests to `/` render `landing/landing.html` with an interactive pod preview, 3-step rhythm guide, and FAQ accordion.
  - Authenticated requests render `home/home.html` with:
    - **Pod Journey Day Counter** (`Day X` since `pod.formation_date`)
    - **Dynamic Consecutive Streak** computed from `home_dailycheckin` over the last 60 days
    - **7-Day Week Tracker** (Monday–Sunday) showing completed vs. pending days
    - **Conic Progress Ring** showing pod check-in ratio (e.g., `3/5`)
    - **Instant Daily Check-In Feedback:** Clicking *"Check in with my pod"* immediately transitions the button UI while submitting the `POST /check-in/` request.

### 3.3 Self-Care Habit Engine (`apps/goals`)
- **Routes:**
  - `POST /goals/create/` (`goals:create`) — Create a custom habit (up to 8 active habits per user)
  - `POST /goals/toggle/<goal_id>/` (`goals:toggle`) — Toggle daily completion in `goal_dailycompletion`
  - `POST /goals/edit/<goal_id>/` (`goals:edit`) — Update habit title and/or category
  - `POST /goals/delete/<goal_id>/` (`goals:delete`) — Soft-deactivate habit (`is_active=False`)
  - `GET /goals/export/` (`goals:export`) — Download CSV consistency report (`Date`, `Username`, `Pod Name`, `Daily Check-In`, `Completed Habits`, `Rate %`)
- **Frontend UX (`static/js/home/home.js` & `static/css/home/home.css`):**
  - **Foundational Seeding:** Automatically provisions 3 starter habits (`physical`, `mindfulness`, `academic`) for new users.
  - **Optimistic UI Toggling:** Clicking a habit row updates `.goal-done`, the checkmark, and the `X/Y completed` chip in **0ms**, syncing with Supabase in the background and automatically rolling back on failure.
  - **Category Filter Pills:** Client-side filtering across `All`, `Wellness`, `Physical`, `Mindfulness`, and `Academic`.
  - **In-Place Inline Editing:** Clicking the pencil icon (or double-clicking a habit row) opens an inline `<input>` with Enter/Save (`✓`) and Escape/Cancel (`×`), eliminating native `prompt()` dialogs.

### 3.4 Anonymous Pods, Matching & Reshuffle (`apps/pods`)
- **Routes:**
  - `GET /pod/` and `/pods/` (`pods:my_pod`) — Dedicated 5-member pod hub, roster, 7-day collective momentum strip, and solidarity manifesto
  - `GET/POST /pod/match/` (`pods:match_pod`) — Smart schedule & timezone matching (`Morning`, `Afternoon`, `Evening`, `Night Owl`) that updates `pod_matching_preference` and assigns/rebalances pods
  - `GET /pod/activity/` (`pods:activity`) — SQL Joins & Subqueries live inspector
  - `GET /pod/history/` (`pods:history`) — Pod Journey & Reshuffle History timeline from `pod_reshuffle_log`
- **Automated Pod Provisioning & Reshuffle (`apps/pods/services.py`):**
  - `get_or_create_user_pod(user)` places users into open pods (`< 5` active members) or creates a new pod with 4 simulated peers (`Northstar`, `Juniper`, `Moss`, `Solace`) for solo evaluation.
  - `run_pod_reshuffle(days_inactive=3)` identifies members with 0 check-ins over the threshold, marks them `inactive`, merges solitary active members into healthy pods, and logs transitions in `pod_reshuffle_log`.
  - CLI command: `python manage.py run_pod_reshuffle --days 3`

### 3.5 Positive Nudges & Encouragement Vault (`apps/nudges`)
- **Routes:**
  - `POST /nudges/send/` — Send a pre-approved nudge (`nudge_template`) to a peer in the same active pod (enforces pod-boundary and anti-self-nudge validation)
  - `POST /nudges/dismiss/<nudge_id>/` — AJAX dismissal (`is_read=True`)
  - `GET /nudges/vault/` (`nudges:vault`) — Chronological archive of all received encouragement notes

### 3.6 Profile & User Settings (`apps/profile`, `apps/user_settings`)
- **Routes:** `/profile/`, `/settings/`
- **Profile Image Pipeline (Pillow):** Auto-rotates smartphone EXIF orientation, center-square crops (1:1), and Lanczos-downscales uploads to 400x400 px under `media/profile/`. Supports instant photo removal back to colored initials.
- **Settings:** Persists `dark_mode` and notification toggles in `user_settings_usersettings` with dirty-state warning banners and `beforeunload` guards.

---

## 4. Database Schema (14 Normalized Tables)

| Table Name | App | Purpose |
| :--- | :--- | :--- |
| `auth_user` | Django Auth | User accounts and credentials |
| `profile_profile` | `apps.profile` | Pseudonym, bio, avatar color, cropped avatar path |
| `user_settings_usersettings` | `apps.user_settings` | Dark mode and notification flags |
| `pod_pod` | `apps.pods` | 5-member pod metadata, time slot, status, formation date |
| `pod_membership` | `apps.pods` | Bridge linking `auth_user` and `pod_pod` with role/status |
| `pod_streak` | `apps.pods` | Current and longest collective pod streaks |
| `pod_daily_summary` | `apps.pods` | Daily pod check-in aggregates and perfect-day flag |
| `pod_matching_preference` | `apps.pods` | Student study window and timezone preferences |
| `pod_reshuffle_log` | `apps.pods` | Audit trail of inactive rotations and pod merges |
| `home_dailycheckin` | `apps.home` | Daily attendance records per user and date |
| `goal_selfcaregoal` | `apps.goals` | Custom/default self-care habits and categories |
| `goal_dailycompletion` | `apps.goals` | Daily completion status per habit and date |
| `nudge_template` | `apps.nudges` | Pre-approved positive encouragement messages |
| `nudge_nudge` | `apps.nudges` | Delivered anonymous nudges and read status |

---

## 5. SQL Joins & Nested Subqueries Architecture (`/pod/activity/`)

Implemented in `apps/pods/views.py` (`pod_activity_view`) and rendered in `templates/pods/activity.html`:

1. **Part 1 — Multi-Table SQL JOIN (`select_related`):**
   - **ORM:** `PodMembership.objects.filter(pod=pod, status="active").select_related("user", "user__profile", "pod")`
   - **Compiled SQL:** Performs an `INNER JOIN` on `pod_pod`, an `INNER JOIN` on `auth_user`, and a `LEFT OUTER JOIN` on `profile_profile` to eliminate N+1 queries.
2. **Part 2 — Nested SQL Subquery (`Subquery`):**
   - **Inner Query:** `DailyCheckIn.objects.filter(date=today).values("user_id")`
   - **Outer Query:** `PodMembership.objects.filter(pod=pod, status="active", user_id__in=Subquery(inner_subquery))`
   - **Compiled SQL:** Delegates daily attendance filtering directly to PostgreSQL via `WHERE pod_membership.user_id IN (SELECT U0.user_id FROM home_dailycheckin U0 WHERE U0.date = ...)`.
3. **Part 3 — Live SQL Inspection & Supabase Verification:**
   - Uses `sqlparse.format(..., reindent=True)` to render the exact compiled PostgreSQL queries alongside copy-ready Supabase SQL Editor verification queries.

---

## 6. Performance Optimizations

Because AnchorPod connects to remote cloud PostgreSQL (Supabase), minimizing network round-trips is critical:

1. **`UserPrefetchMiddleware` (`anchorpod/middleware.py`):**
   - Replaces Django's lazy `request.user` loader with `User.objects.select_related("profile", "settings").get(pk=user_id)`, fetching user, profile, and theme settings in **1 query** instead of 3 sequential queries per request.
2. **Persistent Database Connections (`anchorpod/settings.py`):**
   - Configured `dj_database_url.parse(..., conn_max_age=600, ssl_require=True)` to reuse TCP/TLS connections across requests.
3. **Consolidated Habit Toggle Queries (`apps/goals/services.py`):**
   - `toggle_goal_completion` executes 3–4 focused queries with `update_fields=['completed']`, avoiding unnecessary transaction round-trips and redundant `SelfCareGoal` lookups.
4. **Zero Redundant Writes on Dashboard GET (`apps/home/views.py`):**
   - Computes streak, 7-day tracker, and pod check-in counts from a single batched 60-day `DailyCheckIn` query in memory without writing `PodDailySummary` on read requests.
5. **Client-Side Optimistic UI (`static/js/home/home.js`):**
   - Habit toggles, inline edits, and check-in button feedback render in **0ms** immediately on click while background `fetch()` calls persist to Supabase.

---

## 7. Testing

AnchorPod includes **58 automated tests** across all vertical slices:

```bash
# Run the full test suite (keeps test DB for faster re-runs)
python manage.py test --keepdb

# Run individual app suites
python manage.py test apps.login --keepdb
python manage.py test apps.register --keepdb
python manage.py test apps.home --keepdb
python manage.py test apps.profile --keepdb
python manage.py test apps.user_settings --keepdb
python manage.py test apps.pods --keepdb
python manage.py test apps.goals --keepdb
python manage.py test apps.nudges --keepdb
```

---

## 8. Production Deployment Checklist

1. **Environment Variables:**
   - `DATABASE_URL`: Supabase Transaction/Session Pooler PostgreSQL URI (`ssl_require=True` is enforced automatically)
   - `SECRET_KEY`: High-entropy production secret
   - `DEBUG=False`
   - `ALLOWED_HOSTS`: Comma-separated production domains
2. **Database & Static Assets:**
   ```bash
   pip install -r requirements.txt
   python manage.py migrate --noinput
   python manage.py collectstatic --noinput
   ```
3. **Run via WSGI:**
   ```bash
   gunicorn anchorpod.wsgi:application --bind 0.0.0.0:$PORT
   ```
4. **Periodic Reshuffle Job:**
   Schedule `python manage.py run_pod_reshuffle --days 3` daily via cron or platform scheduler.
