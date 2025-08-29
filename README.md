# Task Management Project

This is a full-stack task management application built with Laravel (backend) and Vue.js (frontend). The application allows users to register, login, create projects, and manage tasks within those projects.

## Project Structure

- **Backend**: Laravel 12 API with Sanctum authentication
- **Frontend**: Vue 3 with Vite, Pinia for state management, and Tailwind CSS for styling

## Prerequisites

- PHP 8.2 or higher
- Composer
- Node.js and npm
- SQLite (default) or MySQL/PostgreSQL

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/your-repository.git
cd your-repository
```

### Backend Setup

1. Install PHP dependencies:

```bash
composer install
```

2. Create environment file:

```bash
cp .env.example .env
php artisan key:generate
```

3. Configure the database in the `.env` file (SQLite is configured by default)

4. Run migrations:

```bash
php artisan migrate
```

5. Start the Laravel development server:

```bash
php artisan serve
```

The API will be available at http://localhost:8000

### Frontend Setup

1. Navigate to the frontend directory:

```bash
cd frontend
```

2. Install JavaScript dependencies:

```bash
npm install
```

3. Start the Vite development server:

```bash
npm run dev
```

The frontend will be available at http://localhost:5173

## API Documentation

The API provides the following endpoints:

### Authentication

- **POST /api/register** - Register a new user
- **POST /api/login** - Login a user
- **POST /api/logout** - Logout a user (requires authentication)

### Projects

- **GET /api/projects** - Get all projects (requires authentication)
- **POST /api/projects** - Create a new project (requires authentication)
- **GET /api/projects/{id}** - Get a specific project (requires authentication)
- **PUT /api/projects/{id}** - Update a project (requires authentication)
- **DELETE /api/projects/{id}** - Delete a project (requires authentication)

### Tasks

- **GET /api/projects/{project_id}/tasks** - Get all tasks for a project (requires authentication)
- **POST /api/projects/{project_id}/tasks** - Create a new task (requires authentication)
- **PUT /api/tasks/{id}** - Update a task (requires authentication)
- **PATCH /api/tasks/{id}/status** - Update task status (requires authentication)
- **DELETE /api/tasks/{id}** - Delete a task (requires authentication)

## Testing the API

### Option 1: Using PowerShell Script (Windows)

Run the provided PowerShell script:

```powershell
.\run_api_test.ps1
```

This script will check if the Laravel server is running and execute the API test.

### Option 2: Using PHP Script

Ensure the Laravel server is running, then execute:

```bash
php test_api_flow.php
```

### Option 3: Manual Testing with Postman

For manual testing with Postman or similar tools, follow these guidelines:

1. Include the header `Accept: application/json` in all requests
2. For authenticated routes, include the header `Authorization: Bearer {token}` (replace `{token}` with the token received during login)
3. Send data in JSON format with the header `Content-Type: application/json`

## Troubleshooting

If you encounter issues:

1. Ensure the Laravel server is running (`php artisan serve`)
2. Verify all migrations have been executed (`php artisan migrate`)
3. Check Laravel logs in `storage/logs/laravel.log`
4. Make sure the `personal_access_tokens` table exists in your database

## License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

