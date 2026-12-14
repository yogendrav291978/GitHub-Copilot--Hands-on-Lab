# Hands-on Lab: Generate an Express.js API with CRUD Operations Using GitHub Copilot

**Course:** GitHub Copilot for Developers  
**Duration:** 75–90 minutes  
**Level:** Beginner to Intermediate  
**Lab type:** Instructor-guided hands-on exercise  
**Technologies:** GitHub Copilot, Node.js, Express.js, MongoDB, VS Code, PowerShell

## 1. Lab scenario

You are a backend developer working on an Employee Task Management System. Your organization needs a REST API that allows employees to create, retrieve, update, and delete tasks.

Instead of writing the entire backend manually, you will use GitHub Copilot Chat as your AI pair programmer to generate Express.js endpoints, connect to MongoDB, implement error handling, and identify security improvements.

### Learning objectives

By completing this lab, learners will be able to:

- Configure GitHub Copilot Chat for backend development.
- Generate REST API endpoints using Copilot.
- Connect an Express.js application to MongoDB.
- Implement CRUD operations.
- Generate error-handling logic using Copilot.
- Identify and address API security concerns.
- Refactor backend code using Copilot suggestions.

## Part 1: Configure GitHub Copilot Chat

**Duration:** 10 minutes

### Prerequisites

- Visual Studio Code
- A GitHub account with an active Copilot subscription
- GitHub Copilot enabled in VS Code
- Node.js LTS and npm
- MongoDB Community Server or MongoDB Atlas
- PowerShell

### Step 1: Verify GitHub Copilot

1. Open Visual Studio Code.
2. Sign in to GitHub.
3. Open GitHub Copilot Chat.
4. Select Agent mode.
5. Verify that Copilot can access the current workspace.

### Step 2: Create the project

Open the VS Code terminal and run:

```powershell
mkdir copilot-express-api
cd copilot-express-api

npm init -y

npm install express mongoose cors dotenv
npm install --save-dev nodemon

code .
```

### Step 3: Generate the initial project structure

Open Copilot Chat and submit the following prompt.

**Copilot Prompt 1**

> Act as an experienced Node.js backend developer.
>
> Create a well-structured Express.js REST API project for an Employee Task Management System.
>
> Use CommonJS modules, Express.js, MongoDB, and Mongoose.
>
> Organize the application into models, routes, controllers, middleware, and configuration folders.
>
> Add a health-check endpoint and appropriate npm scripts.
>
> Explain the generated project structure.

**Expected structure**

```text
copilot-express-api/
├── config/
│   └── db.js
├── controllers/
│   └── taskController.js
├── middleware/
│   └── errorHandler.js
├── models/
│   └── Task.js
├── routes/
│   └── taskRoutes.js
├── server.js
├── .env
├── .gitignore
└── package.json
```

**Checkpoint:** Copilot generates the project structure successfully.

## Part 2: Generate the MongoDB data model

**Duration:** 10 minutes

### Activity 1: Create the Task schema

Open GitHub Copilot Chat and submit the following prompt.

**Copilot Prompt 2**

> Generate a Mongoose Task model for an Employee Task Management API.
>
> Include:
>
> - `title`: required string, maximum 100 characters
> - `description`: optional string
> - `status`: Pending, In Progress, or Completed
> - `priority`: Low, Medium, or High
> - `createdAt` and `updatedAt` timestamps
>
> Add appropriate validation and default values.
>
> Save the model in `models/Task.js`.

**Expected generated code**

```javascript
const mongoose = require("mongoose");

const taskSchema = new mongoose.Schema(
  {
    title: {
      type: String,
      required: true,
      trim: true,
      maxlength: 100
    },

    description: {
      type: String,
      default: ""
    },

    status: {
      type: String,
      enum: ["Pending", "In Progress", "Completed"],
      default: "Pending"
    },

    priority: {
      type: String,
      enum: ["Low", "Medium", "High"],
      default: "Medium"
    }
  },
  {
    timestamps: true
  }
);

module.exports = mongoose.model("Task", taskSchema);
```

