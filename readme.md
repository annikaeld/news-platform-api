# News Platform API

A REST API for a news publishing platform, built with Express, TypeScript and MySQL.

The API allows users to browse articles, register an account, log in and publish their own articles. Authentication is handled with JSON Web Tokens (JWT), while MySQL stores user and article data.

This project was developed as part of my Development Platforms coursework at Noroff.

## Why I built it

As a frontend development student, I wanted to understand more of what happens behind the interfaces I build.

I had previously studied SQL and chose to build a custom REST API rather than use a ready-made backend service. This gave me an opportunity to work directly with databases, authentication, server-side validation and API architecture.

I particularly enjoyed seeing how the different parts of the system connected. Building the API felt like solving a puzzle where each piece had a specific role.

## Tech stack

- **Backend:** Node.js, Express 5, TypeScript
- **Database:** MySQL, mysql2
- **Authentication:** JWT, bcrypt
- **Validation:** Zod
- **API documentation:** Swagger / OpenAPI
- **Development tools:** Git, GitHub, Postman

## Features

- Public access to published articles
- User registration and login
- Password hashing with bcrypt
- JWT-based authentication
- Protected article creation
- Request validation
- Parameterized SQL queries
- Error handling with HTTP status codes
- Interactive API documentation with Swagger

## API endpoints

| Method | Endpoint         | Access        | Description              |
| ------ | ---------------- | ------------- | ------------------------ |
| POST   | `/auth/register` | Public        | Register a user          |
| POST   | `/auth/login`    | Public        | Log in and receive a JWT |
| GET    | `/articles`      | Public        | Retrieve articles        |
| POST   | `/articles`      | Authenticated | Create an article        |

Protected requests require an `Authorization: Bearer <token>` header.

### API documentation

When the server is running locally, the interactive Swagger documentation is available at:

`http://localhost:3000/api-docs`

## Database

The project uses a relational MySQL database with two main tables:

- `users` — account details and hashed passwords
- `articles` — published content, categories, submission dates and references to authors

The tables are connected through the `submitted_by` foreign key.

The database structure and SQL dump are included in `Express-API-server.sql`.

**Important:** The SQL dump contains `DROP TABLE IF EXISTS` statements. Import it into a dedicated local test database, as existing tables and data may be replaced.

## Getting started

### Prerequisites

- Node.js and npm
- MySQL
- A MySQL client such as MySQL Workbench

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/annikaeld/news-platform-api.git
   cd news-platform-api
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Set up the database:

   Open MySQL Workbench (or another MySQL client) and import `Express-API-server.sql`.

   The SQL file creates the database `express_api_project` and its tables.

4. Configure environment variables:

   Copy `.env.example` to `.env` and update the connection details and JWT secret:

   ```env
   DB_HOST=localhost
   DB_USER=your_username
   DB_PASSWORD=your_password
   DB_NAME=express_api_project
   JWT_SECRET=your_secret
   PORT=3000
   ```

   Replace the example values with your local MySQL credentials and a secure JWT secret.

5. Start the development server:

   ```bash
   npm run dev
   ```

The API runs on `http://localhost:3000` by default.

### Available scripts

| Command         | Description                  |
| --------------- | ---------------------------- |
| `npm run dev`   | Run the development server   |
| `npm run build` | Compile TypeScript           |
| `npm start`     | Run the compiled application |

### Testing authentication with Swagger

You can use Swagger to test the complete authentication flow locally.

1. Start the API with `npm run dev`.
2. Open `http://localhost:3000/api-docs` in your browser.
3. Use `POST /auth/login` with the test credentials below.
4. Copy the JWT token from the response.
5. Click **Authorize** in Swagger and paste the token.
6. Use `POST /articles` to publish a new article.

You can also try publishing an article without authentication to verify that the protected endpoint rejects unauthorized requests.

**Test credentials (local development only)**

- Email: `ken@barbiegirl.com`
- Password: `ImjustKen`

The test user is included in the supplied SQL database dump.

## Experimental frontend

The original project was developed as a backend-only application.

I later experimented with AI agents to generate a frontend that could demonstrate the API in a browser.

I designed and implemented the original backend, while the experimental frontend was generated using AI agents.

[Explore the experimental frontend branch](https://github.com/annikaeld/news-platform-api/tree/with-agents)

## What I learned

Building the API gave me a better understanding of how authentication, database queries, middleware and routing work together.

One of the main challenges was debugging issues across different parts of the application. Small configuration errors could prevent the entire system from working, which required a more systematic approach to troubleshooting.

The project also helped me understand the trade-offs between building a custom backend and using a managed service such as Supabase.

A custom API gives me more control over the implementation, but also introduces responsibility for security, maintenance and infrastructure.

As someone primarily working with frontend development, I found this particularly valuable. It changed how I think about the systems that frontend applications communicate with.

## AI usage

GitHub Copilot (GPT-5.3-Codex) was used in ASK mode for concept explanations, debugging guidance and documentation support during the original backend project.

The experimental frontend in the `with-agents` branch was generated using AI agents.

For details about AI assistance during the backend project, see [AI-usage.md](AI-usage.md).
