# Database Structure

The Portal JB platform uses MongoDB as its database system. The database consists of four main collections that store different aspects of the application data.

## Overview of Collections

- [Tasks Collection](#tasks-collection) - Task listings with submissions
- [Grants Collection](#grants-collection) - Grant opportunities
- [Users Collection](#users-collection) - User profiles and quest tracking
- [Badges Collection](#badges-collection) - Skill and achievement badges

## Connection Information

Connect to the database using:
```
mongodb+srv://<username>:<password>@portal-cluster.mongodb.net/portal?retryWrites=true&w=majority
```

**Best Practice:** Store connection strings in environment variables, never in code.

## Tasks Collection

The tasks collection stores all task listings and their submissions.

### Key Fields:
- `id` (string, unique) - Task identifier
- `title`, `description`, `company`, `logo` - Basic task info
- `requirements` (array) - Task requirements
- `maxAccepted` (int) - Maximum accepted submissions
- `reward` (number) - Compensation amount
- `status` (enum: "open", "completed", "cancelled")
- `priority` (enum: "low", "medium", "high", "urgent")
- `skills` (array of objects) - Required skills with levels
- `submissions` (array of objects) - Task submissions

### Important Indexes:
- `{ id: 1 }` (unique) - Primary lookup
- `{ status: 1 }` - Status filtering
- `{ category: 1 }` - Category filtering
- `{ "skills.name": 1 }` - Skill matching
- `{ deadline: 1 }` - Deadline sorting
- `{ reward: -1 }` - Sort by highest reward
- `{ postedTime: -1 }` - Sort by newest

## Grants Collection

The grants collection stores information about grant opportunities available in the ecosystem.

### Key Fields:
- `id` (string, unique) - Grant identifier
- `title`, `description`, `entity`, `logo` - Basic info
- `amount` (string) - Grant amount 
- `deadline` (string) - Application deadline
- `skills` (array of objects) - Required skills

### Important Indexes:
- `{ id: 1 }` (unique) - Primary lookup
- `{ category: 1 }` - Category filtering
- `{ deadline: 1 }` - Deadline sorting
- `{ "skills.name": 1 }` - Skill matching

## Users Collection

The users collection stores user profiles, preferences, and contribution statistics.

### Key Fields:
- `basicInfo` - Email, display name, bio, wallet address
- `contactPreferences` - Communication preferences
- `preferences` - UI and opportunity preferences
- `skills` - Primary and secondary skills
- `reputation` - Metrics and badges
- `contributionStats` - Task completion statistics
- `quests` - Current tasks being worked on

### Important Indexes:
- `{ "basicInfo.email": 1 }` (unique) - Primary lookup
- `{ "basicInfo.walletAddress": 1 }` - Wallet lookup
- `{ "skills.primarySkills.name": 1 }` - Skill search
- `{ "reputation.overallScore": -1 }` - Sort by reputation

## Badges Collection

The badges collection stores information about achievement and skill badges.

### Key Fields:
- `name` (string, unique) - Badge name
- `description` (string) - Badge description
- `category` (enum: "skill", "achievement", "contribution")
- `difficulty` (enum: "beginner", "intermediate", "advanced")

### Important Indexes:
- `{ name: 1 }` (unique) - Badge lookup
- `{ category: 1 }` - Category filtering
- `{ difficulty: 1 }` - Difficulty filtering

## Common MongoDB Queries

### Finding Tasks By Skills
```javascript
db.tasks.find({ "skills.name": "React" })
```

### Finding Open Tasks With Highest Rewards
```javascript
db.tasks.find({ status: "open" }).sort({ reward: -1 })
```

### Finding Users By Skill Level
```javascript
db.users.find({ 
  "skills.primarySkills": { 
    $elemMatch: { 
      name: "React", 
      level: "advanced" 
    } 
  } 
})
```

### Updating Task Status
```javascript
db.tasks.updateOne(
  { id: "task-001" },
  { $set: { status: "completed" } }
)
```

## Common Development Patterns

### Submission Creation
```javascript
db.tasks.updateOne(
  { id: "task-001" },
  { 
    $push: { 
      submissions: {
        id: "submission-001",
        taskId: "task-001",
        applicantId: "user-email@example.com",
        submissions: ["link1", "link2"],
        grading: null,
        isAccepted: false
      }
    },
    $inc: { applicantCount: 1 }
  }
)
```

### Awarding Badges
```javascript
db.users.updateOne(
  { "basicInfo.email": "user@example.com" },
  {
    $push: {
      "reputation.badges": {
        name: "JavaScript Ninja",
        description: "Awarded for exceptional JavaScript skills",
        category: "skill",
        difficulty: "advanced"
      }
    }
  }
)
```

### Task Completion Update
```javascript
db.users.updateOne(
  { "basicInfo.email": "user@example.com" },
  {
    $inc: { 
      "contributionStats.totalTasksCompleted": 1,
      "contributionStats.totalRewardsEarned": 500
    },
    $set: {
      "quests.$[elem].status": "finished"
    }
  },
  {
    arrayFilters: [{ "elem.id": "task-001" }]
  }
)
```

## Schema Validation Benefits

- Ensures data consistency and prevents invalid entries
- Enforces enumerated values for status, priority, and skill levels
- Guarantees required fields are always present
- Maintains proper data types for all fields