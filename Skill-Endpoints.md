# Skill Endpoints

## Create Skill
```http
POST /api/skill/create
```

Creates a new skill in the system.

**Request Body:**
```json
{
  "name": "string"
}
```

**Response:**
```json
{
  "message": "Skill created successfully",
  "skill": {
    "_id": "string",
    "name": "string",
    "createdAt": "ISO date string",
    "updatedAt": "ISO date string"
  }
}
```

## Get All Skills
```http
GET /api/skill/all
```

Retrieves all skills from the system.

**Response:**
```json
[
  {
    "_id": "string",
    "name": "string",
    "createdAt": "ISO date string",
    "updatedAt": "ISO date string"
  }
]
```

## Update Skill
```http
PUT /api/skill
```

Updates an existing skill.

**Request Body:**
```json
{
  "id": "string",
  "updated": {
    "name": "string"
  }
}
```

**Response:**
```json
{
  "message": "Skill updated successfully",
  "skill": {
    "_id": "string",
    "name": "string",
    "updatedAt": "ISO date string"
  }
}
```

## Delete Skill
```http
DELETE /api/skill
```

Deletes a skill from the system.

**Request Body:**
```json
{
  "id": "string"
}
```

**Response:**
```json
{
  "message": "Skill deleted successfully"
}
```

## Implementation Example

```javascript
// Example: Creating a new skill
const createSkill = async (skillName) => {
  try {
    const response = await fetch('/api/skill/create', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ name: skillName }),
    });
    
    const data = await response.json();
    
    if (!response.ok) {
      throw new Error(data.message || 'Failed to create skill');
    }
    
    return data;
  } catch (error) {
    console.error('Error creating skill:', error);
    throw error;
  }
};

// Example: Fetching all skills
const getAllSkills = async () => {
  try {
    const response = await fetch('/api/skill/all');
    
    const data = await response.json();
    
    if (!response.ok) {
      throw new Error('Failed to fetch skills');
    }
    
    return data;
  } catch (error) {
    console.error('Error fetching skills:', error);
    throw error;
  }
};
```