# Quickstart: Urdin Web Player

## Prerequisites

- Apache web server with PHP support
- MySQL database
- Node.js and npm

## Backend Setup

1.  Clone the repository.
2.  Create a MySQL database.
3.  Copy `.env.example` to `.env` and fill in the database credentials.
4.  Run the database initialization script: `php scripts/init_db.php`
5.  Serve the `backend` directory with Apache.

## Frontend Setup

1.  Navigate to the `frontend` directory.
2.  Install dependencies: `npm install`
3.  Start the development server: `npm start`

## Running the Application

Once the backend and frontend are running, you can access the application in your browser. By default, it will be available at `http://localhost:3000`.
