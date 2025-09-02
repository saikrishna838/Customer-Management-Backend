# Customer Management System - Backend

Node.js Express backend server for the Customer Management System.

## Features

- RESTful API for customer and address management
- SQLite database with automatic schema creation
- CORS enabled for cross-origin requests
- Input validation and error handling
- Comprehensive customer and address CRUD operations

## API Endpoints

### Customers
- `GET /api/customers` - Get all customers (with search and pagination)
- `GET /api/customers/:id` - Get customer by ID
- `POST /api/customers` - Create new customer
- `PUT /api/customers/:id` - Update customer
- `DELETE /api/customers/:id` - Delete customer

### Addresses
- `GET /api/customers/:id/addresses` - Get customer addresses
- `POST /api/customers/:id/addresses` - Create new address for customer
- `PUT /api/addresses/:id` - Update address
- `DELETE /api/addresses/:id` - Delete address

### Health Check
- `GET /api/health` - Server health check

## Installation

```bash
npm install
```

## Environment Variables

Create a `.env` file:

```env
PORT=5000
NODE_ENV=development
```

## Running the Server

```bash
# Development
npm start

# Production
NODE_ENV=production npm start
```

## Database

Uses SQLite database with automatic table creation on first run.

## Technologies Used

- Node.js
- Express.js
- SQLite3
- CORS
- JSON parsing middleware

## Frontend Repository

The frontend for this application is available at:
https://github.com/saikrishna838/Customer-Management-Frontend

## License

MIT
