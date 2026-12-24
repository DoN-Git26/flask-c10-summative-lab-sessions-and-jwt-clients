# Sessions Frontend Client

This React application provides a **session-based authentication flow** (sign up, log in, check session, log out) for the Flask backend in this repository. It does not include screens for notes.

---

## Getting Started

Start the backend first by following the [root README](../README.md#run-locally). Then, in a separate terminal from this directory:

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Start the application**
   ```bash
   npm start
   ```

3. Open **http://localhost:4000**. Requests are proxied to the backend on port 5555.

---

## Auth Flow Overview

This app handles user authentication and session state using the following endpoints:

---

### POST `/login`

**Description**: Authenticates an existing user and sets the session cookie.  
**Headers**:
```json
{
  "Content-Type": "application/json"
}
```

**Body**:
```json
{
  "username": "string",
  "password": "string"
}
```

**Response**:
```json
{
  "id": 1,
  "username": "string"
}
```

---

### POST `/signup`

**Description**: Registers a new user and logs them in by setting the session.  
**Headers**:
```json
{
  "Content-Type": "application/json"
}
```

**Body**:
```json
{
  "username": "string",
  "password": "string",
  "password_confirmation": "string"
}
```

**Response**:
```json
{
  "id": 1,
  "username": "string"
}
```

---

### 🔄 GET `/check_session`

**Description**: Verifies if a user session is active.  
**Headers**: _(none required)_

**Response (if logged in)**:
```json
{
  "id": 1,
  "username": "string"
}
```

**Response (if not logged in)**:
```json
{"errors": ["Authentication required."]}
```
Status: 401.

---

### DELETE `/logout`

**Description**: Clears the session cookie.
**Headers**: _(none required)_

**Response**: 204 No Content when logged in; 401 when logged out.

---

## Session Management

- When a user logs in or signs up, a signed session cookie is set in the browser.
- `check_session` is used on initial load to verify if a user is still logged in.
- On logout, the browser's session cookie and frontend state are cleared. A copied cookie is not revoked.

---

## Custom Resource Endpoints

This frontend does **not include fetch calls** for your custom resource (e.g., `/notes`, `/entries`, `/tasks`). These will be added by the frontend team after your backend is complete.

Ensure your resource routes:
- Are fully protected: require login to access.
- Use `session['user_id']` to associate and filter data per user.
- Follow RESTful patterns: `GET`, `POST`, `PATCH`, `DELETE`.
- Include pagination support where appropriate (e.g., `GET /notes?page=1&per_page=10`).

---
