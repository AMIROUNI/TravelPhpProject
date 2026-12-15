# Travel PHP Project

A travel management web application built with **PHP** and **MySQL**. It includes user and admin authentication, an admin dashboard for managing travel items with images, and user-facing pages to browse offers and view details.

## Features
- User and admin login
- User sign-up
- Admin dashboard to add, update, and delete travel items (with image upload)
- User page to browse travel items and view details
- Custom CSS and JavaScript UI

## Tech Stack
- PHP
- MySQL (PDO)
- HTML, CSS, JavaScript

## Project Structure
~~~
TravelPhpProject/
├── index.php         # Login page
├── signup.php        # User registration
├── admin.php         # Admin model/login logic
├── user.php          # User model/login logic
├── connect.php       # Database connection
├── adminPage.php     # Admin dashboard
├── userPage.php      # User home page
├── item.php          # Travel item details
├── update.php / delete.php / image.php
├── images/
├── style.css
└── travel.js
~~~

## Getting Started

### Prerequisites
- PHP (with PDO MySQL extension)
- MySQL / MariaDB
- XAMPP, WAMP, LAMP, or PHP's built-in server

### Setup
1. Create a MySQL database and the required tables (users, admin, travel items). Note: no SQL dump is included, so the schema must be created manually.
2. Update the database credentials in `connect.php`.
3. Place the project in your web root (e.g. `htdocs`) or run:

~~~bash
php -S localhost:8000
~~~

Then open http://localhost:8000/index.php.

## Author
**Amir El Ouni (AMIROUNI)** — [GitHub](https://github.com/AMIROUNI)
