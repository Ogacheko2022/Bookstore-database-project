# 📚 Online Bookstore Database System

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PHP](https://img.shields.io/badge/PHP-7.4+-777BB4?logo=php&logoColor=white)](https://php.net)
[![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?logo=mysql&logoColor=white)](https://mysql.com)

A comprehensive online bookstore database system with customer and administrator interfaces, built as in fulfillment of a semester project (Database Management Systems) at Stephen F. Austin State University.

## Project Overview

This project implements a full-featured online bookstore management system with:

- **Customer View**: Browse books, manage accounts, place orders
- **Administrator View**: Manage inventory, customers, orders, and suppliers
- **Secure Authentication**: Role-based access control
- **Data Integrity**: Complete relational database with referential integrity

## Architecture

### Database Schema
- **11+ Tables** with proper normalization
- **Complex Relationships**: 1:1, 1:N, and M:N relationships
- **Referential Integrity**: Foreign key constraints
- **Indexed Queries**: Optimized for performance

### Technology Stack
- **Backend**: PHP 7.4+
- **Database**: MySQL 8.0+
- **Frontend**: HTML5, CSS3 (SCSS), JavaScript
- **Authentication**: Session-based with password hashing

## Features

### Customer Features
- Create and manage accounts
- Search books using keywords
- Browse books by title, publication, category
- View book reviews and descriptions
- Add books to cart/order
- Modify order quantities
- Place and track orders

### Administrator Features
- View and manage customer accounts
- Full order management (view, approve, modify)
- Complete book inventory control
- Supplier management
- Author management
- Remove entities from database

## Security Features

 **Note**: This project includes cybersecurity considerations for educational purposes. See [SECURITY.md] for detailed security analysis.

- **Password Hashing**: bcrypt/salted password storage
- **SQL Injection Prevention**: Prepared statements and parameterized queries
- **XSS Protection**: Input sanitization and output encoding
- **CSRF Protection**: Token-based form validation
- **Session Security**: Secure cookie handling and timeout policies
- **Role-Based Access Control (RBAC)**: Distinct admin/customer permissions
- **Data Validation**: Server-side and client-side validation
- **HTTPS Enforcement**: Recommended for production deployment

## Installation

### Prerequisites
- PHP 7.4 or higher
- MySQL 8.0 or higher
- Web server (Apache/Nginx)
- Composer (optional)

### Setup Instructions

bash
# Clone the repository
git clone https://github.com/yourusername/bookstore-database-project.git
cd bookstore-database-project

# Import database schema
mysql -u root -p < database/schema.sql

# Configure database connection
cp config/config.example.php config/config.php
# Edit config.php with your database credentials

# Start the application
# For PHP built-in server:
php -S localhost:8000

# Or configure your web server to point to the public directory
