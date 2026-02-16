# 📚 Books REST API

A simple REST API built using Node.js and Express to manage a list of books using in-memory storage.

## 🚀 Features

- Get all books
- Get a single book by ID
- Add a new book
- Update an existing book
- Delete a book

## 🛠 Tech Stack

- Node.js
- Express.js
- CORS
- Nodemon

## 📂 Project Structure

books-api/
│
├── app.js
├── package.json
├── routes/
│   └── books.js
└── README.md

## ▶️ How to Run

1. Clone the repository
2. Install dependencies:

   npm install

3. Start the server:

   npm run dev

Server runs at:
http://localhost:3000

## 📌 API Endpoints

| Method | Endpoint        | Description        |
|--------|-----------------|-------------------|
| GET    | /books          | Get all books     |
| GET    | /books/:id      | Get one book      |
| POST   | /books          | Add new book      |
| PUT    | /books/:id      | Update book       |
| DELETE | /books/:id      | Delete book       |

