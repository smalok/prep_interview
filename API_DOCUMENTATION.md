# API Documentation

> This file will record every REST API endpoint we build in Phases 4–7, along with its HTTP method, headers, request body, response shape, and status codes.

## Base URL (Local Development)
- `http://localhost:5000`

## Common HTTP Status Codes (Quick Reference)
| Code | Meaning | When We Will Use It |
|------|---------|----------------------|
| `200` | OK | Request succeeded (e.g., fetched tasks, updated task, login succeeded) |
| `201` | Created | A new resource was created (e.g., new user registered, new task added) |
| `400` | Bad Request | User sent missing or invalid input (e.g., empty task title, invalid email) |
| `401` | Unauthorized | Missing, invalid, or expired login token / wrong password |
| `403` | Forbidden | Logged in, but trying to access or edit someone else's data |
| `404` | Not Found | The requested task or route does not exist |
| `500` | Internal Server Error | Unexpected bug or database connection error on the server |

---

## Endpoints

### System Health
| Method | Endpoint | Auth | Response (`200`) |
|---|---|---|---|
| `GET` | `/api/health` | Public | `{ "status": "ok", "message": "Backend and Express are healthy" }` |

### Authentication Endpoints (Phase 7)
| Method | Endpoint | Auth | Request Body (JSON) | Success Response | Error Codes |
|---|---|---|---|---|---|
| `POST` | `/api/auth/register` | Public | `{ "name": "...", "email": "...", "password": "..." }` | `201`: `{ token, user: { id, name, email } }` | `400`, `409`, `500` |
| `POST` | `/api/auth/login` | Public | `{ "email": "...", "password": "..." }` | `200`: `{ token, user: { id, name, email } }` | `400`, `401`, `500` |
| `GET` | `/api/auth/me` | Bearer JWT | — | `200`: `{ user: { id, name, email } }` | `401`, `500` |

### Task Endpoints (Protected by Bearer JWT in Phase 7)
| Method | Endpoint | Auth | Request Body (JSON) | Success Response | Error Codes |
|---|---|---|---|---|---|
| `GET` | `/api/tasks` | Bearer JWT | — | `200`: Array of current user's tasks | `401`, `500` |
| `POST` | `/api/tasks` | Bearer JWT | `{ "title": "...", "description": "..." }` | `201`: Created task object | `400`, `401`, `500` |
| `PATCH` | `/api/tasks/:id` | Bearer JWT | `{ "title"?: "...", "description"?: "...", "status"?: "pending" \| "completed" }` | `200`: Updated task object | `400`, `401`, `404`, `500` |
| `DELETE` | `/api/tasks/:id` | Bearer JWT | — | `200`: `{ "message": "Task deleted successfully." }` | `400`, `401`, `404`, `500` |
