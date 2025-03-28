# Submission Endpoints

## Create Submission
```http
POST /api/submission
```

Creates a new submission for a task.

**Request Body:**
```json
{
  "submission": {
    "taskId": "string",
    "walletAddress": "string",
    "submissionTime": "ISO date string",
    "status": "pending" | "accepted" | "rejected",
    "isAccepted": boolean,
    "submissions": ["string (URL)"]
  }
}
```

**Response:**
```json
{
  "message": "Submission created successfully",
  "submission": {
    "_id": "string",
    "id": "string",
    "taskId": "string",
    "walletAddress": "string",
    "submissionTime": "ISO date string",
    "status": "string",
    "isAccepted": boolean,
    "submissions": ["string"],
    "createdAt": "ISO date string",
    "updatedAt": "ISO date string"
  }
}
```

## Get Submissions
```http
GET /api/submission
```

Retrieves submissions based on query parameters.

**Query Parameters:**
- `taskId`: Filter submissions by task ID
- `walletAddress`: Filter submissions by wallet address

**Response:**
```json
{
  "message": "Submissions retrieved successfully",
  "submissions": [
    {
      "_id": "string",
      "id": "string",
      "taskId": "string",
      "walletAddress": "string",
      "submissionTime": "ISO date string",
      "status": "string",
      "isAccepted": boolean,
      "submissions": ["string"],
      "createdAt": "ISO date string",
      "updatedAt": "ISO date string"
    }
  ]
}
```

## Delete Submission
```http
DELETE /api/submission
```

Deletes a submission from the system.

**Request Body:**
```json
{
  "submissionId": "string"
}
```

**Response:**
```json
{
  "message": "Submission deleted successfully"
}
```

## Update Submission Status
```http
PUT /api/submission/status
```

Updates the status of an existing submission.

**Request Body:**
```json
{
  "submissionId": "string",
  "status": "pending" | "accepted" | "rejected",
  "isAccepted": boolean
}
```

**Response:**
```json
{
  "message": "Submission status updated successfully",
  "submission": {
    "_id": "string",
    "id": "string",
    "taskId": "string",
    "walletAddress": "string",
    "submissionTime": "ISO date string",
    "status": "string",
    "isAccepted": boolean,
    "submissions": ["string"],
    "updatedAt": "ISO date string"
  }
}
```

## Implementation Example

```javascript
// Example: Creating a new submission
const createSubmission = async (submissionData) => {
  try {
    const response = await fetch('/api/submission', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ submission: submissionData }),
    });
    
    const data = await response.json();
    
    if (!response.ok) {
      throw new Error(data.message || 'Failed to create submission');
    }
    
    return data;
  } catch (error) {
    console.error('Error creating submission:', error);
    throw error;
  }
};

// Example: Fetching submissions for a specific task
const getTaskSubmissions = async (taskId) => {
  try {
    const response = await fetch(`/api/submission?taskId=${taskId}`);
    
    const data = await response.json();
    
    if (!response.ok) {
      throw new Error(data.message || 'Failed to fetch submissions');
    }
    
    return data.submissions;
  } catch (error) {
    console.error('Error fetching submissions:', error);
    throw error;
  }
};
```