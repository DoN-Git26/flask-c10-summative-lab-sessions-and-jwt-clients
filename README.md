# Productivity Notes API

A Flask API for personal notes, using bcrypt password hashes and signed Flask
session cookies. Each note belongs to one user. The included
`client-with-sessions` frontend supports the authentication flow; it does not
yet have screens for notes. The JWT client is not used.

## Run locally

You need Python, Pipenv, Node.js, and npm. The backend has been tested with
Python 3.12. Open two terminals and run the following commands.

### 1. Start the API

In the first terminal, from the repository root, install the dependencies and
generate a secret key for the first run:

```bash
pipenv install --dev
export SECRET_KEY="$(pipenv run python -c 'import secrets; print(secrets.token_hex(32))')"
```

Save that key securely for later use (in a private terminal, use
`printf '%s\n' "$SECRET_KEY"` to display it). Then initialize the database and
start the API in the same terminal:

```bash
pipenv run flask --app app:create_app db upgrade
pipenv run flask --app app:create_app run --port 5555
```

The API listens at `http://localhost:5555`; its root URL (`/`) returns 404
because it does not serve the frontend. On later runs, set `SECRET_KEY` to the
saved value instead of generating another one; a new key invalidates existing
sessions. Set it in each terminal that runs Flask commands, and never commit
it. The default SQLite database is `instance/productivity.db`; set
`DATABASE_URL` to use another SQLAlchemy database URI.

The Pipfile pins the lab's main dependencies. `Pipfile.lock` is intentionally
not committed so Pipenv can resolve transitive dependencies for the Python
version in use.

### 2. Start the frontend

In a second terminal, from the repository root:

```bash
cd client-with-sessions
npm install
npm start
```

Open **http://localhost:4000**. Keep both terminals running. The frontend proxies
API requests to port 5555. Sign up for an account, or optionally create demo
data as described below. The frontend currently provides authentication only;
notes are accessible through the API.

### Optional: seed demo data

With the same `SECRET_KEY` and `DATABASE_URL` (if set) as the API, run this
from the repository root in another terminal:

```bash
export SECRET_KEY='your-existing-secret-key'
export SEED_PASSWORD='replace-with-your-own-demo-password'
pipenv run python seed.py
```

This creates user `demo` with two notes and the specified password. The
password must meet the signup rules. If `demo` already exists, the command
makes no changes and does not reset its password.

### Tests

From the repository root:

```bash
pipenv run python -m pytest -q
```

## API

Requests with bodies use `Content-Type: application/json`. Application
validation and authentication errors use `{"errors": ["message"]}`; Flask
may return HTML for unmatched routes or methods. Authentication responses
expose only `id` and `username`, never password hashes. Notes contain `id`,
`title`, `content`, and `user_id`.

| Method and path | Description |
| --- | --- |
| `POST /signup` | Register and log in. JSON: `username`, `password`, `password_confirmation`. Returns 201; duplicate username returns 409. |
| `POST /login` | Log in with `username` and `password`. Returns 200 or 401 for invalid credentials. |
| `GET /check_session` | Return the current user, or 401 when logged out. |
| `DELETE /logout` | Clear the current session; returns 204, or 401 when logged out. |
| `GET /notes?page=1&per_page=10` | List the current user's notes ordered by ID. Returns `notes`, `page`, `per_page`, `total`, and `pages`. An out-of-range page returns an empty list. |
| `POST /notes` | Create a note from `title` and `content`; returns 201. Ownership is assigned from the session. |
| `GET /notes/<id>` | Get an owned note; returns 200. |
| `PATCH /notes/<id>` | Update `title` and/or `content` of an owned note; returns 200. |
| `DELETE /notes/<id>` | Delete an owned note; returns 204. |

All note endpoints require authentication (401 otherwise). A missing or
another user's note returns 404. Invalid note fields or pagination return 400.
A title must be a nonblank UTF-8 string of at most 200 characters; content
must be a nonblank UTF-8 string. Only these two fields may be supplied.
`page` is an integer from 1 through 2147483647; `per_page` is an integer
from 1 through 100. Usernames are trimmed and limited to 80 characters.
Passwords must contain at least 8 characters and at most 72 UTF-8 bytes.
JSON request bodies read by the API are limited to 1 MiB; oversized bodies
return 413.

## Deployment notes

Cookies are HTTP-only and SameSite=Strict; set `SESSION_COOKIE_SECURE=1` when
serving over HTTPS. Mutating requests with a cross-origin `Origin` or
`Sec-Fetch-Site: cross-site` are rejected. Serve the frontend and API on the
same origin. Configure a trusted reverse proxy so Flask sees the public scheme
and host for origin checks. Do not expose the Flask development server in
production; use HTTPS, a production WSGI server, and appropriate rate limiting.
Flask's signed cookies expire after seven days; logout clears the browser's
cookie but cannot revoke a copied cookie. Rotating the secret invalidates all
sessions.
