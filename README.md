# Todo App Backend API

This is the backend API for a Todo application built with Express.js and MongoDB.

## Setup

1. Install dependencies:
   ```
   npm install
   ```

2. Update the `.env` file with your MongoDB connection string:
   ```
   MONGO_URI=your_mongodb_connection_string_here
   ```

3. Start the server:
   ```
   npm start
   ```

The server will run on `http://localhost:3000` by default.

## API Endpoints

### Get All Todos
- **GET** `/todos`
- Returns a list of all todos.

### Create a New Todo
- **POST** `/todos`
- Body: `{ "title": "string", "description": "string" }`
- Creates a new todo and returns it.

### Update a Todo
- **PUT** `/todos/:id`
- Body: `{ "title": "string", "description": "string", "completed": boolean }` (all optional)
- Updates the todo with the given ID and returns the updated todo.

### Delete a Todo
- **DELETE** `/todos/:id`
- Deletes the todo with the given ID.

## Notes
- The API uses CORS to allow cross-origin requests.
- Todos have the following fields: `title` (required), `description`, `completed` (boolean), `createdAt`, `updatedAt`.