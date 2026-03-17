# Task 1: Basic CRUD API with Express & MongoDB

## Objective
Build a RESTful API for managing "Products" using Express.js and MongoDB. This foundational task teaches Express.js fundamentals, MongoDB schema design, CRUD operations, REST API best practices, and error handling middleware.

---

## Project Structure
```
project-root/
├── server.js              # Entry point
├── .env                   # Environment variables
├── models/
│   └── Product.js         # MongoDB schema for Product
├── controllers/
│   └── productController.js   # Business logic (CRUD operations)
├── routes/
│   └── productRoutes.js   # API endpoints
└── middleware/
    └── validateProduct.js # Input validation middleware
```

---

## Skills Gained
- Express.js fundamentals (routes, middleware, server configuration)
- MongoDB schema design with Mongoose (data types, constraints, timestamps)
- CRUD operations using Mongoose methods
- REST API best practices (HTTP verbs, status codes, endpoint naming)
- Error handling middleware
- Request validation with express-validator

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/products` | Create a new product |
| GET | `/products` | Get all products |
| GET | `/products/:id` | Get product by ID |
| PUT | `/products/:id` | Update product by ID |
| DELETE | `/products/:id` | Delete product by ID |

---

## Setup Instructions

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Update the `.env` file with your MongoDB connection string:
```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/products-db
```

### 3. Start the Server
```bash
node server.js
```

---

## Testing the API

Use Postman, Thunder Client (VS Code), or curl to test the endpoints:

### Create Product (POST)
```bash
POST http://localhost:3000/products
Content-Type: application/json

{
  "name": "Laptop",
  "price": 999.99,
  "inStock": true
}
```

### Get All Products (GET)
```bash
GET http://localhost:3000/products
```

### Get Product by ID (GET)
```bash
GET http://localhost:3000/products/{id}
```

### Update Product (PUT)
```bash
PUT http://localhost:3000/products/{id}
Content-Type: application/json

{
  "name": "Updated Laptop",
  "price": 899.99
}
```

### Delete Product (DELETE)
```bash
DELETE http://localhost:3000/products/{id}
```

---

## Validation Rules
- **name**: Required, cannot be empty
- **price**: Required, must be greater than 0
- **inStock**: Optional, defaults to `true`

---

## Credits
This project was completed as part of an internship at **Soft Nexis Technology**.

Special thanks to the team at **Soft Nexis Technology** for providing guidance and resources for this task.

---

## Dependencies
- express
- mongoose
- dotenv
- express-validator

---

## License
ISC
