
# Project Overview

This project is a PHP and MySQL-based web application designed to manage different administrative records through a simple web interface.

It includes modules for managing student details, employee information, departments, categories, and items. The application uses PHP for server-side processing and MySQL for database connectivity and data management.

# Features

- Student Details Management
- Employee Management
- Department Management
- Category Management
- Item Management
- Form Validation
- Database Connectivity
- Admin Interface
- Record Insertion and Management

# Technologies Used

- PHP
- MySQL
- HTML
- CSS
- JavaScript
- Bootstrap
- jQuery

# Project Structure

```text
mini_project/
│
├── arttouch.sql
│
└── bca23006/
    ├── admin/
    │   ├── studentdetails.php
    │   ├── employee.php
    │   ├── department.php
    │   ├── category.php
    │   ├── item.php
    │   ├── header.php
    │   └── assets/
    │
    ├── classes/
    │   ├── database.php
    │   ├── DataAccess.class.php
    │   ├── FormAssist.class.php
    │   ├── FormValidator.class.php
    │   └── FileUpload.class.php
    │
    └── config/
        ├── database.php
        └── autoload.php
```

#Requirements

- XAMPP or WAMP Server
- PHP
- MySQL
- Web Browser
- VS Code (optional)

# Installation and Setup

1. Download or clone this repository.
2. Extract the project into the server's web directory.
3. Start Apache and MySQL using XAMPP.
4. Configure the database connection in `config/database.php`.
5. Import the appropriate SQL database through phpMyAdmin.
6. Update the project path in `config/autoload.php`.
7. Open the project through your local browser.

# Learning Outcomes

- Understanding PHP programming.
- Working with MySQL databases.
- Implementing database connectivity.
- Creating and validating web forms.
- Managing records using PHP.
- Understanding basic web application architecture.

# Developer

**Anna Rose Martin**

Computer Science Student

# License

This project is intended for educational and learning purposes.
