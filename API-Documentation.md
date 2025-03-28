# API Documentation

This page provides an overview of the Portal JB API endpoints. For detailed information on specific endpoint groups, follow the links below.

## Authentication

All endpoints require authentication using a session token cookie, obtained through the login process and automatically handled by the client.

## Rate Limiting

Login endpoints are rate-limited to 5 requests per 15 minutes to prevent brute force attacks.

## API Endpoint Groups

- [Task Endpoints](Task-Endpoints) - Create, update, and manage tasks
- [Submission Endpoints](Submission-Endpoints) - Handle task submissions
- [Contributor Endpoints](Contributor-Endpoints) - Manage contributor accounts
- [Sponsor Endpoints](Sponsor-Endpoints) - Manage sponsor accounts
- [Skill Endpoints](Skill-Endpoints) - Create and manage skills

## Error Responses

All endpoints may return the following error response format:

```json
{
  "message": "string",
  "status": "fail|error",
  "stack": "string (development only)"
}
```

Common status codes:
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 429: Too Many Requests
- 500: Internal Server Error

For more detailed error handling information, see the [Error Handling](Error-Handling) page in the Developer Guide.