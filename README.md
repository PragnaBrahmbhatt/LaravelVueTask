# Laravel + Vue Task Manager

A modern full-stack task management application built with Laravel 10.10, and Vue 3. Features include task CRUD operations, soft deletes, filtering, pagination, and form validation.

## Features

- ✅ Create, read, update, and delete tasks
- ✅ Soft delete functionality (tasks can be restored)
- ✅ Filter tasks by title and status
- ✅ Pagination with numbered page links
- ✅ Real-time form validation with error messages
- ✅ RESTful API endpoints
- ✅ Custom CSS styling
- ✅ Responsive design

## Tech Stack

- **Backend**: Laravel 10.10, PHP 8.1
- **Frontend**: Vue 3
- **Database**: MySQL
- **API**: RESTful JSON
- **Testing**: PHPUnit

---

## Project Setup Instructions

### Prerequisites

- PHP 8.1
- Composer
- Node.js 18+
- MySQL

### Installation

1. **Clone the repository** (if applicable):
   ```bash
   git clone https://github.com/PragnaBrahmbhatt/task-app-Pragna-Brahmbhatt.git
   cd Folder
   ```

2. **Install PHP dependencies**:
   ```bash
   composer install
   ```

3. **Install Node dependencies**:
   ```bash
   npm install
   ```

4. **Copy the environment file**:
   ```bash
   cp .env.example .env
   ```

5. **Generate the application key**:
   ```bash
   php artisan key:generate
   ```

6. **Configure the database** in `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=laravelVueTask
   DB_USERNAME=root
   DB_PASSWORD=
   ```

7. **Build the frontend assets**:
   ```bash
   npm run build
   ```

