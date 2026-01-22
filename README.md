## Lab: Implementing Authentication with Tokens and User Login

### Lab Overview

In this lab, you will add **user login** and **token-based authentication** to an existing Node.js + Express API. You will implement secure password handling, generate JSON Web Tokens (JWT), and protect API routes so that only authenticated users can access them.

This lab simulates a real-world backend requirement and builds on common patterns used in modern web applications.

---

## Learning Objectives

By the end of this lab, students will be able to:

* Explain how token-based authentication works
* Implement user login using email and password
* Hash and compare passwords securely
* Generate and verify JWT tokens
* Protect API routes using authentication middleware

---

## Prerequisites

Students should already be familiar with:

* JavaScript (ES6+)
* Node.js and Express
* RESTful APIs
* Basic middleware concepts

### Starting Point

An existing Express API with:

* A `User` model (or in-memory users array)
* A `/users` or `/auth` route file
* No authentication implemented yet

---

## Tools & Libraries

Students will use the following packages:

* `express`
* `jsonwebtoken`
* `bcryptjs`
* `dotenv`

> If not already installed, install dependencies:
>
> ```bash
> npm install jsonwebtoken bcryptjs dotenv
> ```

---

## Lab Tasks

### Task 1: Review the Existing API

1. Start the server and test existing routes using Postman or curl
2. Identify where authentication logic should live
3. Locate the user data source (database or in-memory array)

---

### Task 2: Hash User Passwords

1. Update user creation logic to hash passwords using `bcryptjs`
2. Ensure plain-text passwords are **never** stored
3. Verify hashing works by logging the stored password

**Expected Outcome:**

* User passwords are securely hashed before storage

---

### Task 3: Implement User Login

1. Create a `POST /auth/login` endpoint
2. Accept `email` and `password` in the request body
3. Validate that the user exists
4. Compare the provided password with the hashed password

**If login fails:**

* Return HTTP `401 Unauthorized`

---

### Task 4: Generate JWT Tokens

1. Create a JWT when login succeeds
2. Store the secret key in an environment variable
3. Include user identification data in the token payload
4. Set an expiration time (e.g., 1 hour)

**Response Example:**

```json
{
  "token": "<jwt-token>"
}
```

---

### Task 5: Protect Routes with Middleware

1. Create authentication middleware
2. Read the `Authorization` header
3. Verify the JWT token
4. Attach the decoded user info to `req.user`
5. Apply middleware to protected routes

**Protected Route Example:**

```http
GET /api/profile
Authorization: Bearer <token>
```

---

## Testing Checklist

Students should verify:

* ❌ Accessing protected routes without a token fails
* ❌ Invalid tokens are rejected
* ✅ Valid tokens allow access
* ✅ Login returns a token

---

## Deliverables

By the end of the lab, students should submit:

* Updated source code
* A short README explaining how to authenticate
* Screenshots or Postman collection showing successful login and protected route access

---

## Key Takeaways

* Token-based authentication is stateless and scalable
* Password hashing is critical for security
* Middleware is essential for protecting routes
* JWTs are widely used in real-world APIs
