<div align="center">

# 📚 Bookshelf API

**A clean, lightweight RESTful API for managing a personal bookshelf, built with Node.js and Hapi.**

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Hapi](https://img.shields.io/badge/Hapi-20.2.1-F47B20?style=for-the-badge&logo=hapi&logoColor=white)](https://hapi.dev/)
[![ESLint](https://img.shields.io/badge/ESLint-Airbnb_Base-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)](https://eslint.org/)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue?style=for-the-badge)](https://opensource.org/licenses/ISC)

</div>

---

## 📖 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [API Reference](#-api-reference)
  - [Add a Book](#1-add-a-book)
  - [Get All Books](#2-get-all-books)
  - [Get Book by ID](#3-get-book-by-id)
  - [Update Book by ID](#4-update-book-by-id)
  - [Delete Book by ID](#5-delete-book-by-id)
- [Testing with Postman](#-testing-with-postman)
- [Linting](#-linting)
- [License](#-license)

---

## 🌟 About the Project

**Bookshelf API** is a RESTful web service for performing full CRUD (Create, Read, Update, Delete) operations on a collection of books. It uses in-memory storage, generates unique 16-character IDs with `nanoid`, automatically tracks reading completion (`finished`) and timestamps (`insertedAt`, `updatedAt`), and supports query-based filtering.

> [!NOTE]
> The API runs on `http://localhost:5000` with CORS enabled (`origin: ['*']`), and its JSON response messages are returned in Indonesian.

---

## ✨ Features

- **Full CRUD Operations** — Create, retrieve, update, and delete books via clean REST endpoints.
- **Query Filtering** — Filter books by `name` (case-insensitive substring), `reading` status (`0` or `1`), and `finished` status (`0` or `1`).
- **Input Validation** — Enforces required `name` fields and ensures `readPage` never exceeds `pageCount`.
- **Automatic Metadata** — Automatically generates unique `id` (`nanoid(16)`), `finished` boolean, `insertedAt`, and `updatedAt` ISO timestamps.
- **CORS Enabled** — Ready to be consumed by browser-based frontends.
- **Postman Collection Included** — Comes with ready-to-use Postman collection and environment files for automated endpoint testing.

---

## 🛠 Tech Stack

| Technology | Purpose |
| --- | --- |
| [Node.js](https://nodejs.org/) | JavaScript runtime environment |
| [@hapi/hapi](https://hapi.dev/) `^20.2.1` | Web framework for routing & request handling |
| [nanoid](https://github.com/ai/nanoid) `^3.3.1` | Unique 16-character book ID generator |
| [nodemon](https://nodemon.io/) `^2.0.15` | Auto-reloading development server |
| [ESLint](https://eslint.org/) `^7.19.0` | Code linting with `eslint-config-airbnb-base` |

---

## 📁 Project Structure

```text
bookshelf-api/
├── BookshelfAPITestCollectionAndEnvironment/
│   ├── Bookshelf API Test.postman_collection.json
│   └── Bookshelf API Test.postman_environment.json
├── src/
│   ├── books.js        # In-memory array storage for books
│   ├── handler.js      # Route handlers & validation logic
│   ├── routes.js       # API route definitions
│   └── server.js       # Hapi server configuration & startup
├── .eslintrc.json      # ESLint configuration (Airbnb base)
├── .gitignore
├── package.json
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v14+ recommended) and **npm** installed on your machine.

### Installation & Running

1. **Clone the repository**

   ```bash
   git clone https://github.com/IkkyKun10/bookshelf-api.git
   cd bookshelf-api
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start the server**

   ```bash
   npm start
   ```

   Once running, you should see:

   ```text
   Server berjalan pada http://localhost:5000
   ```

---

## 📡 API Reference

**Base URL:** `http://localhost:5000`

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/books` | Add a new book |
| `GET` | `/books` | Get all books (supports query filters) |
| `GET` | `/books/{id}` | Get detailed information of a book |
| `PUT` | `/books/{id}` | Update an existing book by ID |
| `DELETE` | `/books/{id}` | Delete a book by ID |

---

### 1. Add a Book

`POST /books`

Creates a new book entry. `name` is required, and `readPage` must not be greater than `pageCount`.

<details>
<summary><strong>Request Body, cURL & Responses (201, 400, 500)</strong></summary>

#### Request Body

```json
{
  "name": "Clean Code",
  "year": 2008,
  "author": "Robert C. Martin",
  "summary": "A Handbook of Agile Software Craftsmanship",
  "publisher": "Prentice Hall",
  "pageCount": 464,
  "readPage": 120,
  "reading": true
}
```

#### cURL Example

```bash
curl -X POST http://localhost:5000/books \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Clean Code",
    "year": 2008,
    "author": "Robert C. Martin",
    "summary": "A Handbook of Agile Software Craftsmanship",
    "publisher": "Prentice Hall",
    "pageCount": 464,
    "readPage": 120,
    "reading": true
  }'
```

#### Responses

- **201 Created** — Book successfully added:

  ```json
  {
    "status": "success",
    "message": "Buku berhasil ditambahkan",
    "data": {
      "bookId": "1L7ZtDUFeGs7VlEt"
    }
  }
  ```

- **400 Bad Request** — Missing `name`:

  ```json
  {
    "status": "fail",
    "message": "Gagal menambahkan buku. Mohon isi nama buku"
  }
  ```

- **400 Bad Request** — `readPage` is greater than `pageCount`:

  ```json
  {
    "status": "fail",
    "message": "Gagal menambahkan buku. readPage tidak boleh lebih besar dari pageCount"
  }
  ```

- **500 Internal Server Error** — Unexpected insertion failure:

  ```json
  {
    "status": "fail",
    "message": "Buku gagal ditambahkan"
  }
  ```

</details>

---

### 2. Get All Books

`GET /books`

Returns a summary list of all stored books (`id`, `name`, `publisher`).

#### Query Parameters (Optional)

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | Filter books whose name contains the given string (case-insensitive) |
| `reading` | `0` \| `1` | `1` for books currently being read, `0` for unread/not reading |
| `finished` | `0` \| `1` | `1` for finished books (`pageCount === readPage`), `0` for unfinished |

<details>
<summary><strong>cURL & Response (200)</strong></summary>

#### cURL Example

```bash
curl "http://localhost:5000/books?reading=1&finished=0"
```

#### Response

- **200 OK**:

  ```json
  {
    "status": "success",
    "data": {
      "books": [
        {
          "id": "1L7ZtDUFeGs7VlEt",
          "name": "Clean Code",
          "publisher": "Prentice Hall"
        }
      ]
    }
  }
  ```

</details>

---

### 3. Get Book by ID

`GET /books/{id}`

Returns the complete details of a specific book.

<details>
<summary><strong>cURL & Responses (200, 404)</strong></summary>

#### cURL Example

```bash
curl http://localhost:5000/books/1L7ZtDUFeGs7VlEt
```

#### Responses

- **200 OK**:

  ```json
  {
    "status": "success",
    "data": {
      "book": {
        "id": "1L7ZtDUFeGs7VlEt",
        "name": "Clean Code",
        "year": 2008,
        "author": "Robert C. Martin",
        "summary": "A Handbook of Agile Software Craftsmanship",
        "publisher": "Prentice Hall",
        "pageCount": 464,
        "readPage": 120,
        "finished": false,
        "reading": true,
        "insertedAt": "2026-12-05T15:00:00.000Z",
        "updatedAt": "2026-12-05T15:00:00.000Z"
      }
    }
  }
  ```

- **404 Not Found**:

  ```json
  {
    "status": "fail",
    "message": "Buku tidak ditemukan"
  }
  ```

</details>

---

### 4. Update Book by ID

`PUT /books/{id}`

Updates an existing book's properties and recalculates `finished` and `updatedAt`.

<details>
<summary><strong>Request Body, cURL & Responses (200, 400, 404)</strong></summary>

#### Request Body

```json
{
  "name": "Clean Code (Revised)",
  "year": 2008,
  "author": "Robert C. Martin",
  "summary": "A Handbook of Agile Software Craftsmanship",
  "publisher": "Prentice Hall",
  "pageCount": 464,
  "readPage": 464,
  "reading": false
}
```

#### cURL Example

```bash
curl -X PUT http://localhost:5000/books/1L7ZtDUFeGs7VlEt \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Clean Code (Revised)",
    "year": 2008,
    "author": "Robert C. Martin",
    "summary": "A Handbook of Agile Software Craftsmanship",
    "publisher": "Prentice Hall",
    "pageCount": 464,
    "readPage": 464,
    "reading": false
  }'
```

#### Responses

- **200 OK** — Book successfully updated:

  ```json
  {
    "status": "success",
    "message": "Buku berhasil diperbarui"
  }
  ```

- **400 Bad Request** — Missing `name`:

  ```json
  {
    "status": "fail",
    "message": "Gagal memperbarui buku. Mohon isi nama buku"
  }
  ```

- **400 Bad Request** — `readPage` is greater than `pageCount`:

  ```json
  {
    "status": "fail",
    "message": "Gagal memperbarui buku. readPage tidak boleh lebih besar dari pageCount"
  }
  ```

- **404 Not Found** — Book ID does not exist:

  ```json
  {
    "status": "fail",
    "message": "Gagal memperbarui buku. Id tidak ditemukan"
  }
  ```

</details>

---

### 5. Delete Book by ID

`DELETE /books/{id}`

Removes a book from the collection by its ID.

<details>
<summary><strong>cURL & Responses (200, 404)</strong></summary>

#### cURL Example

```bash
curl -X DELETE http://localhost:5000/books/1L7ZtDUFeGs7VlEt
```

#### Responses

- **200 OK** — Book successfully deleted:

  ```json
  {
    "status": "success",
    "message": "Buku berhasil dihapus"
  }
  ```

- **404 Not Found** — Book ID does not exist:

  ```json
  {
    "status": "fail",
    "message": "Buku gagal dihapus. Id tidak ditemukan"
  }
  ```

</details>

---

## 🧪 Testing with Postman

This repository includes an official Postman test suite under `BookshelfAPITestCollectionAndEnvironment/`:

1. Start the local server with `npm start`.
2. Open **Postman** and click **Import**.
3. Import both files from `BookshelfAPITestCollectionAndEnvironment/`:
   - `Bookshelf API Test.postman_collection.json`
   - `Bookshelf API Test.postman_environment.json`
4. Select the **Bookshelf API Test** environment in the top-right dropdown.
5. Open the **Bookshelf API Test** collection and click **Run** to execute all automated test assertions.

---

## 🧹 Linting

This project uses ESLint with the Airbnb base style guide. Run the linter with:

```bash
npm run lint
```

---

## 📄 License

This project is licensed under the **ISC License** — see [package.json](package.json) for details.
