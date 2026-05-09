# Todo App Backend - Setup Guide

## Prerequisites

- Node.js (v14 or higher) - [Download](https://nodejs.org/)
- MongoDB Atlas Account - [Create Free Account](https://www.mongodb.com/cloud/atlas)
- Git (optional)

## Step 1: Clone or Setup Project

```bash
# If cloning from GitHub
git clone https://github.com/KhawajaMHamza/TodoAppBackend.git
cd TodoAppBackend

# Or if you already have the files
cd TodoApp
```

## Step 2: Install Dependencies

```bash
npm install
```

## Step 3: Setup MongoDB Atlas

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new project
3. Create a cluster (free tier is fine)
4. Go to "Database Access" and create a user:
   - Username: `todo-app`
   - Password: `your_secure_password`
5. Go to "Network Access" and add your IP or allow all IPs (`0.0.0.0/0`)
6. Go to "Clusters" and click "Connect"
7. Choose "Connect your application"
8. Copy the connection string

## Step 4: Create .env File

Create a `.env` file in the root directory:

```
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb+srv://todo-app:YOUR_PASSWORD@YOUR_CLUSTER.mongodb.net/todoapp?retryWrites=true&w=majority
DB_PASSWORD=YOUR_PASSWORD
```

Replace:
- `YOUR_PASSWORD` with your MongoDB user password
- `YOUR_CLUSTER` with your cluster name (e.g., cluster0)

## Step 5: Run the Server

### Development Mode (with auto-reload)
```bash
npm run dev
```

### Production Mode
```bash
npm start
```

The server will start on `http://localhost:5000`

## Step 6: Test the API

### Using Postman
1. Open Postman
2. Import `Postman_Collection.json` file
3. Set up environment with `base_url` = `http://localhost:5000/api`
4. Run requests

### Using cURL
```bash
# Get all todos
curl http://localhost:5000/api/todos

# Create a todo
curl -X POST http://localhost:5000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Buy milk","priority":"high"}'

# Get health check
curl http://localhost:5000/api/health
```

## Troubleshooting

### Port 5000 already in use
```bash
# Kill the process on port 5000
# On Windows:
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# On Mac/Linux:
lsof -ti:5000 | xargs kill -9
```

### MongoDB Connection Error
- Check your username and password in `.env`
- Verify your IP is whitelisted in MongoDB Atlas Network Access
- Make sure you're connected to the internet
- Try without `<>` in the URI

### Dependencies Issues
```bash
npm audit fix --force
npm install
```

## Deployment

See main README.md for Vercel deployment instructions.
