# To-Do List Application – API Reference

**Version:** 1.0  
**Technology:** Node.js, Express.js, SQLite  
**Base URL:** `http://localhost:3000`

## 1. Overview

The To-Do List application provides a REST-style API for managing tasks. The API allows clients to retrieve, create, update, and delete tasks.

The backend is developed using Express.js and uses an SQLite database to persist task information.

### 1.1 Available Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/tasks` | Retrieve all tasks |
| POST | `/tasks` | Create a new task |
| PUT | `/tasks/:id` | Update an existing task |
| DELETE | `/tasks/:id` | Delete a task |

## 2. Data Model

The application stores task information in a SQLite table named `tasks`.

### 2.1 Task Fields

| Field | Data Type | Description |
|---|---|---|
| `id` | INTEGER | Unique task identifier, automatically generated |
| `text` | TEXT | Description or title of the task |
| `completed` | INTEGER | Completion status (0 = incomplete, 1 = complete) |
| `dueDate` | TEXT | Task due date |

### 2.2 Database Constraints and Defaults

- `id` is the primary key and uses `AUTOINCREMENT`.
- `text` is required (`NOT NULL`).
- `completed` defaults to `0`.
- `dueDate` is optional and may be NULL.
- The `tasks` table is created automatically when the server initializes if it does not already exist.

## 3. API Endpoints

### 3.1 Retrieve All Tasks

**HTTP Method:** GET

**Endpoint:** `/tasks`

**Description:** Retrieves all tasks stored in the database.

**Request Parameters:** None.

**Example Request:**

```http
GET /tasks
```

**Successful Response:**

Status Code: `200 OK`

```json
[
  {
    "id": 1,
    "text": "Complete technical documentation",
    "completed": 0,
    "dueDate": "2026-12-31"
  },
  {
    "id": 2,
    "text": "Review project requirements",
    "completed": 1,
    "dueDate": "2027-01-05"
  }
]
```

**Response Description:**

The response contains an array of task objects. Each object includes the task identifier, description, completion status, and due date.

An empty array is returned when no tasks exist.

**Possible Errors:**

- `500 Internal Server Error` – A database error occurred while retrieving tasks.

---

### 3.2 Create a Task

**HTTP Method:** POST

**Endpoint:** `/tasks`

**Description:** Creates a new task and stores it in the database.

**Request Body:**

| Field | Data Type | Description |
|---|---|---|
| `text` | String | Description of the task |
| `dueDate` | String | Due date of the task |

**Example Request:**

```http
POST /tasks
Content-Type: application/json
```

```json
{
  "text": "Complete technical documentation",
  "dueDate": "2026-12-31"
}
```

**Successful Response:**

Status Code: `200 OK`

```json
{
  "id": 3,
  "text": "Complete technical documentation",
  "completed": false,
  "dueDate": "2026-12-31"
}
```

**Response Description:**

The response returns the newly created task, including its automatically generated identifier.

New tasks are assigned an initial completion status of `false`.

**Possible Errors:**

- `500 Internal Server Error` – A database error occurred while inserting the task. For example, the task description may be missing because the database requires a non-null value.

---

### 3.3 Update a Task

**HTTP Method:** PUT

**Endpoint:** `/tasks/:id`

**Description:** Updates the description, completion status, and due date of an existing task.

**URL Parameters:**

| Parameter | Data Type | Description |
|---|---|---|
| `id` | Integer | Identifier of the task to update |

**Request Body:**

| Field | Data Type | Description |
|---|---|---|
| `text` | String | Updated task description |
| `completed` | Boolean or integer | Updated completion status |
| `dueDate` | String | Updated due date |

**Example Request:**

```http
PUT /tasks/3
Content-Type: application/json
```

```json
{
  "text": "Finish API documentation",
  "completed": true,
  "dueDate": "2027-01-02"
}
```

**Successful Response:**

Status Code: `200 OK`

The response does not contain a JSON body.

**Response Description:**

The task record matching the supplied identifier is updated in the database.

The update replaces the existing values for all three fields: `text`, `completed`, and `dueDate`.

**Possible Errors:**

- `500 Internal Server Error` – A database error occurred while updating the task.

---

### 3.4 Delete a Task

**HTTP Method:** DELETE

**Endpoint:** `/tasks/:id`

**Description:** Permanently deletes a task from the database.

**URL Parameters:**

| Parameter | Data Type | Description |
|---|---|---|
| `id` | Integer | Identifier of the task to delete |

**Example Request:**

```http
DELETE /tasks/3
```

**Successful Response:**

Status Code: `200 OK`

The response does not contain a JSON body.

**Response Description:**

The database deletes the task matching the supplied identifier.

**Possible Errors:**

- `500 Internal Server Error` – A database error occurred while deleting the task.

## 4. HTTP Status Codes

The following status codes are used by the current API implementation.

| Status Code | Meaning | Usage |
|---|---|---|
| `200` | OK | Successful retrieval, creation, update, or deletion |
| `500` | Internal Server Error | Database operation failed |

**Note:** The current implementation does not return `404 Not Found` when an update or delete request references a task ID that does not exist. The SQL operation can complete without an error even when no rows are affected.

## 5. Technical Implementation

### 5.1 Middleware

The Express application uses the following middleware:

- `cors()` enables cross-origin resource sharing.
- `express.json()` parses incoming JSON request bodies.
- `express.static("public")` serves frontend files from the `public` directory.

### 5.2 Database Connection

The application connects to an SQLite database named `database.db`.

The `tasks` table is initialized when the server starts using a `CREATE TABLE IF NOT EXISTS` statement.

### 5.3 Data Persistence

Task information is stored in SQLite rather than being maintained exclusively in browser memory.

This allows task information to remain available when the page is refreshed or the server is restarted, provided the same database file is retained.

## 6. Limitations

The current API implementation has the following limitations:

- Request-body validation is not implemented.
- Authentication and authorization are not implemented.
- Error responses are not standardized.
- Update and delete operations do not verify whether a task was found.
- All task fields are replaced during an update request.

These limitations describe the current implementation and should be considered when extending the API.

## 7. Related Technologies

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime environment |
| Express.js | HTTP server and API routing |
| SQLite | Relational database management |
| CORS | Cross-origin request handling |
| JavaScript | Application logic and data processing |
