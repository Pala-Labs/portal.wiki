# Contributor Endpoints

## Register Contributor
```http
POST /api/contributor/register
```

Registers a new contributor in the system.

**Request Body:**
```json
{
  "basicInfo": {
    "email": "string",
    "password": "string",
    "name": "string"
  },
  "walletAddress": "string"
}
```

**Response:**
```json
{
  "message": "Contributor registered successfully",
  "contributor": {
    "_id": "string",
    "basicInfo": {
      "email": "string",
      "name": "string"
    },
    "walletAddress": "string",
    "createdAt": "ISO date string",
    "updatedAt": "ISO date string"
  }
}
```

## Login Contributor
```http
POST /api/contributor/login
```

Logs in a contributor.

**Request Body:**
```json
{
  "email": "string",
  "password": "string"
}
```

**Response:**
```json
{
  "message": "Login successful",
  "token": "string",
  "contributor": {
    "_id": "string",
    "basicInfo": {
      "email": "string",
      "name": "string"
    },
    "walletAddress": "string"
  }
}
```

## Get Contributor Profile
```http
GET /api/contributor/profile
```

Retrieves the current contributor's profile.

**Response:**
```json
{
  "id": "string",
  "basicInfo": {
    "email": "string",
    "name": "string"
  },
  "walletAddress": "string",
  "createdAt": "ISO date string",
  "updatedAt": "ISO date string"
}
```

## Update Contributor Profile
```http
PUT /api/contributor/update
```

Updates the current contributor's profile.

**Request Body:**
```json
{
  "basicInfo": {
    "name": "string"
  }
}
```

**Response:**
```json
{
  "message": "Profile updated successfully",
  "contributor": {
    "_id": "string",
    "basicInfo": {
      "email": "string",
      "name": "string"
    },
    "walletAddress": "string",
    "updatedAt": "ISO date string"
  }
}
```

## Delete Contributor
```http
DELETE /api/contributor/delete
```

Deletes the current contributor's account.

**Response:**
```json
{
  "message": "Contributor deleted successfully"
}
```

## Implementation Example

```javascript
// Example: Registering a new contributor
const registerContributor = async (userData) => {
  try {
    const response = await fetch('/api/contributor/register', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(userData),
    });
    
    const data = await response.json();
    
    if (!response.ok) {
      throw new Error(data.message || 'Failed to register');
    }
    
    return data;
  } catch (error) {
    console.error('Error registering contributor:', error);
    throw error;
  }
};

// Example: Logging in a contributor
const loginContributor = async (email, password) => {
  try {
    const response = await fetch('/api/contributor/login', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ email, password }),
    });
    
    const data = await response.json();
    
    if (!response.ok) {
      throw new Error(data.message || 'Failed to login');
    }
    
    // Store token in localStorage or sessionStorage
    localStorage.setItem('authToken', data.token);
    
    return data;
  } catch (error) {
    console.error('Error logging in:', error);
    throw error;
  }
};
```