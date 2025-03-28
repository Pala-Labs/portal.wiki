# Task Endpoints

## Create Task
```http
POST /api/task/create
```

Creates a new task in the system.

**Request Body:**
```json
{
  "title": "string",
  "description": "string",
  "category": ["string"],
  "skills": ["string"],
  "requirements": ["string"],
  "deliverables": ["string"],
  "reward": number,
  "deadline": "ISO date string",
  "priority": "low" | "medium" | "high",
  "logo": "string (URL)"
}
```

**Response:**
```json
{
  "message": "Task created successfully",
  "task": {
    "_id": "string",
    "title": "string",
    "description": "string",
    "category": ["string"],
    "skills": ["string"],
    "requirements": ["string"],
    "deliverables": ["string"],
    "reward": number,
    "deadline": "ISO date string",
    "priority": "string",
    "logo": "string",
    "sponsorId": "string",
    "status": "open",
    "submissions": [],
    "createdAt": "ISO date string",
    "updatedAt": "ISO date string"
  }
}
```

## Fetch All Tasks
```http
POST /api/task/fetch
```

Retrieves all tasks from the system with optional filtering.

**Request Body:**
```json
{
  "page": number,
  "limit": number,
  "category": ["string"],
  "skills": ["string"],
  "status": "open" | "in_progress" | "completed" | "cancelled"
}
```

**Response:**
```json
{
  "tasks": [
    {
      "_id": "string",
      "title": "string",
      "description": "string",
      "category": ["string"],
      "skills": ["string"],
      "requirements": ["string"],
      "deliverables": ["string"],
      "reward": number,
      "deadline": "ISO date string",
      "priority": "string",
      "logo": "string",
      "sponsorId": "string",
      "status": "string",
      "submissions": ["string"],
      "createdAt": "ISO date string",
      "updatedAt": "ISO date string"
    }
  ]
}
```

## Fetch Task by ID
```http
POST /api/task/fetch
```

Retrieves specific tasks by their IDs.

**Request Body:**
```json
{
  "ids": ["string"]
}
```

**Response:**
```json
{
  "tasks": [
    {
      "_id": "string",
      "title": "string",
      "description": "string",
      "category": ["string"],
      "skills": ["string"],
      "requirements": ["string"],
      "deliverables": ["string"],
      "reward": number,
      "deadline": "ISO date string",
      "priority": "string",
      "logo": "string",
      "sponsorId": "string",
      "status": "string",
      "submissions": ["string"],
      "createdAt": "ISO date string",
      "updatedAt": "ISO date string"
    }
  ]
}
```

## Update Task
```http
PUT /api/task/update
```

Updates an existing task.

**Request Body:**
```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "category": ["string"],
  "skills": ["string"],
  "requirements": ["string"],
  "deliverables": ["string"],
  "reward": number,
  "deadline": "ISO date string",
  "priority": "low" | "medium" | "high",
  "logo": "string (URL)",
  "status": "open" | "in_progress" | "completed" | "cancelled"
}
```

**Response:**
```json
{
  "message": "Task updated successfully",
  "task": {
    "_id": "string",
    "title": "string",
    "description": "string",
    "category": ["string"],
    "skills": ["string"],
    "requirements": ["string"],
    "deliverables": ["string"],
    "reward": number,
    "deadline": "ISO date string",
    "priority": "string",
    "logo": "string",
    "sponsorId": "string",
    "status": "string",
    "submissions": ["string"],
    "createdAt": "ISO date string",
    "updatedAt": "ISO date string"
  }
}
```

## Delete Task
```http
DELETE /api/task
```

Deletes a task from the system.

**Request Body:**
```json
{
  "id": "string"
}
```

**Response:**
```json
{
  "message": "Task deleted successfully"
}
```

## Implementation Example

```javascript
// Example: Creating a new task
const createTask = async (taskData) => {
  try {
    const response = await fetch('/api/task/create', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(taskData),
    });
    
    const data = await response.json();
    
    if (!response.ok) {
      throw new Error(data.message || 'Failed to create task');
    }
    
    return data;
  } catch (error) {
    console.error('Error creating task:', error);
    throw error;
  }
};
```