8. **Start the development server** (see [Running the Application](#running-the-application) below).

---

## Database Setup

### Run Migrations & Seeders

Run all migrations to create the database tables:
```bash
php artisan migrate
```

This creates:
- `tasks` table (with `deleted_at` column for soft deletes) and other basic tables from laravel default setup

Seed the database with sample tasks:
```bash
php artisan db:seed
```

Or run migrations and seeders in one command:
```bash
php artisan migrate:fresh --seed
```

### Database Schema

#### Tasks Table

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| id | bigint | ✗ | auto-increment | Primary key |
| title | string(233) | ✗ | — | Task title |
| description | text | ✓ | NULL | Task description |
| status | enum | ✗ | 'pending' | pending, inprogress, or completed |
| due_date | date | ✓ | NULL | Task deadline |
| created_at | timestamp | ✗ | current | Creation timestamp |
| updated_at | timestamp | ✗ | current | Last update timestamp |
| deleted_at | timestamp | ✓ | NULL | Soft delete timestamp |

---

## Running the Application

### Development Mode

1. **Start the Laravel dev server** (in terminal 1):
   ```bash
   php artisan serve
   ```
   Server runs on `http://localhost:8000`

2. **Start the Vite dev server** (in terminal 2):
   ```bash
   npm run dev
   ```

3. **Access the app** in your browser:
   ```
   http://localhost:8000
   ```

### Production Build

```bash
npm run build
```

Builds optimized frontend assets to `public/build/`.

---

## Running Tests

Run the full test suite:
```bash
php artisan test
```

## API Endpoint Documentation

### Base URL
```
http://localhost:8000/api
```

### Endpoints

#### 1. **Get All Tasks**

**Endpoint**: `GET /api/tasks`

**Query Parameters**:
- `page` (integer, optional): Page number (default: 1)
- `search` (string, optional): Search by task title
- `status` (string, optional): Filter by status (pending, inprogress, completed)

**Example Request**:
```bash
curl "http://localhost:8000/api/tasks?page=1&search=meeting&status=pending"
```

**Example Response** (HTTP 200):
```json
{
  "data": [
    {
      "id": 1,
      "title": "Team Meeting",
      "description": "Discuss project timeline",
      "status": "pending",
      "due_date": "2026-01-15",
      "created_at": "2026-01-09T10:30:00"
    },
    {
      "id": 2,
      "title": "Code Review",
      "description": "Review pull requests",
      "status": "inprogress",
      "due_date": "2026-01-12",
      "created_at": "2026-01-09T11:00:00"
    }
  ],
  "links": {
    "first": "http://localhost:8000/api/tasks?page=1",
    "last": "http://localhost:8000/api/tasks?page=2",
    "prev": null,
    "next": "http://localhost:8000/api/tasks?page=2"
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 2,
    "path": "http://localhost:8000/api/tasks",
    "per_page": 15,
    "to": 15,
    "total": 20
  }
}
```

---

#### 2. **Get Single Task**

**Endpoint**: `GET /api/tasks/{id}`

**Example Request**:
```bash
curl "http://localhost:8000/api/tasks/1"
```

**Example Response** (HTTP 200):
```json
{
  "id": 1,
  "title": "Team Meeting",
  "description": "Discuss project timeline",
  "status": "pending",
  "due_date": "2026-01-15",
  "created_at": "2026-01-09T10:30:00"
}
```

---

#### 3. **Create a Task**

**Endpoint**: `POST /api/tasks`

**Request Body**:
```json
{
  "title": "New Task",
  "description": "Task description",
  "status": "pending",
  "due_date": "2026-01-20"
}
```

**Validation Rules**:
- `title` (required, string, max 233 characters)
- `description` (nullable, string)
- `status` (required, enum: pending, inprogress, completed)
- `due_date` (nullable, date)

**Example Request**:
```bash
curl -X POST "http://localhost:8000/api/tasks" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Deploy to Production",
    "description": "Deploy the latest build",
    "status": "pending",
    "due_date": "2026-01-18"
  }'
```

**Example Response** (HTTP 201):
```json
{
  "id": 21,
  "title": "Deploy to Production",
  "description": "Deploy the latest build",
  "status": "pending",
  "due_date": "2026-01-18",
  "created_at": "2026-01-09T12:00:00"
}
```

**Example Error Response** (HTTP 422):
```json
{
  "errors": {
    "title": ["The title field is required."]
  }
}
```

---

#### 4. **Update a Task**

**Endpoint**: `PUT /api/tasks/{id}`

**Request Body**:
```json
{
  "title": "Updated Task Title",
  "description": "Updated description",
  "status": "inprogress",
  "due_date": "2026-01-25"
}
```

**Validation Rules**:
- `title` (required, string, max 233 characters)
- `description` (nullable, string)
- `status` (required, enum: pending, inprogress, completed)
- `due_date` (nullable, date)

**Example Request**:
```bash
curl -X PUT "http://localhost:8000/api/tasks/1" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Updated Meeting",
    "status": "completed"
  }'
```

**Example Response** (HTTP 200):
```json
{
  "id": 1,
  "title": "Updated Meeting",
  "description": "Discuss project timeline",
  "status": "completed",
  "due_date": "2026-01-15",
  "created_at": "2026-01-09T10:30:00",
  "updated_at": "2026-01-09T13:45:00"
}
```

---

#### 5. **Delete a Task** (Soft Delete)

**Endpoint**: `DELETE /api/tasks/{id}`

**Example Request**:
```bash
curl -X DELETE "http://localhost:8000/api/tasks/1"
```

**Example Response** (HTTP 204):
```
(no content body)
```

**Note**: Tasks are soft-deleted (not permanently removed). The `deleted_at` timestamp is set. To permanently delete, use `forceDelete()` in the controller.

---

## Example Frontend Usage

### Using Axios to Fetch Tasks

```javascript
import axios from 'axios'

// Get all tasks with filters
async function fetchTasks(page = 1, search = '', status = 'all') {
  const params = { page };
  if (search) params.search = search;
  if (status && status !== 'all') params.status = status;

  const response = await axios.get('/api/tasks', { params })
  return response.data
}

// Create a task
async function createTask(title, description, status, due_date) {
  const response = await axios.post('/api/tasks', {
    title,
    description,
    status,
    due_date
  })
  return response.data
}

// Update a task
async function updateTask(id, updates) {
  const response = await axios.put(`/api/tasks/${id}`, updates)
  return response.data
}

// Delete a task
async function deleteTask(id) {
  await axios.delete(`/api/tasks/${id}`)
}
```

---

## Project Structure

```
laravelVueTask/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── TaskController.php
│   │   ├── Requests/
│   │   │   ├── StoreTaskRequest.php
│   │   │   └── UpdateTaskRequest.php
│   │   └── Resources/
│   │       └── TaskResource.php
│   ├── Models/
│   │   └── Task.php
│   └── Providers/
├── database/
│   ├── factories/
│   │   └── TaskFactory.php
│   ├── migrations/
│   │   └── *_create_tasks_table.php
│   └── seeders/
│       └── TaskSeeder.php
├── resources/
│   ├── css/
│   │   └── app.css (custom styles)
│   ├── js/
│   │   ├── app.js
│   │   ├── App.vue (main component)
│   │   └── components/
│   │       ├── TaskForm.vue
│   │       └── TaskList.vue
│   └── views/
│       └── welcome.blade.php
├── routes/
│   ├── api.php
│   └── web.php
├── vite.config.js
├── tailwind.config.cjs
├── postcss.config.cjs
└── README.md
```

---

## Troubleshooting

### Port Already in Use
If port 8000 or 5173 is already in use:
```bash
php artisan serve --port=8001
npm run dev -- --port 5174
```

### Database Connection Error
Ensure your `.env` file has correct database credentials and the database is created:
```bash
mysql -u root -p
CREATE DATABASE laravelVueTask;
```

### Clear Cache
If you encounter cache issues:
```bash
php artisan cache:clear
php artisan config:clear
php artisan view:clear
php artisan optimize:clear
```