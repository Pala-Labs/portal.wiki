# Developer Guide

This guide provides information for developers working on the Portal JB project, including architecture design, error handling, and contribution guidelines.

## Architecture Overview

Portal JB follows a modular architecture with separation of concerns:

- **Controllers**: Handle HTTP requests and responses
- **Services**: Contain business logic
- **Models**: Define database schemas and data validation
- **Routes**: Define API endpoints
- **Middleware**: Handle cross-cutting concerns like authentication and error handling
- **Utils**: Provide utility functions

## Project Structure

```
portal-jb-backend/
├── src/
│   ├── controllers/     # Request handlers
│   ├── models/          # Database schemas
│   ├── services/        # Business logic
│   ├── routes/          # API routes
│   ├── middleware/      # Request processing middleware
│   ├── utils/           # Utility functions
│   ├── config/          # Configuration files
│   └── app.js           # Application entry point
├── tests/               # Test files
├── .env                 # Environment variables
├── package.json         # Project dependencies
└── README.md            # Project documentation
```

## Development Workflow

1. Create a feature branch from `main`
2. Implement the feature or fix
3. Write tests for the changes
4. Run tests locally and ensure they pass
5. Submit a pull request for review

## Coding Standards

- Follow the [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- Use ESLint for code linting
- Use Prettier for code formatting
- Write JSDoc comments for functions and classes
- Keep functions small and focused on a single responsibility
- Use meaningful variable and function names

## Error Handling

The API uses a consistent error handling pattern. For details, see the [Error Handling](Error-Handling) page.

## Testing

Write tests for:
- API endpoints
- Service functions
- Model validations
- Utility functions

Run tests with:

```bash
# Run all tests
npm test

# Run API tests only
npm run test:api

# Run with coverage
npm run test:coverage
```

## Documentation

- Document all API endpoints
- Update the README when adding new features
- Maintain up-to-date JSDoc comments

## Dependency Management

- Keep dependencies up-to-date
- Regularly check for security vulnerabilities
- Use semantic versioning for the project

## Database Operations

- Use Mongoose for MongoDB interactions
- Follow the schema designs defined in the [Database Structure](Database-Structure) page
- Use transactions for operations that modify multiple collections

## Contributing

See the [Contributing Guidelines](Contributing-Guidelines) for details on how to contribute to the project.

## Common Issues and Solutions

### Connection Issues

If you're having trouble connecting to the database:

```javascript
// Check connection status
mongoose.connection.on('error', (err) => {
  console.error('MongoDB connection error:', err);
  // Implement reconnection logic here
});

// Reconnection logic
const connectWithRetry = () => {
  console.log('MongoDB connection with retry');
  mongoose.connect(process.env.MONGODB_URI, options)
    .catch(() => {
      console.log('MongoDB connection unsuccessful, retry after 5 seconds');
      setTimeout(connectWithRetry, 5000);
    });
};
```

### Authentication Issues

If you're encountering authentication issues:

```javascript
// Debug authentication middleware
app.use((req, res, next) => {
  console.log('Auth Debug:', {
    hasToken: Boolean(req.cookies.token),
    path: req.path,
    method: req.method
  });
  next();
});
```

### Performance Optimization

For optimizing database queries:

```javascript
// Use projection to fetch only needed fields
db.users.find({ "skills.name": "React" }, { basicInfo: 1, skills: 1 });

// Use lean() for read-only operations
const users = await User.find().lean();
```