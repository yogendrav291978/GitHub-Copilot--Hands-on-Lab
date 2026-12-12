# Hands-on Lab: Generate an Express.js API with CRUD Operations Using GitHub Copilot

**Course:** GitHub Copilot for Developers  
**Lab duration:** 90–120 minutes  
**Level:** Intermediate  
**Development approach:** AI-assisted full-stack development and pair programming

## 1. Lab Scenario

You are a full-stack developer working for a software company that needs a To-Do Task Management Application. The application should allow users to create, view, update, and delete tasks.

Instead of manually writing the entire application, you will use GitHub Copilot as an AI pair programmer to accelerate frontend development, generate REST API endpoints, integrate MongoDB, and refactor code.

### Technologies

| Technology | Purpose |
| --- | --- |
| GitHub Copilot | AI-assisted code generation and refactoring |
| React | Frontend user interface |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | MongoDB object modeling |
| Axios | Frontend-to-backend API communication |
| GitHub Actions | CI/CD introduction |
| VS Code | Development environment |

## 2. Learning Objectives

By completing this lab, learners will be able to:

- Generate an Express.js REST API using GitHub Copilot.
- Implement CRUD operations using MongoDB.
- Generate a React frontend using Copilot.
- Connect React with Express.js using Axios.
- Refactor generated code using Copilot suggestions.
- Test REST API endpoints.
- Generate a basic GitHub Actions workflow.

## Part 1: Set Up the Development Environment

**Duration:** 10 minutes

### Prerequisites

Ensure the following are installed:

- Visual Studio Code
- GitHub Copilot
- Node.js (supported LTS version)
- npm
- MongoDB Community Server or MongoDB Atlas
- Git

### Step 1: Create the project

Open the VS Code terminal:

```bash
mkdir copilot-todo-app
cd copilot-todo-app

mkdir backend
mkdir frontend

code .
```

Expected project structure:

```text
copilot-todo-app/
├── backend/
└── frontend/
```

### Step 2: Initialize the backend

```bash
cd backend

npm init -y

npm install express mongoose cors dotenv
npm install --save-dev nodemon
```

### Step 3: Configure the backend

Ask GitHub Copilot Chat:

> **Copilot Prompt 1**
>
> Create a basic Express.js application in `server.js`. Configure JSON middleware, CORS for a React frontend running at `http://localhost:5173`, environment variables using dotenv, and MongoDB connectivity using Mongoose. Use port 5000 by default. Add a health-check endpoint at `/api/health` and appropriate error handling.

Expected output from Copilot:

- `server.js`
- MongoDB connection logic
- Express middleware
- API health-check endpoint

Create a `.env` file:

```dotenv
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/copilot_todo
```

> **Important:** Ensure `.env` is added to `.gitignore`. Do not commit database credentials.

### Step 4: Start the backend

```bash
node server.js
```

Test the health check at <http://localhost:5000/api/health>.

Expected response:

```json
{
  "status": "OK"
}
```

**Checkpoint:** Confirm the backend starts successfully and MongoDB connectivity is established.

## Part 2: Generate the MongoDB Data Model

**Duration:** 10 minutes

### Activity 1: Generate a Mongoose Schema

Create a folder:

```bash
mkdir models
```

Open GitHub Copilot Chat.

> **Copilot Prompt 2**
>
> Generate a Mongoose model named Task for a To-Do application. Include title as a required string, description as an optional string, completed as a Boolean with a default value of false, and timestamps. Add appropriate validation. Save the model in `models/Task.js`.

Expected generated model:

```javascript
const mongoose = require("mongoose");

const taskSchema = new mongoose.Schema(
  {
    title: {
      type: String,
      required: true,
      trim: true
    },
    description: {
      type: String,
      default: ""
    },
    completed: {
      type: Boolean,
      default: false
    }
  },
  {
    timestamps: true
  }
);

module.exports = mongoose.model("Task", taskSchema);
```

**Learner task:** Ask Copilot:

> Improve the Task schema by adding a maximum title length of 100 characters and appropriate validation messages.

**Checkpoint:** Verify the schema supports task creation and validation.

## Part 3: Generate Express.js CRUD APIs

**Duration:** 20 minutes

### Activity 2: Generate REST API Endpoints

Create a `routes` folder:

```bash
mkdir routes
```

Open Copilot Chat.

> **Copilot Prompt 3**
>
> Generate Express.js REST API routes for a To-Do application using the existing Task Mongoose model. Implement CRUD operations to create, retrieve, update, and delete tasks. Use async/await, appropriate HTTP status codes, input validation, and error handling. Save the routes in `routes/taskRoutes.js` and register them under `/api/tasks` in `server.js`.

Expected API endpoints:

