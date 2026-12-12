# Bookshare

A RESTful API for a community-based book-sharing platform, developed as a final project for the Skillwill programming course.

## Project Overview

Bookshare is a platform that allows registered users to share books with others free of charge. Users can offer their books, browse available books, and express interest in borrowing books shared by other members.

Unauthenticated users can browse the list of available books, while registered users can access additional features such as managing their books and handling borrowing requests.

## Key Features

### User Authentication
- User registration using email and password.
- User login and logout.
- Token-based authentication.

### Book Management
- Create, retrieve, update, and delete books (CRUD).
- Search and filter books by title, author, genre, and location.
- View book pickup location.
- Track book availability.

### Interest Management
- Express interest in borrowing a book.
- View interest requests for books you own.
- Accept or reject borrowing requests.
- Automatically update book availability when an interest is accepted.

## Technologies Used

- **Python** – Backend programming language.
- **Django** – Web framework.
- **Django REST Framework** – REST API development.
- **SQLite** – Database.
- **Swagger** – API documentation.
- **Git** – Version control.

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/user/register/` | Register a new user |
| POST | `/api/user/login/` | Log in |
| POST | `/api/user/logout/` | Log out |

### Books

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/books/` | Retrieve all books |
| POST | `/api/books/` | Create a new book |
| GET | `/api/books/{slug}/` | Retrieve book details |
| PUT | `/api/books/{slug}/` | Update a book |
| PATCH | `/api/books/{slug}/` | Partially update a book |
| DELETE | `/api/books/{slug}/` | Delete a book |
| GET | `/api/books/{slug}/interests/` | View book interests |
| POST | `/api/books/{slug}/accept-interest/` | Accept an interest |
| POST | `/api/books/{slug}/reject-interest/` | Reject an interest |

### Interests

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/interests/` | Express interest in a book |
| GET | `/api/interests/` | Retrieve relevant interests |
| GET | `/api/interests/{id}/` | Retrieve interest details |
| DELETE | `/api/interests/{id}/` | Delete an interest |

## Access Control

The API uses token-based authentication to protect user-specific operations.

- Only authenticated users can add books or express interest in borrowing a book.
- Only book owners can update or delete their books.
- Only book owners can view and manage interest requests for their books.
- Users can delete their own interest requests if they have not been accepted.

## API Documentation

Interactive API documentation is available through Swagger:

`/swagger`

## Project Purpose

This project was developed as part of the Skillwill programming course to gain practical experience in backend development, RESTful API design, database management, authentication, and implementing business logic with Django REST Framework.
