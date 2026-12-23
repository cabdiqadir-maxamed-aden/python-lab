# Day 5 assignment: technical writing lab

## Exercise A: Create a Python virtual environment and install a package

A virtual environment keeps one project’s packages separate from the rest of your computer. These steps use Windows PowerShell, with macOS and Linux commands where they differ.

### Prerequisites

- A computer running Windows, macOS or Linux
- Python 3 installed from [python.org](https://www.python.org/downloads/) or your system’s package manager (Ubuntu and Debian may also need `python3-venv`)
- An internet connection
- Permission to create folders on the computer

### Procedure

1. Open PowerShell (macOS or Linux: open Terminal). **Result:** a window with a blinking cursor appears.
2. Type `python --version` and press Enter (macOS or Linux: `python3 --version`). **Result:** a version number appears, such as `Python 3.12.4`.
3. Type `mkdir my_project` and press Enter. **Result:** a folder named `my_project` is created.
4. Type `cd my_project` and press Enter. **Result:** the prompt now shows `my_project`.
5. Type `python -m venv .venv` and press Enter (macOS or Linux: `python3 -m venv .venv`). **Result:** after a few seconds the prompt returns, and the project contains a `.venv` folder.
6. Type `.venv\Scripts\Activate.ps1` and press Enter (macOS or Linux: `source .venv/bin/activate`). **Result:** `(.venv)` appears at the start of the prompt.
7. Type `python -m pip install requests` and press Enter. **Result:** a line beginning `Successfully installed` appears and includes `requests`.
8. Type `python -m pip show requests` and press Enter. **Result:** the package name, version and location inside `.venv` appear.
9. Type `deactivate` and press Enter. **Result:** `(.venv)` disappears from the prompt.

### Screenshot description

**Figure 1 (after step 6):** A PowerShell window showing the activation command and, below it, a new prompt beginning with `(.venv)`. A red box highlights `(.venv)`. Caption: “The environment is active.”

### Troubleshooting

**Error:** `python is not recognized` (Windows) or `command not found` (macOS or Linux).

**Cause:** Python is not installed, or the terminal cannot find it.

**Fix:** On Windows, install Python from python.org, then close and reopen PowerShell. If the installer offers **Add python.exe to PATH**, select it. On macOS or Linux, use `python3` instead of `python`.

## Exercise B: API reference for creating a task

`POST /api/v1/projects/{projectId}/tasks`

Creates a new task in a project and assigns it to a project member. The caller must be signed in and belong to the project.

### Headers

| Header | Required | Value |
| --- | --- | --- |
| `Authorization` | Yes | `Bearer <access_token>` |
| `Content-Type` | Yes | `application/json` |

### Parameters

This endpoint takes no query parameters.

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `projectId` | Path | string | Yes | ID of the project, such as `prj_1042` |
| `title` | Body | string | Yes | Task title, 1 to 150 characters |
| `description` | Body | string | No | Task details, up to 2,000 characters |
| `assigneeId` | Body | string | Yes | User ID of a project member |
| `dueDate` | Body | string (date) | Yes | `YYYY-MM-DD`, today or later (UTC) |
| `priority` | Body | string | Yes | `low`, `medium` or `high` |

### Example request

```json
{
  "title": "Prepare user training materials",
  "description": "Draft the quick-start guide for new staff.",
  "assigneeId": "usr_2087",
  "dueDate": "2027-01-15",
  "priority": "high"
}
```

### Example successful response (201 Created)

```json
{
  "id": "tsk_58310",
  "projectId": "prj_1042",
  "title": "Prepare user training materials",
  "description": "Draft the quick-start guide for new staff.",
  "assigneeId": "usr_2087",
  "dueDate": "2027-01-15",
  "priority": "high",
  "createdBy": "usr_1001",
  "createdAt": "2026-12-23T06:45:00Z"
}
```

If `description` is omitted, the response returns it as `null`.

### Response codes

| Code | When it occurs |
| --- | --- |
| 201 Created | The task was created |
| 400 Bad Request | The body is not valid JSON |
| 401 Unauthorized | The access token is missing, invalid or expired |
| 403 Forbidden | The caller is not allowed to create tasks in this project |
| 404 Not Found | The project does not exist |
| 415 Unsupported Media Type | `Content-Type` is not `application/json` |
| 422 Unprocessable Content | A field is missing or invalid, or the assignee is not a project member |
| 429 Too Many Requests | The caller has exceeded the rate limit; wait before retrying |
| 500 Internal Server Error | An unexpected server error occurred |

### Example error response (422)

```json
{
  "error": {
    "code": "validation_failed",
    "message": "priority must be low, medium or high",
    "field": "priority"
  }
}
```
