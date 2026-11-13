# Authentication and Sessions

This document describes how login, logout, and session management work in the Dirigera API.

---

## Overview

The API supports two authentication methods:

| Method | Use case |
|--------|----------|
| **Static API key** (`API_KEYS` table) | Machine-to-machine integrations |
| **Session token** (login flow) | Interactive front-end clients |

Both are passed in the `X-API-KEY` header on every request. The server accepts whichever matches first.

---

## Login

### Endpoint

```
POST /Login/
```

Authentication is **not** required on this endpoint — it is the entry point for obtaining a session token.

### Request

**Content-Type:** `application/json`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `username` | String | Yes | The user's login name (`ANV_NAMN` in `PERSONER`) |
| `password` | String | Yes | The user's plaintext password |

```json
{
  "username": "anna.svensson",
  "password": "secret123"
}
```

### Login Flow

1. The server looks up `ANV_NAMN` in the `PERSONER` table.
   The account must satisfy all three conditions: `ANVANDARE = TRUE`, `AKTIV = TRUE`, `GDPR_DELETED = FALSE`.
2. The stored password (`ANV_PWD`) is AES-decrypted and compared with the supplied password.
3. On a match a session token is generated:
   ```
   Token = 'T' + AES_Encrypt(username + password + expiration)
   ```
4. Any existing session for that user is deleted first (**single-session policy** — only one active session per user at a time).
5. A new row is inserted into `SESSIONS` with a **7-day expiration**.
6. The token and the user's resource identifier (`LOGGA_IN_RESURS`) are returned to the caller.

### Successful Response — 200 OK

```json
{
  "token": "T<encrypted_string>",
  "resurs": "LOGGA_IN_RESURS value from PERSONER"
}
```

| Field | Description |
|-------|-------------|
| `token` | Session token. Send this as `X-API-KEY` on all subsequent requests. |
| `resurs` | The resource/role identifier associated with the user's account. |

### Failed Response — 401 Unauthorized

```json
{
  "error": "Invalid username or password"
}
```

The same generic message is returned whether the username does not exist or the password is wrong, to avoid user enumeration.

### Other Error Responses

| HTTP Status | Body | Cause |
|------------|------|-------|
| `400 Bad Request` | `{"error":"username and password are required"}` | Either field was blank |
| `400 Bad Request` | `{"error":"Invalid or missing JSON body"}` | Request body was not valid JSON |
| `500 Internal Server Error` | `{"error":"Internal server error"}` | Unexpected server-side error |

---

## Using the Session Token

Once you have a token, include it as the `X-API-KEY` header on every request:

```
X-API-KEY: T<encrypted_string>
```

The server validates it by querying `SESSIONS` for a matching token whose `EXPIRATION` is in the future. If found, the request proceeds normally. If not, `401 Unauthorized` is returned.

**Example:**

```bash
curl -X GET "https://api.dirigera.se/v1/Orders/?from=2025-01-01&to=2025-01-31" \
  -H "X-API-KEY: T<encrypted_string>"
```

---

## Session Lifetime

| Property | Value |
|----------|-------|
| Duration | 7 days from the moment of login |
| Policy | One active session per user (previous session is deleted on new login) |
| Expiration check | `EXPIRATION > CURRENT_TIMESTAMP` evaluated on every request |

Sessions are **not** automatically renewed on use. If a session expires the user must log in again.

Expired sessions are purged from the database automatically after every successful login (housekeeping).

---

## Logout

### Endpoint

```
POST /Logout/
```

Invalidates the current session by deleting the `SESSIONS` row for the supplied token.

### Request

Pass the token in the `Authorization` header using the `Bearer` scheme:

```
Authorization: Bearer T<encrypted_string>
```

No request body is needed.

### Successful Response — 200 OK

```json
{
  "success": true
}
```

### Error Responses

| HTTP Status | Body | Cause |
|------------|------|-------|
| `400 Bad Request` | `{"error":"Authorization: Bearer <token> header is required"}` | Header missing or not in Bearer format |
| `500 Internal Server Error` | `{"error":"Internal server error"}` | Unexpected server-side error |

---

## Database Tables

### PERSONER (users)

The login query filters on these columns:

| Column | Type | Description |
|--------|------|-------------|
| `ANV_NAMN` | VARCHAR | Login username |
| `ANV_PWD` | VARCHAR | AES-encrypted password |
| `LOGGA_IN_RESURS` | VARCHAR | Resource/role returned on login |
| `ANVANDARE` | BOOLEAN | Must be `TRUE` — marks the record as a user account |
| `AKTIV` | BOOLEAN | Must be `TRUE` — account must be active |
| `GDPR_DELETED` | BOOLEAN | Must be `FALSE` — account must not be GDPR-deleted |

### SESSIONS

| Column | Type | Description |
|--------|------|-------------|
| `CLIENT_ID` | INTEGER | Foreign key to `PERSONER.PK` |
| `TOKEN` | VARCHAR | The session token string |
| `EXPIRATION` | TIMESTAMP | Session expiry date/time |
| `IP` | VARCHAR | Remote IP address at login |
| `RESURS` | VARCHAR | Resource identifier copied from `PERSONER` |

---

## Password Storage

Passwords are stored AES-encrypted (256-bit key) in `PERSONER.ANV_PWD`. The API decrypts the stored value at login time and compares it to the plaintext password supplied in the request. The AES key is held server-side in the web module configuration.

---

## Security Notes

- Login and logout endpoints are excluded from the `X-API-KEY` check that applies to all other endpoints.
- The single-session policy means that logging in from a new location will silently invalidate any previous session.
- Error messages on failed login are intentionally vague to prevent username enumeration.
- All requests should be made over HTTPS to protect the token and credentials in transit.
