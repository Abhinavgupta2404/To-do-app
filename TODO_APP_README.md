# Todo App Backend System

This is a comprehensive Motia backend system showcasing APIs, background jobs, workflows, and real-time streams through a simple Todo application.

## Features

### 1. **API Endpoints** (HTTP REST API)
- `POST /todos` - Create a new todo
- `GET /todos` - Get all todos
- `GET /todos/:id` - Get a single todo by ID
- `PATCH /todos/:id` - Update a todo
- `DELETE /todos/:id` - Delete a todo

### 2. **Background Jobs** (Event Steps)
- **Process Todo Creation** - Processes newly created todos in the background
- **Send Todo Notification** - Sends notifications when todos are completed
- **Todo Analytics** - Tracks analytics for todo operations
- **Generate Daily Report** - Generates daily reports from analytics

### 3. **Workflow**
The system demonstrates a complete workflow:
1. **API Step** (Create Todo) → Emits event
2. **Event Step** (Process Todo Creation) → Processes todo → Emits analytics event
3. **Event Step** (Todo Analytics) → Stores analytics data
4. **Cron Step** (Daily Cleanup) → Runs daily → Emits report generation event
5. **Event Step** (Generate Daily Report) → Creates reports

### 4. **Real-time Streams**
- **todoUpdates Stream** - Provides real-time updates when todos are created, updated, or deleted
- Uses Server-Sent Events (SSE) for live updates
- Supports ephemeral events for instant notifications

### 5. **Scheduled Tasks** (Cron Steps)
- **Daily Cleanup and Analytics** - Runs daily at midnight to:
  - Calculate statistics (total todos, completed todos, high priority todos)
  - Store daily statistics
  - Trigger daily report generation

## Architecture

The system follows Domain-Driven Design (DDD) principles:

```
src/
├── api/todos/          # API endpoints (Controller layer)
├── events/todos/       # Background job handlers (Controller layer)
├── cron/todos/         # Scheduled tasks (Controller layer)
├── streams/todos/      # Real-time stream definitions
├── services/todos/     # Business logic layer
├── repositories/todos/ # Data access layer
└── types/              # TypeScript type definitions
```

## Usage Examples

### Create a Todo
```bash
curl -X POST http://localhost:3000/todos \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Complete project",
    "description": "Finish the Motia todo app",
    "priority": "high"
  }'
```

### Get All Todos
```bash
curl http://localhost:3000/todos
```

### Update a Todo
```bash
curl -X PATCH http://localhost:3000/todos/{id} \
  -H "Content-Type: application/json" \
  -d '{
    "completed": true
  }'
```

### Delete a Todo
```bash
curl -X DELETE http://localhost:3000/todos/{id}
```

## Real-time Streams

The system uses Motia's built-in streaming capabilities. Clients can subscribe to the `todoUpdates` stream to receive real-time updates:

- **Group ID**: `all-todos`
- **Item ID**: Individual todo IDs
- **Ephemeral Events**: 
  - `todo-updated` - Fired when a todo is updated
  - `todo-deleted` - Fired when a todo is deleted

## Background Jobs

When you create a todo:
1. The API step creates the todo and updates the stream
2. It emits a `process-todo-creation` event
3. The `ProcessTodoCreation` event step processes it in the background
4. It emits a `todo-analytics` event
5. The `TodoAnalytics` event step stores analytics data

When you complete a todo:
1. The API step updates the todo
2. It emits a `send-todo-notification` event
3. The `SendTodoNotification` event step sends a notification in the background

## Scheduled Tasks

The `CleanupAndAnalytics` cron job runs daily at midnight (cron: `0 0 * * *`) and:
- Calculates daily statistics
- Stores them in state (with 90-day TTL)
- Emits a `generate-daily-report` event
- The `GenerateDailyReport` event step creates a report

## State Management

The system uses Motia's state management for:
- Analytics data (30-day TTL)
- Daily statistics (90-day TTL)

## Running the System

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Generate types (after making changes)
npm run generate-types

# Start production server
npm run start
```

## Workbench

Use Motia Workbench to visualize the workflow:
- All steps are grouped under the `todo-management` flow
- You can see the connections between API steps, Event steps, and Cron steps
- Real-time stream connections are visible in the UI

## Notes

- The repository uses in-memory storage (Map) for simplicity
- In a production environment, replace this with a database
- All steps include proper error handling and logging
- The system follows Motia best practices from the cursor rules

