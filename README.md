# EstateServe

EstateServe is an estate services management system built for Kenyan residential communities. It provides one platform for residents to discover, book, pay for, and track local estate services.

## Features

- Resident, service provider, delivery personnel, and administrator roles
- Booking and service lifecycle management
- Simulated M-Pesa payment records
- Booking status tracking and notifications
- Provider reviews and ratings
- Separate dashboards for each user role
- Seed data for demo and testing

## Services

- Laundry
- Car washing
- Grocery shopping
- House cleaning
- Plumbing and repairs
- Food delivery
- Salon and barber services

## Tech Stack

- PHP
- MySQL or MariaDB
- PDO
- Bootstrap 5
- Bootstrap Icons

## Project Structure

```text
admin/       Administrator dashboard and management pages
assets/      Images and icons
database/    Database schema and seed data
includes/    Authentication and database helpers
provider/    Service provider dashboard and booking tools
resident/    Resident dashboard and booking tools
delivery/    Delivery personnel dashboard and tools
index.php    Public landing page
login.php    User login
register.php User registration
logout.php   Session logout
```

## Requirements

- PHP 7.4 or newer
- MySQL or MariaDB
- Apache or another PHP-compatible web server
- PDO MySQL PHP extension

XAMPP or Laragon is recommended for local development.

## Local Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Carole-nj/estateserve.git
   cd estateserve
   ```

2. Place the project inside your web server document root, such as:

   ```text
   C:\xampp\htdocs\estateserve
   ```

3. Start Apache and MySQL.

4. Import the database:

   ```bash
   mysql -u root -p < database/estateserve_db.sql
   ```

   Or open phpMyAdmin, select **Import**, and upload `database/estateserve_db.sql`.

5. Confirm the database settings in `includes/db.php`:

   ```php
   $host = 'localhost';
   $dbname = 'estateserve_db';
   $username = 'root';
   $password = '';
   ```

6. Open the application in a browser:

   ```text
   http://localhost/estateserve/
   ```

## Demo Accounts

The database seed script creates the following accounts. The password for every account is `password123`.

| Role | Email |
| --- | --- |
| Administrator | `admin@estateserve.com` |
| Resident | `caroline@example.com` |
| Resident | `david@example.com` |
| Provider | `peter@example.com` |
| Provider | `grace@example.com` |
| Delivery | `brian@example.com` |

Provider `samuel@example.com` is seeded with a pending status and will need administrator approval before login.

## Database

The SQL file creates the `estateserve_db` database and includes tables for:

- Users
- Services
- Bookings
- Payments
- Reviews
- Notifications

It also includes demo users, services, bookings, payments, and notifications.

## Notes

- Authentication uses PHP sessions.
- Payments are simulated and are not connected to a live M-Pesa API.
- Application redirects use localhost URLs, so update `includes/auth.php` if the project is hosted in a different directory or domain.
