
# **API Documentation**

This document provides details about the APIs available in the CampusCupid backend. The base URL for all endpoints is:
```
http://localhost:8080
```

## **1. User Registration**
Register a new user.

### **Endpoint**
```
POST /register
```

### **Request Body**
| Field      | Type   | Description                |
|------------|--------|----------------------------|
| `username` | string | Unique username for the user. |
| `email`    | string | Unique email for the user.    |
| `password` | string | Password for the user.        |

### **Example Request**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "password123"
}
```

### **Response**
- **Status Code**: `201 Created`
- **Body**:
  ```json
  {
    "message": "User registered successfully"
  }
  ```

## **2. User Login**
Authenticate a user and return a JWT token.

### **Endpoint**
```
POST /login
```

### **Request Body**
| Field      | Type   | Description                |
|------------|--------|----------------------------|
| `username` | string | Username of the user.      |
| `password` | string | Password of the user.      |

### **Example Request**
```json
{
  "username": "john_doe",
  "password": "password123"
}
```

### **Response**
- **Status Code**: `200 OK`
- **Body**:
  ```json
  {
    "token": "sample_jwt_token"
  }
  ```

## **3. Get User Profile**
Fetch the profile of the authenticated user.

### **Endpoint**
```
GET /profile
```

### **Headers**
| Field           | Type   | Description                |
|-----------------|--------|----------------------------|
| `Authorization` | string | JWT token (e.g., `Bearer sample_jwt_token`). |

### **Response**
- **Status Code**: `200 OK`
- **Body**:
  ```json
  {
    "user": {
      "ID": 1,
      "Username": "john_doe",
      "Email": "john@example.com",
      "CreatedAt": "2025-02-07T12:00:00Z",
      "UpdatedAt": "2025-02-07T12:00:00Z",
      "DeletedAt": null
    }
  }
  ```

## **Error Responses**
All endpoints return standardized error responses in case of failure.

### **Common Error Codes**
| Status Code | Description                              |
|-------------|------------------------------------------|
| `400`       | Bad request (invalid input).             |
| `401`       | Unauthorized (invalid credentials).      |
| `404`       | Resource not found.                      |
| `500`       | Internal server error.                   |

### **Example Error Response**
```json
{
  "error": "Invalid credentials"
}
```

## **Example Workflow**
1. **Register a User**:
   - Call `POST /register` to create a new user.
   - Example:
     ```bash
     curl -X POST http://localhost:8080/register \
     -H "Content-Type: application/json" \
     -d '{"username": "john_doe", "email": "john@example.com", "password": "password123"}'
     ```

2. **Login**:
   - Call `POST /login` to authenticate and get a JWT token.
   - Example:
     ```bash
     curl -X POST http://localhost:8080/login \
     -H "Content-Type: application/json" \
     -d '{"username": "john_doe", "password": "password123"}'
     ```

3. **Fetch Profile**:
   - Call `GET /profile` with the JWT token to fetch the user's profile.
   - Example:
     ```bash
     curl -X GET http://localhost:8080/profile \
     -H "Authorization: Bearer sample_jwt_token"
     ```