| HTTP method | Endpoint | Operation |
| --- | --- | --- |
| GET | `/api/tasks` | Retrieve all tasks |
| GET | `/api/tasks/:id` | Retrieve a specific task |
| POST | `/api/tasks` | Create a new task |
| PUT | `/api/tasks/:id` | Update an existing task |
| DELETE | `/api/tasks/:id` | Delete a task |

### Activity 3: Test CRUD Operations

Use PowerShell or an API testing tool.

#### Create a task

```powershell
$body = @{
    title = "Learn GitHub Copilot"
    description = "Complete the Express.js API lab"
    completed = $false
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:5000/api/tasks" `
    -Method Post `
    -ContentType "application/json" `
    -Body $body
```

#### Retrieve all tasks

```powershell
Invoke-RestMethod `
    -Uri "http://localhost:5000/api/tasks" `
    -Method Get
```

#### Update a task

Replace `<task-id>` with the MongoDB ID returned when the task was created.

```powershell
$body = @{
    completed = $true
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:5000/api/tasks/<task-id>" `
    -Method Put `
    -ContentType "application/json" `
    -Body $body
```

#### Delete a task

```powershell
Invoke-RestMethod `
    -Uri "http://localhost:5000/api/tasks/<task-id>" `
    -Method Delete
```

**Checkpoint:** Verify that:

- Tasks can be created.
- Tasks can be retrieved.
- Tasks can be updated.
- Tasks can be deleted.
- Invalid task IDs return appropriate errors.

## Part 4: Generate the React Frontend

**Duration:** 20 minutes

### Activity 4: Create a React Application

Open a new terminal from the project root:

```bash
cd frontend

npm create vite@latest . -- --template react
npm install
npm install axios
npm run dev
```

Open <http://localhost:5173>.

### Activity 5: Generate the To-Do Form

Open GitHub Copilot Chat.

> **Copilot Prompt 4**
>
> Create a modern responsive React To-Do application. Include a form with task title and description fields, an Add Task button, and a list of tasks. Each task should have Edit, Complete, and Delete buttons. Use functional components, React hooks, and CSS for a clean responsive design. Initially use local state for task management.

Expected UI features:

- Task creation form
- Task list
- Complete task checkbox or button
- Edit task functionality
- Delete task functionality
- Responsive layout

### Activity 6: Refactor the React Components

Ask Copilot:

> **Copilot Prompt 5**
>
> Refactor the React To-Do application into reusable components named `TaskForm`, `TaskList`, and `TaskItem`. Use props to communicate between components. Keep state management in the parent `App` component. Preserve all existing functionality.

Expected structure:

```text
frontend/
└── src/
    ├── components/
    │   ├── TaskForm.jsx
    │   ├── TaskList.jsx
    │   └── TaskItem.jsx
    ├── App.jsx
    └── App.css
```

**Checkpoint:** Confirm tasks can be added, edited, completed, and deleted using React state.

## Part 5: Connect React with Express Using Axios

**Duration:** 15 minutes

### Activity 7: Generate API Integration

Open GitHub Copilot Chat.

> **Copilot Prompt 6**
>
> Connect the React To-Do application to the Express.js backend using Axios. Create a reusable API service in `src/services/taskService.js`. Implement functions to retrieve, create, update, and delete tasks using `http://localhost:5000/api/tasks`. Update the React components to use these API functions instead of local-only task storage. Include loading states and error handling.

Expected API service:

```javascript
import axios from "axios";

const API_URL =
  import.meta.env.VITE_API_URL ||
  "http://localhost:5000/api/tasks";

export const getTasks = () =>
  axios.get(API_URL);

export const createTask = (task) =>
  axios.post(API_URL, task);

export const updateTask = (id, task) =>
  axios.put(`${API_URL}/${id}`, task);

export const deleteTask = (id) =>
  axios.delete(`${API_URL}/${id}`);
```

### Activity 8: Use React Hooks

Ask Copilot:

> **Copilot Prompt 7**
>
> Update `App.jsx` to use `useEffect` for loading tasks when the component mounts and `useState` for managing tasks, loading status, and errors. Refresh the task list after successful CRUD operations. Prevent duplicate submissions and display user-friendly error messages.

**Learner task:** Test the application end-to-end:

1. Add a task using the React form.
2. Verify the task appears in MongoDB.
3. Update the task.
4. Mark the task as completed.
5. Delete the task.
6. Refresh the browser and verify that saved tasks persist.

**Checkpoint:** Confirm the frontend communicates successfully with the backend.

## Part 6: Refactor Code Using GitHub Copilot

**Duration:** 15 minutes

### Activity 9: Refactor Backend Code

Open `taskRoutes.js` and ask Copilot:

> **Copilot Prompt 8**
>
> Review the Express.js CRUD API implementation and suggest improvements for readability, maintainability, error handling, and code reuse. Refactor the code using a controller-based architecture. Separate route definitions from business logic while preserving API behavior.

Expected structure:

```text
backend/
├── controllers/
│   └── taskController.js
├── models/
│   └── Task.js
├── routes/
│   └── taskRoutes.js
└── server.js
```

### Activity 10: Refactor Frontend Code

Ask Copilot:

> **Copilot Prompt 9**
>
> Review the React application for duplicated logic, unnecessary state updates, and opportunities to improve component reusability. Suggest improvements and refactor the code without changing the user experience.

#### Discussion

Ask learners:

- What duplicated code did Copilot identify?
- How did Copilot improve the application structure?
- Did the refactoring preserve functionality?
- Were any Copilot suggestions incorrect or unnecessary?

**Checkpoint:** Re-run the CRUD tests after refactoring.

## Part 7: Introduction to GitHub Actions

**Duration:** 10 minutes

Explain to learners:

> GitHub Actions can automate build, test, and deployment workflows whenever code is pushed to a repository.
>
> For this activity, learners will create a basic continuous integration workflow. Actual deployment is an optional extension.

### Activity 11: Generate a CI Workflow

> **Copilot Prompt 10**
>
> Generate a GitHub Actions workflow for my React and Express.js To-Do application. Trigger it on pushes and pull requests to the main branch. Use a supported Node.js LTS version. Install dependencies separately for frontend and backend, run available tests, and build the React frontend. Do not require MongoDB unless integration tests need it.

Create:

```text
.github/
└── workflows/
    └── ci.yml
```

Example workflow:

```yaml
name: To-Do App CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: |
            frontend/package-lock.json
            backend/package-lock.json

      - name: Install backend dependencies
        run: npm ci
        working-directory: backend

      - name: Install frontend dependencies
        run: npm ci
        working-directory: frontend

      - name: Build frontend
        run: npm run build
        working-directory: frontend
```

This workflow validates installation and frontend compilation. It does not yet execute tests or deploy the application.

**Learner task:**

1. Push the project to GitHub.
2. Open the repository's Actions tab.
3. Observe the workflow execution.
4. Review the workflow logs.
5. Identify whether the build succeeded.

### Optional Deployment Challenge

Ask Copilot:

> Extend the GitHub Actions workflow to deploy the React frontend and Express backend to appropriate hosting services. Explain the required deployment credentials, GitHub Secrets, environment variables, and MongoDB connection configuration. Do not hardcode secrets.

## Part 8: Final Challenge

**Duration:** 10 minutes

### Challenge: Enhance the To-Do Application

Ask learners to choose one feature:

| Level | Challenge |
| --- | --- |
| Beginner | Add a task priority field |
| Beginner | Add task completion filtering |
| Intermediate | Add task search functionality |
| Intermediate | Add task due dates |
| Advanced | Add pagination to the Express API |
| Advanced | Generate automated API tests using Copilot |

Suggested Copilot prompt:

> Act as my full-stack pair programmer. Enhance the existing React, Express.js, and MongoDB To-Do application by implementing [selected feature]. First analyze the existing code, explain the proposed changes, and then generate the implementation. Preserve existing functionality and suggest appropriate tests.

### Lab Validation Checklist

| Requirement | Completed |
| --- | --- |
| Express.js server running | ☐ |
| MongoDB connected | ☐ |
| Task model created | ☐ |
| GET API working | ☐ |
| POST API working | ☐ |
| PUT API working | ☐ |
| DELETE API working | ☐ |
| React frontend generated | ☐ |
| Axios integration working | ☐ |
| Tasks persist in MongoDB | ☐ |
| Backend code refactored | ☐ |
| Frontend code refactored | ☐ |
| GitHub Actions workflow executed | ☐ |

## Instructor Debrief (3–5 Minutes)

### Discussion Questions

- How did GitHub Copilot accelerate Express.js API development?
- How did Copilot help generate the React frontend?
- What role did Axios play in connecting frontend and backend?
- How did Copilot support code refactoring?
- How can GitHub Actions automate build, testing, and deployment processes?

### Key Learning Takeaway

GitHub Copilot can support the entire full-stack development lifecycle, from generating React components and Express.js CRUD APIs to integrating MongoDB, refactoring code, and creating GitHub Actions workflows. However, developers must review generated code, test functionality, validate security, and ensure that the application meets business requirements.

## Expected Lab Deliverables

At the end of this hands-on lab, learners should have:

- React To-Do Application with a responsive interface.
- Express.js REST API supporting CRUD operations.
- MongoDB integration for persistent task storage.
- Axios integration connecting the frontend and backend.
- Refactored codebase with reusable components and controllers.
- GitHub Actions CI workflow for automated builds.

> **Instructor recommendation:** For a 90-minute classroom delivery, make the GitHub Actions deployment extension optional and prioritize completing the working full-stack CRUD application and Copilot-assisted refactoring.
