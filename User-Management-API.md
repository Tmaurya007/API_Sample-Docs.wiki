A simple REST API for managing users. This API allows you to create, retrieve, update, and delete user records.

# Base URL
`https://api.example.com/v1`

# Authentication
This API uses Bearer Token Authentication.
## Header:
`Authorization: Bearer <your_access_token>`
# Endpoints Overview

Method | Endpoint | Description
-- | -- | --
GET | /users | Get all users
GET | /users/{id} | Get user by ID
POST | /users | Create a new user
PUT | /users/{id} | Update user details
DELETE | /users/{id} | Delete a user


# Get All Users
## Request:
`GET /users`

## Response:
`{`
  `"status": "success",`
  `"data": [`
    `{`
      `"id": 101,`
      `"name": "John Doe",`
      `"email": "john@example.com"`
    `}`
  `]`
`}`

# Get User by ID
## Request:
`GET /users/{id}`
## Path Parameter:

Name | Type | Description
-- | -- | --
id | int | User ID

## Response:
`{`
  `"status": "success",`
  `"data": {`
    `"id": 101,`
    `"name": "John Doe",`
    `"email": "john@example.com"`
  `}`
`}`

# Create User
## Request:
`POST /users`
## Request Body:
`{`
  `"name": "Jane Doe",`
  `"email": "jane@example.com",`
  `"password": "securePassword123"`
`}`
## Response:
`{`
  `"status": "success",`
  `"message": "User created successfully",`
  `"data": {`
    `"id": 102,`
    `"name": "Jane Doe",`
    `"email": "jane@example.com"`
  `}`
`}`

## Update User
## Request:
`PUT /users/{id}`
## Request Body:
`{`
  `"name": "Jane Smith"`
`}`
## Response:
`{`
  `"status": "success",`
  `"message": "User updated successfully"`
`}`
# Delete User
## Request:
`DELETE /users/{id}`
## Response:
`{`
  `"status": "success",`
  `"message": "User deleted successfully"`
`}`
# Error Handling
Code | Message | Description
-- | -- | --
400 | Bad Request | Invalid input
401 | Unauthorized | Missing/invalid token
404 | Not Found | Resource not found
500 | Internal Server Error | Server error

## Error Response Example:
`{`
  `"status": "error",`
  `"message": "User not found"`
`}`
# Sample cURL Request
`curl -X GET "https://api.example.com/v1/users" \`
`-H "Authorization: Bearer your_access_token"`

[!NOTE]
* All responses are in JSON format.
* Ensure proper authentication before making requests.
* API versioning is handled via the URL (/v1).

# Getting Started
1. Clone the repository
1. Set up your environment variables
1. Use Postman or cURL to test endpoints
