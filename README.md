# Joga MySQL OOP

A small REST API for a yoga blog, built with **Node.js**, **Express** and plain **MySQL** (`mysql2`, no ORM). The code uses classes: a reusable base SQL model, specific models for articles and authors, and controller classes.

> 📚 This project is a school assignment and is made for learning purposes only.

## Features

- List all articles and view one article by its slug
- View an author together with their articles
- Create, update and delete articles
- Reusable `BaseSQLModel` class with generic queries (`findAll`, `findById`, `findOne`, `findMany`, `create`, `update`, `delete`)
- Parameterised queries (`?` and `??` placeholders) to avoid SQL injection

## Tech stack

| Part          | Technology |
| ------------- | ---------- |
| Runtime       | Node.js    |
| Web framework | Express 5  |
| Database      | MySQL (via `mysql2`, connection pool) |

## Project structure

```
.
├── index.js                  # App entry point (port 3025)
├── controllers/
│   ├── article.js            # Article controller class
│   └── author.js             # Author controller class
├── models/
│   ├── base.js               # BaseSQLModel – generic SQL queries
│   ├── article.js            # ArticleModel (table `article`)
│   └── author.js             # AuthorModel (table `author`)
├── routes/
│   └── articles.js           # All routes
├── utils/
│   └── db.js                 # MySQL connection pool
├── views/                    # Handlebars templates (not used by the JSON API yet)
└── public/style/app.css      # Stylesheet for the templates
```

## Getting started

### 1. Requirements

- Node.js (a recent LTS version)
- A running MySQL server

### 2. Install dependencies

```bash
npm install
```

### 3. Create the database

The project uses two tables, `author` and `article`. Example schema:

```sql
CREATE DATABASE joga_mysql;
USE joga_mysql;

CREATE TABLE author (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255) NOT NULL
);

CREATE TABLE article (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(255) NOT NULL UNIQUE,
  image VARCHAR(255) NOT NULL,
  body TEXT NOT NULL,
  published DATETIME NOT NULL,
  author_id INT,
  FOREIGN KEY (author_id) REFERENCES author(id)
);
```

### 4. Configure the database connection

`utils/db.js` reads these environment variables (defaults in brackets):

| Variable      | Default       |
| ------------- | ------------- |
| `DB_HOST`     | `localhost`   |
| `DB_USER`     | `dbuser`      |
| `DB_PASSWORD` | `qwerty`      |
| `DB_NAME`     | `joga_mysql`  |

Set them in your shell (the project does not load a `.env` file), for example:

```bash
export DB_USER=myuser
export DB_PASSWORD=mypassword
```

### 5. Start the server

```bash
npm start
```

The server runs at <http://localhost:3025>.

## API endpoints

| Method | Endpoint               | Description                                 |
| ------ | ---------------------- | ------------------------------------------- |
| GET    | `/`                    | Get all articles                            |
| GET    | `/article/:slug`       | Get one article by slug                     |
| GET    | `/author/:id`          | Get an author with all of their articles    |
| POST   | `/article/create`      | Create a new article                        |
| PUT    | `/article/edit/:id`    | Update an article (only the sent fields)    |
| DELETE | `/article/delete/:id`  | Delete an article                           |

#### Example: create an article

```http
POST /article/create
Content-Type: application/json

{
  "name": "Evening stretch",
  "slug": "evening-stretch",
  "image": "evening.jpg",
  "body": "<p>Relax before bed.</p>",
  "author_id": 2
}
```

The `published` date is set automatically to the current time when an article is created.

#### Example: update an article

```http
PUT /article/edit/4
Content-Type: application/json

{ "name": "Evening stretch routine" }
```

### Error responses

Errors are returned as JSON, for example:

```json
{ "error": "Article not found" }
```

- `404` – article or author not found (update, delete, author lookup)
- `400` – no article fields were provided in the update request
- `500` – database or other unexpected error

## Notes

- The `views/` (Handlebars) and `public/` folders are from the earlier version of the project; the current app only returns JSON.
- This is a learning project; there is no authentication or detailed input validation.
