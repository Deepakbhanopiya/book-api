# Book API Project

## Description
A simple REST API built with Express.js for managing books. Supports CRUD operations.

## Installation
```bash
npm install
```

## Running the Server
```bash
npm start
```
Or, for development with auto-reload:
```bash
npm run dev
```

## API Endpoints
- **GET /books** - Get all books
- **POST /books** - Add a new book
- **PUT /books/:id** - Update a book by ID
- **DELETE /books/:id** - Delete a book by ID

## Example POST Body
```json
{
  "title": "Sample Book",
  "author": "John Doe"
}
```

## Status Codes
- 200 OK
- 201 Created
- 204 No Content
- 400 Bad Request
- 404 Not Found
- 500 Internal Server Error
