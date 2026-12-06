# API Contract: Sprint 1 (Authentication & Multi-tenant)

Agreement between **Frontend (Batala)** and **Backend (Zri9a)**.
If an endpoint changes, update this file in the same Pull Request as the code.

| | |
|---|---|
| **Version** | 1.0 (Sprint 1) |
| **Base URL** | `http://127.0.0.1:8000/api` |
| **Auth** | Bearer token (Laravel Sanctum) |
| **Format** | JSON (snake_case keys) |

---

## Endpoints

| Method | URL         | Auth     | Description                         |
|--------|-------------|----------|-------------------------------------|
| POST   | `/register` | Public   | Create a club and its admin account |
| POST   | `/login`    | Public   | Log in and get a token              |
| GET    | `/me`       | Required | Get the current user                |
| POST   | `/logout`   | Required | Revoke the current token            |

---

## Conventions

**Headers on every request**

```
Accept: application/json
Content-Type: application/json
```

**Headers on protected endpoints (in addition)**

```
Authorization: Bearer {token}
```

**User object** (same shape everywhere it appears)

```json
{
  "id": 1,
  "club_id": 1,
  "name": "Youssef Admin",
  "email": "admin@atlas.com",
  "role": "admin"
}
```

`role` is `admin` for now. More roles will be added in later sprints.

**Error format**

Validation errors (422):

```json
{
  "message": "The email has already been taken.",
  "errors": {
    "email": ["The email has already been taken."]
  }
}
```

Other errors (401, 403, 404, 429, 500):

```json
{ "message": "Human readable message" }
```

| Code | Meaning                                      |
|------|----------------------------------------------|
| 200  | OK                                           |
| 201  | Created                                      |
| 401  | Not authenticated (missing/invalid token)    |
| 403  | Authenticated but not allowed                |
| 404  | Not found                                    |
| 422  | Validation error                             |
| 429  | Too many requests (login rate limit)         |
| 500  | Server error                                 |

---

## 1. Register (create club and admin)

Creates a new club and its first admin user in a single operation.

- **Method:** `POST`
- **URL:** `/register`
- **Auth:** Public

**Request body**

```json
{
  "club_name": "Académie Atlas",
  "name": "Youssef Admin",
  "email": "admin@atlas.com",
  "password": "password123"
}
```

| Field       | Rules                              |
|-------------|------------------------------------|
| `club_name` | required, string, max 255          |
| `name`      | required, string, max 255          |
| `email`     | required, valid email, unique      |
| `password`  | required, string, min 8            |

**Response 201 (success)**

```json
{
  "user": {
    "id": 1,
    "club_id": 1,
    "name": "Youssef Admin",
    "email": "admin@atlas.com",
    "role": "admin"
  },
  "token": "1|abcdef123456..."
}
```

**Response 422 (validation error)**

```json
{
  "message": "The email has already been taken.",
  "errors": { "email": ["The email has already been taken."] }
}
```

---

## 2. Login

Checks the credentials and returns a new token.

- **Method:** `POST`
- **URL:** `/login`
- **Auth:** Public

**Request body**

```json
{
  "email": "admin@atlas.com",
  "password": "password123"
}
```

**Response 200 (success)**

```json
{
  "user": {
    "id": 1,
    "club_id": 1,
    "name": "Youssef Admin",
    "email": "admin@atlas.com",
    "role": "admin"
  },
  "token": "1|abcdef123456..."
}
```

**Response 401 (wrong credentials)**

```json
{ "message": "Invalid credentials" }
```

**Response 422 (missing or invalid fields)**

```json
{
  "message": "The email field is required.",
  "errors": { "email": ["The email field is required."] }
}
```

**Response 429 (too many attempts)**

```json
{ "message": "Too Many Attempts." }
```

---

## 3. Get current user (`/me`)

Used by the frontend to know who is logged in (for example when the app reloads).

- **Method:** `GET`
- **URL:** `/me`
- **Auth:** Required

**Response 200 (success)**

```json
{
  "id": 1,
  "club_id": 1,
  "name": "Youssef Admin",
  "email": "admin@atlas.com",
  "role": "admin"
}
```

**Response 401 (missing or invalid token)**

```json
{ "message": "Unauthenticated." }
```

---

## 4. Logout

Revokes the token used for this request. Other tokens of the same user stay valid.

- **Method:** `POST`
- **URL:** `/logout`
- **Auth:** Required

**Response 200 (success)**

```json
{ "message": "Logged out successfully" }
```

**Response 401 (missing or invalid token)**

```json
{ "message": "Unauthenticated." }
```

---

## Rules for the team

1. **Multi-tenant:** the frontend never sends `club_id` in a request. The backend always takes it from the authenticated user, and every query is filtered by it. A user must never see another club's data.
2. **Token storage (frontend):** keep the token after login and send it in the `Authorization` header. On any `401` response, clear it and redirect to the login page.
3. **Email:** unique across the whole platform (one email = one account).
4. **CORS (backend):** allow the React dev origin (for example `http://localhost:5173`) in `config/cors.php`.
5. **Changes:** any change to this contract goes through a Pull Request reviewed by both developers and the Scrum Master.
