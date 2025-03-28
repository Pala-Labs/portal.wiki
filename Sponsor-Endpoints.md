# Sponsor Endpoints

## Register Sponsor
```http
POST /api/sponsor/register
```

Registers a new sponsor in the system.

**Request Body:**
```json
{
  "profile": {
    "name": "string",
    "description": "string",
    "website": "string (URL)",
    "logo": "string (URL)",
    "contactEmail": "string",
    "walletAddress": "string",
    "categories": ["string"],
    "x": "string (URL)",
    "discord": "string (URL)",
    "telegram": "string (URL)"
  }
}
```

**Response:**
```json
{
  "message": "Sponsor registered successfully",
  "sponsor": {
    "_id": "string",
    "profile": {
      "name": "string",
      "description": "string",
      "website": "string",
      "logo": "string",
      "contactEmail": "string",
      "walletAddress": "string",
      "categories": ["string"],
      "x": "string",
      "discord": "string",
      "telegram": "string"
    },
    "createdAt": "ISO date string",
    "updatedAt": "ISO date string"
  }
}
```

## Login Sponsor
```http
POST /api/sponsor/login
```

Logs in a sponsor.

**Request Body:**
```json
{
  "wallet": "string"
}
```

**Response:**
```json
{
  "message": "Login successful",
  "sponsor": {
    "_id": "string",
    "profile": {
      "name": "string",
      "description": "string",
      "website": "string",
      "logo": "string",
      "contactEmail": "string",
      "walletAddress": "string",
      "categories": ["string"],
      "x": "string",
      "discord": "string",
      "telegram": "string"
    }
  }
}
```

## Get Sponsor Profile
```http
GET /api/sponsor/profile
```

Retrieves the current sponsor's profile.

**Response:**
```json
{
  "id": "string",
  "profile": {
    "name": "string",
    "description": "string",
    "website": "string",
    "logo": "string",
    "contactEmail": "string",
    "walletAddress": "string",
    "categories": ["string"],
    "x": "string",
    "discord": "string",
    "telegram": "string"
  },
  "createdAt": "ISO date string",
  "updatedAt": "ISO date string"
}
```

## Update Sponsor Profile
```http
PUT /api/sponsor/update
```

Updates the current sponsor's profile.

**Request Body:**
```json
{
  "profile": {
    "name": "string",
    "description": "string",
    "website": "string",
    "logo": "string",
    "contactEmail": "string",
    "categories": ["string"],
    "x": "string",
    "discord": "string",
    "telegram": "string"
  }
}
```

**Response:**
```json
{
  "message": "Profile updated successfully",
  "sponsor": {
    "_id": "string",
    "profile": {
      "name": "string",
      "description": "string",
      "website": "string",
      "logo": "string",
      "contactEmail": "string",
      "walletAddress": "string",
      "categories": ["string"],
      "x": "string",
      "discord": "string",
      "telegram": "string"
    },
    "updatedAt": "ISO date string"
  }
}
```

## Delete Sponsor
```http
DELETE /api/sponsor/delete
```

Deletes the current sponsor's account.

**Response:**
```json
{
  "message": "Sponsor deleted successfully"
}
```

## Get Sponsor Tasks
```http
GET /api/sponsor/tasks
```

Retrieves all tasks created by the current sponsor.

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
      "status": "string",
      "submissions": ["string"],
      "createdAt": "ISO date string",
      "updatedAt": "ISO date string"
    }
  ]
}
```

## Implementation Example

```javascript
// Example: Registering a new sponsor
const registerSponsor = async (profileData) => {
  try {
    const response = await fetch('/api/sponsor/register', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ profile: profileData }),
    });
    
    const data = await response.json();
    
    if (!response.ok) {
      throw new Error(data.message || 'Failed to register');
    }
    
    return data;
  } catch (error) {
    console.error('Error registering sponsor:', error);
    throw error;
  }
};

// Example: Logging in a sponsor
const loginSponsor = async (wallet) => {
  try {
    const response = await fetch('/api/sponsor/login', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ wallet }),
    });
    
    const data = await response.json();
    
    if (!response.ok) {
      throw new Error(data.message || 'Failed to login');
    }
    
    return data;
  } catch (error) {
    console.error('Error logging in:', error);
    throw error;
  }
};
```