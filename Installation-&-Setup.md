# Installation & Setup

This page provides instructions for setting up the Portal JB Platform for development and deployment.

## Prerequisites

- Node.js (v14 or higher)
- MongoDB
- npm or yarn

## Backend Installation

Clone the repository:
```bash
git clone https://github.com/yourusername/portal-jb-backend.git
cd portal-jb-backend
```bash

Install dependencies:
```bash
npm install
```bash

Create a .env file in the root directory with the following variables:
```bash
MONGODB_URI=your_mongodb_connection_string
PORT=3000
NODE_ENV=development
```bash

Start the server:
```bash
npm start
```bash