# Task API

A simple CRUD API built with Python and FastAPI for the FlyRank Backend Development Track Week 2 assignment.

The API manages a to-do list using in-memory storage. It supports creating, reading, updating, and deleting tasks.

## Features

- Create a task
- View all tasks
- View a single task
- Update a task
- Delete a task
- Input validation
- Error handling with appropriate HTTP status codes
- Interactive Swagger UI documentation
- In-memory task storage

## Technologies Used

- Python
- FastAPI
- Uvicorn
- Swagger UI
- Git & GitHub

## Installation

Clone the repository and enter the project folder:

```bash
git clone YOUR-GITHUB-REPOSITORY-URL
cd task-api
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install the required packages:

```bash
pip install fastapi uvicorn
```

## Run the API

Start the server with:

```bash
python -m uvicorn main:app --reload
```

The API will run at:

`http://localhost:8000`

Swagger UI is available at:

`http://localhost:8000/docs`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API information |
| GET | `/health` | Check server health |
| GET | `/tasks` | Get all tasks |
| GET | `/tasks/{task_id}` | Get one task |
| POST | `/tasks` | Create a new task |
| PUT | `/tasks/{task_id}` | Update a task |
| DELETE | `/tasks/{task_id}` | Delete a task |

## Example Task

```json
{
  "id": 1,
  "title": "Learn FastAPI",
  "done": false
}
```

## Example curl Request

```bash
curl -i http://localhost:8000/tasks
```

Example response:

```text
HTTP/1.1 200 OK
content-type: application/json

[
  {"id":1,"title":"Learn FastAPI","done":false},
  {"id":2,"title":"Build CRUD API","done":false},
  {"id":3,"title":"Test the API","done":true}
]
```

## Status Codes

The API uses the following status codes:

- `200` — Successful request
- `201` — Task successfully created
- `204` — Task successfully deleted
- `400` — Invalid request
- `404` — Task not found

## Swagger UI

The API can be tested using the interactive Swagger UI at `/docs`.

### Swagger Screenshot

![Swagger UI](swagger.png)

## In-Memory Storage

This project intentionally uses in-memory storage instead of a database. This means tasks created while the server is running will be lost when the server restarts.

This helped me understand why persistent databases are needed in real applications.

## What I Learned

Through this project, I learned how CRUD operations map to HTTP methods, how APIs handle requests and responses, how HTTP status codes communicate results, how to validate incoming data, and how FastAPI automatically generates interactive API documentation with Swagger UI.