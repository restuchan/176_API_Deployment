<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/9ff0d881-7804-49e9-b4e8-0e3958b74e79" />
<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/1bae9f53-07e5-4ec0-be4f-bb15d61744eb" />


<div align="center">

# 📚 KOMIK API

### A simple RESTful API to manage your comic collection.

Built with **Node.js · Express · Sequelize · PostgreSQL**  
Designed for authentication, CRUD operations, and cloud deployment.

<br/>

![Node.js](https://img.shields.io/badge/Node.js-runtime-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-framework-000000?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Sequelize](https://img.shields.io/badge/Sequelize-ORM-52B0E7?style=for-the-badge&logo=sequelize&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-deployment-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

---

## ✨ About the Project

**Komik API** is a backend application for managing comic-book data through a RESTful API. The project provides endpoints to retrieve, add, update, and delete comic records, along with user registration and login.

Authentication uses **JSON Web Token (JWT)**. Passwords are hashed with **bcrypt**, while Sequelize handles communication with the PostgreSQL database.

> This project was developed as a practical exercise in building and deploying a database-backed REST API.

## 🚀 Features

| Feature | Description |
| --- | --- |
| 📖 Read comics | Retrieve the full comic collection or a comic by ID |
| ➕ Create comics | Add a new comic (requires authentication) |
| ✏️ Update comics | Edit an existing comic (requires authentication) |
| 🗑️ Delete comics | Remove a comic by ID (requires authentication) |
| 👤 Register | Create a user account with a securely hashed password |
| 🔐 Login | Verify credentials and receive a JWT access token |
| ☁️ Cloud-ready | Configured to use PostgreSQL and deploy through Vercel |

## 🧰 Tech Stack

- **Node.js** — JavaScript runtime
- **Express.js** — API routing and HTTP server
- **PostgreSQL** — relational database
- **Supabase** — hosted PostgreSQL database
- **Sequelize** — ORM for database operations
- **JWT (`jsonwebtoken`)** — token-based authentication
- **bcrypt** — password hashing
- **Vercel** — deployment platform

## 🗂️ Project Structure

```text
.
├── config/
│   ├── config.js              # Database configuration
│   └── db.js                  # Database connection and synchronization
├── controller/
│   ├── komikController.js     # Comic CRUD logic
│   └── userController.js      # Register and login logic
├── middleware/
│   └── authMiddleware.js      # JWT verification
├── models/
│   ├── index.js               # Sequelize initialization
│   ├── komik.js               # Comic model
│   └── user.js                # User model
├── routes/
│   └── api.js                 # API endpoint definitions
├── .env                       # Local environment variables (not committed)
├── .gitignore
├── index.js                   # Express application
├── package.json
└── README.md
```

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

Replace the repository URL and folder name with your own GitHub repository.

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root.

For a local PostgreSQL database, provide:

```env
DB_USER=your_database_user
DB_PASS=your_database_password
DB_DATABASE=your_database_name
DB_HOST=localhost
DB_PORT=5432
DB_DIALECT=postgres

JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES=1d
```

For a hosted PostgreSQL database, the application also supports:

```env
POSTGRES_URL=your_postgresql_connection_url
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES=1d
```

Keep `.env` private. Never commit database credentials, connection strings, or JWT secrets to GitHub.

### 4. Run the application

```bash
npm start
```

The current `package.json` start script runs the application with Nodemon. The API is mounted under the `/api` path. Use the port configured by your deployment/runtime environment; configure a local listening port in the application if needed.

## 🔌 API Reference

All endpoints use the `/api` prefix.

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/register` | Public | Register a new user |
| `POST` | `/api/login` | Public | Log in and receive a JWT |
| `GET` | `/api/komik` | Public | Get all comics |
| `GET` | `/api/komik/:id` | Public | Get a comic by ID |
| `POST` | `/api/komik` | 🔒 JWT required | Create a comic |
| `PUT` | `/api/komik/:id` | 🔒 JWT required | Update a comic |
| `DELETE` | `/api/komik/:id` | 🔒 JWT required | Delete a comic |

### Request examples

<details>
<summary><strong>① Register — POST /api/register</strong></summary>

```http
POST /api/register
Content-Type: application/json
```

```json
{
  "email": "reader@example.com",
  "password": "your_password"
}
```
</details>

<details>
<summary><strong>② Login — POST /api/login</strong></summary>

```http
POST /api/login
Content-Type: application/json
```

```json
{
  "email": "reader@example.com",
  "password": "your_password"
}
```

A successful login returns a JWT token. Use that token when calling protected endpoints.
</details>

<details>
<summary><strong>③ Create a comic — POST /api/komik</strong></summary>

```http
POST /api/komik
Content-Type: application/json
Authorization: Bearer <your_jwt_token>
```

```json
{
  "title": "One Piece",
  "description": "A story about a young pirate and his crew.",
  "author": "Eiichiro Oda"
}
```
</details>

<details>
<summary><strong>④ Update a comic — PUT /api/komik/:id</strong></summary>

```http
PUT /api/komik/1
Content-Type: application/json
Authorization: Bearer <your_jwt_token>
```

```json
{
  "title": "One Piece",
  "description": "Updated comic description.",
  "author": "Eiichiro Oda"
}
```
</details>

<details>
<summary><strong>⑤ Delete a comic — DELETE /api/komik/:id</strong></summary>

```http
DELETE /api/komik/1
Authorization: Bearer <your_jwt_token>
```
</details>

<details>
<summary><strong>⑥ Get comics — GET /api/komik</strong></summary>

```http
GET /api/komik
```

This endpoint is public and does not require a token.
</details>

## 🔑 Authentication Flow

```text
        Register / Login
               │
               ▼
       User credentials
               │
               ▼
      Password verification
          (bcrypt)
               │
               ▼
        JWT access token
               │
               ▼
   Authorization: Bearer <token>
               │
               ▼
      JWT authentication
          middleware
               │
          ┌────┴────┐
          ▼         ▼
       Valid     Invalid
          │         │
          ▼         ▼
    Protected    HTTP 401
     endpoint
```

For protected requests, add this HTTP header:

```http
Authorization: Bearer <your_jwt_token>
```

## ☁️ Deployment

The project can be deployed using **Vercel** with a hosted **Supabase PostgreSQL** database.

1. Push the project repository to GitHub.
2. Create a PostgreSQL database project in Supabase.
3. Copy the database connection string (`POSTGRES_URL`) from Supabase.
4. Import the GitHub repository into Vercel.
5. Add the following environment variables in Vercel:

   | Key | Value |
   | --- | --- |
   | `POSTGRES_URL` | Supabase PostgreSQL connection string |
   | `JWT_SECRET` | A strong, private random secret |
   | `JWT_EXPIRES` | Token lifetime, for example `1d` |

6. Deploy the project.
7. Test the deployed API using Postman.

After deployment, use your Vercel domain as the base URL:

```text
https://your-project.vercel.app/api/komik
```

**Important:** Enter only the variable name in the Vercel **Key** field and its value in the **Value** field. Do not include `POSTGRES_URL=` or quotation marks in the Value.

## 🧪 Testing with Postman

You can verify the API in this order:

1. Register a user.
2. Log in and copy the returned JWT token.
3. Retrieve comics using `GET /api/komik`.
4. Add the token as a Bearer Token for protected requests.
5. Test `POST`, `PUT`, and `DELETE` comic endpoints.

## 🛡️ Security Notes

- Store secrets in environment variables, not in source code.
- Keep `.env` out of version control.
- Use a strong, unique `JWT_SECRET`.
- Send JWT tokens through the `Authorization: Bearer` header.
- Do not share database connection strings or access tokens in screenshots, commits, or public documentation.

## 👨‍💻 Author

**Restu Chandra**  
Information Technology Undergraduate

- GitHub: [@restuchan](https://github.com/restuchan)

---

<div align="center">

**Built with curiosity, powered by code.** ✨

<sub>Komik API · Backend Development & Deployment Practice</sub>

</div>