**Learner task:** Ask Copilot:

> Review the Task schema and suggest improvements to prevent invalid or unexpected data from being stored.

**Checkpoint:** The schema defines the required fields and validation rules.

## Part 3: Connect Express.js to MongoDB

**Duration:** 10 minutes

### Activity 2: Generate database connectivity

Open Copilot Chat and submit the following prompt.

**Copilot Prompt 3**

> Generate MongoDB connection logic using Mongoose.
>
> Requirements:
>
> - Read the connection string from `MONGODB_URI`.
> - Use async/await.
> - Handle connection failures.
> - Display a successful connection message.
> - Prevent the application from accepting requests before the initial database connection succeeds.
> - Do not hardcode credentials.
>
> Save the connection logic in `config/db.js` and integrate it with `server.js`.

### Step 1: Configure environment variables

Create a `.env` file:

```dotenv
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/employee_tasks
```

For MongoDB Atlas, replace the local connection string with the appropriate Atlas connection string.

Ensure `.gitignore` includes:

```gitignore
node_modules/
.env
```

### Step 2: Start the application

```powershell
node server.js
```

**Expected result**

```text
MongoDB connected successfully
Server running on port 5000
```

**Learner task:** Ask Copilot:

> Explain how the MongoDB connection works and what happens if the database is unavailable.

**Checkpoint:** The application successfully connects to MongoDB.

## Part 4: Generate REST API CRUD endpoints

**Duration:** 20 minutes

### Activity 3: Generate Express.js routes

Open Copilot Chat and submit the following prompt.

**Copilot Prompt 4**

> Generate REST API endpoints for the Employee Task Management System using Express.js and the existing Task Mongoose model.
>
> Implement:
>
> - `GET /api/tasks` to retrieve all tasks
> - `GET /api/tasks/:id` to retrieve one task
> - `POST /api/tasks` to create a task
> - `PUT /api/tasks/:id` to update a task
> - `DELETE /api/tasks/:id` to delete a task
>
> Use async/await, appropriate HTTP status codes, input validation, and centralized error handling.
>
> Separate route definitions from controller logic.

**Expected API endpoints**

| HTTP method | Endpoint | Operation | Success status |
| --- | --- | --- | --- |
| GET | `/api/tasks` | Retrieve all tasks | 200 |
| GET | `/api/tasks/:id` | Retrieve task by ID | 200 |
| POST | `/api/tasks` | Create task | 201 |
| PUT | `/api/tasks/:id` | Update task | 200 |
| DELETE | `/api/tasks/:id` | Delete task | 204 |

The implementation should consistently use the status codes defined in its API contract.

### Activity 4: Test the API using PowerShell

#### Test 1: Create a task

```powershell
$body = @{
    title = "Learn GitHub Copilot"
    description = "Complete Express.js API lab"
    status = "Pending"
    priority = "High"
} | ConvertTo-Json

$task = Invoke-RestMethod `
    -Uri "http://localhost:5000/api/tasks" `
    -Method Post `
    -ContentType "application/json" `
    -Body $body

$task
```

#### Test 2: Retrieve all tasks

```powershell
Invoke-RestMethod `
    -Uri "http://localhost:5000/api/tasks" `
    -Method Get
```

#### Test 3: Update a task

```powershell
$updateBody = @{
    status = "Completed"
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:5000/api/tasks/$($task._id)" `
    -Method Put `
    -ContentType "application/json" `
    -Body $updateBody
```

#### Test 4: Delete a task

```powershell
Invoke-RestMethod `
    -Uri "http://localhost:5000/api/tasks/$($task._id)" `
    -Method Delete
```

**Expected results**

- POST creates a task.
- GET retrieves saved tasks.
- PUT updates task details.
- DELETE removes the task.

**Checkpoint:** All CRUD operations work successfully.
