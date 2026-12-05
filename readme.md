<img width="898" height="591" alt="News platform frontend" src="https://github.com/user-attachments/assets/3e93be87-92d7-4f51-a6fb-cd030f6d1d84" />

# News Platform API — Experimental Frontend

An experimental full-stack news platform combining my original Express and TypeScript backend with an AI-generated frontend.

The backend handles user registration, authentication, article publishing and database operations. The frontend was generated using AI agents to explore how an existing REST API could be turned into a usable web application.

**My work:** Backend architecture, API development, authentication, validation and MySQL integration.

**AI-generated:** Frontend interface, including HTML, CSS and client-side JavaScript.

This experiment builds on my Development Platforms coursework at Noroff.

## About the experiment

The original assignment was to build a REST API without a frontend.

After completing the backend, I wanted to explore how AI agents could generate a user interface around an existing API.

Rather than building another frontend myself, I used the experiment to explore AI-assisted development while keeping the distinction between my own implementation and the generated code clear.

## Tech stack

**Backend**

- Node.js, Express 5, TypeScript
- MySQL, mysql2
- JWT authentication, bcrypt
- Zod validation
- Swagger / OpenAPI

**Frontend**

- HTML
- CSS
- JavaScript
- AI-generated implementation

## Features

- Browse published news articles
- Register a user account
- Log in using email and password
- Create articles as an authenticated user
- JWT-based authentication
- Server-side request validation
- MySQL database integration
- Interactive API documentation

## API endpoints

| Method | Endpoint         | Access        | Description              |
| ------ | ---------------- | ------------- | ------------------------ |
| POST   | `/auth/register` | Public        | Register a user          |
| POST   | `/auth/login`    | Public        | Log in and receive a JWT |
| GET    | `/articles`      | Public        | Retrieve articles        |
| POST   | `/articles`      | Authenticated | Create an article        |

Protected requests require an `Authorization: Bearer <token>` header.

### API documentation

Swagger documentation is available when the backend is running:

`http://localhost:3000/api-docs`

## Database

The application uses a relational MySQL database with two main tables:

- `users` — account details and hashed passwords
- `articles` — article content, categories, timestamps and author references

The tables are connected through the `submitted_by` foreign key.

The database structure and SQL dump are included in `Express-API-server.sql`.

Deployment status: This project is not deployed. The backend and experimental frontend can be run locally by following the instructions below.

## Getting started

### Prerequisites

- Node.js and npm
- MySQL
- A MySQL client such as MySQL Workbench
- A local web server such as VS Code Live Server

### Installation

1. Clone the repository and switch to the experimental branch:

   ```bash
   git clone https://github.com/annikaeld/news-platform-api.git
   cd news-platform-api
   git switch with-agents
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Set up the database:

   Import `Express-API-server.sql` using MySQL Workbench or another MySQL client.

   The SQL file creates the database `express_api_project` and its tables.

4. Configure environment variables:

   Copy `.env.example` to `.env` and update your MySQL credentials and JWT secret:

   ```env
   DB_HOST=localhost
   DB_USER=your_username
   DB_PASSWORD=your_password
   DB_NAME=express_api_project
   JWT_SECRET=your_secret
   PORT=3000
   ```

5. Start the backend:

   ```bash
   npm run dev
   ```

6. Start the frontend:

   Open `index.html` using a local development server such as VS Code Live Server.

   The frontend is configured to communicate with the API at `http://localhost:3000`.

### Available scripts

| Command         | Description                  |
| --------------- | ---------------------------- |
| `npm run dev`   | Run the development server   |
| `npm run build` | Compile TypeScript           |
| `npm start`     | Run the compiled application |

### Testing authentication with Swagger

You can test the authentication and article publishing flow locally using Swagger.

1. Start the backend with `npm run dev`.
2. Open `http://localhost:3000/api-docs`.
3. Use `POST /auth/login` with the test credentials below.
4. Copy the JWT token returned by the API.
5. Click **Authorize** in Swagger and enter the token.
6. Use `POST /articles` to publish an article.

**Test credentials (local development only)**

- Email: `ken@barbiegirl.com`
- Password: `ImjustKen`

The test user is included in the SQL dump provided with the repository.

**Note:** This project is not deployed. Running the backend and testing authentication requires a local MySQL database configured using `Express-API-server.sql`.

## Original backend project

The backend was originally developed as a standalone REST API.

I chose to work directly with Express and MySQL to better understand how authentication, databases, middleware and API routes work together.

Building the backend gave me practical experience with the infrastructure that frontend applications depend on.

The `main` branch preserves the original backend-focused version of the project.

## AI usage and project ownership

The frontend in this experimental branch was generated using AI agents.

The original backend was designed and implemented by me. During backend development, GitHub Copilot (GPT-5.3-Codex) was used in ASK mode for concept explanations, debugging guidance and documentation support.

The purpose of this branch is to demonstrate the backend through a working interface and document an experiment with AI-assisted frontend generation.

Documentation of AI assistance during the original backend development is available in [AI-usage.md on the main branch](https://github.com/annikaeld/news-platform-api/blob/main/AI-usage.md).
