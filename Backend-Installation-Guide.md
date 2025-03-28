# Installation Guide

This guide will help you set up the Portal JB backend service on your local machine for development and testing purposes.

## Prerequisites

Before getting started, ensure you have the following installed:

- Node.js (v14 or higher)
- MongoDB
- npm or yarn package manager

## Clone the Repository

```bash
git clone https://github.com/yourusername/portal-jb-backend.git
cd portal-jb-backend
```

## Install Dependencies

Install all required dependencies:

```bash
npm install
```

## Environment Configuration

1. Create a `.env` file in the root directory of the project:

```bash
touch .env
```

2. Add the following environment variables to the `.env` file:

```
MONGODB_URI=your_mongodb_connection_string
PORT=3000
NODE_ENV=development
```

Replace `your_mongodb_connection_string` with your actual MongoDB connection string.

## Database Setup

Ensure your MongoDB instance is running. The application will automatically create the required collections on first run.

## Start the Development Server

Run the application in development mode:

```bash
npm run dev
```

This will start the server with nodemon, which automatically restarts when changes are detected.

## Testing

Run tests to ensure everything is working correctly:

```bash
# Run all tests
npm test

# Run API tests only
npm run test:api
```

## Production Deployment

For production deployment:

1. Set the environment variables in your production environment:
   - `MONGODB_URI`: Your MongoDB connection string
   - `PORT`: The port to run the server on
   - `NODE_ENV`: Set to "production"

2. Build and start the production server:

```bash
npm start
```

## Troubleshooting

If you encounter any issues during installation:

1. Verify MongoDB connection:
   - Ensure MongoDB is running
   - Check that your connection string is correct

2. Port conflicts:
   - If port 3000 is already in use, change the PORT value in your .env file

3. Dependency issues:
   - Try removing node_modules and running `npm install` again
   ```bash
   rm -rf node_modules
   npm install
   ```

For further assistance, please create an issue in the GitHub repository.