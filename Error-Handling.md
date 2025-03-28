# Error Handling

This page details the error handling approach used in the Portal JB backend.

## Error Response Format

All error responses follow a consistent format:

```json
{
  "status": "fail|error",
  "message": "Error message",
  "stack": "Stack trace (development only)"
}
```

- `status`: Indicates the type of error
  - `fail`: Business logic or validation errors (HTTP 400-499)
  - `error`: Server errors (HTTP 500)
- `message`: Human-readable description of the error
- `stack`: Stack trace (only included in development environments)

## Error Types

### AppError Class

The application uses a custom `AppError` class to create consistent error objects:

```javascript
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.statusCode = statusCode;
    this.status = `${statusCode}`.startsWith('4') ? 'fail' : 'error';
    this.isOperational = true;

    Error.captureStackTrace(this, this.constructor);
  }
}
```

### Common Error Status Codes

The API uses standard HTTP status codes:

- `400` Bad Request - Invalid input data
- `401` Unauthorized - Missing or invalid authentication
- `403` Forbidden - Valid authentication but insufficient permissions
- `404` Not Found - Requested resource doesn't exist
- `409` Conflict - Request conflicts with the current state of the server
- `422` Unprocessable Entity - Validation errors
- `429` Too Many Requests - Rate limit exceeded
- `500` Internal Server Error - Server-side error

## Global Error Handler

The application includes a global error handling middleware:

```javascript
const globalErrorHandler = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || 'error';

  if (process.env.NODE_ENV === 'development') {
    sendErrorDev(err, res);
  } else if (process.env.NODE_ENV === 'production') {
    let error = { ...err };
    error.message = err.message;

    if (error.code === 11000) error = handleDuplicateFieldsDB(error);
    if (error.name === 'ValidationError') error = handleValidationErrorDB(error);
    if (error.name === 'JsonWebTokenError') error = handleJWTError();
    if (error.name === 'TokenExpiredError') error = handleJWTExpiredError();

    sendErrorProd(error, res);
  }
};
```

## Error Handling Per Environment

### Development

In development mode, detailed error information is provided:

```javascript
const sendErrorDev = (err, res) => {
  res.status(err.statusCode).json({
    status: err.status,
    message: err.message,
    stack: err.stack,
    error: err
  });
};
```

### Production

In production mode, only essential information is returned:

```javascript
const sendErrorProd = (err, res) => {
  // Operational, trusted error: send message to client
  if (err.isOperational) {
    res.status(err.statusCode).json({
      status: err.status,
      message: err.message
    });
  } 
  // Programming or other unknown error: don't leak error details
  else {
    // Log error
    console.error('ERROR 💥', err);
    
    // Send generic message
    res.status(500).json({
      status: 'error',
      message: 'Something went wrong'
    });
  }
};
```

## Specialized Error Handlers

### Database Errors

```javascript
// Handle duplicate field errors
const handleDuplicateFieldsDB = err => {
  const value = err.errmsg.match(/(["'])(\\?.)*?\1/)[0];
  const message = `Duplicate field value: ${value}. Please use another value.`;
  return new AppError(message, 400);
};

// Handle validation errors
const handleValidationErrorDB = err => {
  const errors = Object.values(err.errors).map(el => el.message);
  const message = `Invalid input data. ${errors.join('. ')}`;
  return new AppError(message, 422);
};
```

### Authentication Errors

```javascript
// Handle JWT errors
const handleJWTError = () => 
  new AppError('Invalid token. Please log in again.', 401);

// Handle expired JWT
const handleJWTExpiredError = () => 
  new AppError('Your token has expired. Please log in again.', 401);
```

## Example Usage

### Creating and Throwing Errors

```javascript
// In a controller
const getUser = asyncHandler(async (req, res, next) => {
  const user = await User.findById(req.params.id);
  
  if (!user) {
    return next(new AppError('No user found with that ID', 404));
  }
  
  res.status(200).json({
    status: 'success',
    data: { user }
  });
});

// In a service
const createTask = async (taskData) => {
  // Validate required fields
  if (!taskData.title || !taskData.description) {
    throw new AppError('Title and description are required', 400);
  }
  
  // Create task
  return await Task.create(taskData);
};
```

### Error Handling With Async Functions

To avoid try-catch blocks in every controller, use an async handler wrapper:

```javascript
const asyncHandler = fn => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};
```

## Rate Limiting

The application implements rate limiting for sensitive endpoints:

```javascript
const limiter = rateLimit({
  max: 5, // Max 5 attempts
  windowMs: 15 * 60 * 1000, // 15 minutes
  message: 'Too many requests from this IP, please try again in 15 minutes!'
});

// Apply to login routes
app.use('/api/contributor/login', limiter);
app.use('/api/sponsor/login', limiter);
```

## Best Practices

1. Always use the AppError class for operational errors
2. Use try-catch blocks or asyncHandler for async functions
3. Validate input data before processing
4. Provide meaningful error messages
5. Log errors in production environment
6. Don't expose sensitive information in error responses
7. Return appropriate HTTP status codes