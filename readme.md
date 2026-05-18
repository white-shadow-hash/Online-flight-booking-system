# Online Flight Booking Management System

A web-based flight booking and management system built with PHP, MySQL, and HTML/CSS/JavaScript. This system allows users to search for flights, book tickets, manage bookings, and provides admin functionality for managing flights and users.

## Features

### User Features
- **Flight Search**: Search for flights based on source, destination, and date
- **Flight Booking**: Book flights with passenger details
- **E-Ticket Generation**: Generate electronic tickets after successful booking
- **My Flights**: View and manage booked flights
- **User Registration & Login**: Secure user authentication system
- **Password Reset**: Forgot password functionality
- **Feedback System**: Submit feedback about flights/services

### Admin Features
- **Dashboard**: Admin panel for system management
- **Flight Management**: Add, edit, and delete flights
- **User Management**: View and manage registered users
- **Booking Management**: View and manage all flight bookings
- **System Settings**: Configure system parameters

## Technology Stack

- **Backend**: PHP (7.4+)
- **Database**: MySQL/MariaDB
- **Frontend**: HTML, CSS, JavaScript
- **Web Server**: Apache (XAMPP recommended)

## Prerequisites

- PHP version >= 7.4 (recommended 5.6 or 7.4)
- MySQL/MariaDB database
- Apache web server
- XAMPP (recommended for local development)

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/white-shadow-hash/Online-flight-booking-system.git
   ```

2. **Database Setup**
   - Create a database named `ofbsphp` in phpMyAdmin
   - Import the SQL file: `database/ofbms_db.sql`

3. **Web Server Configuration**
   - Place the project files in your web server's document root (e.g., `htdocs` for XAMPP)
   - Ensure PHP extensions are enabled

4. **Access the Application**
   - Navigate to `http://localhost/ofbms` in your browser

## Default Admin Credentials

- **Username**: `admin`
- **Password**: `admin123`

## Project Structure

```
ofbms/
├── admin/           # Admin panel files
├── assets/          # CSS, JS, images
├── database/        # SQL database file
├── helpers/         # Helper functions
├── includes/        # Common includes (header, footer, db connection)
├── sub-views/       # Sub-view components
├── vendor/          # Third-party libraries
├── book_flight.php  # Flight booking page
├── e_ticket.php     # E-ticket generation
├── feedback.php     # Feedback form
├── index.php        # Home page
├── login.php        # Login page
├── my_flights.php   # User's booked flights
├── payment.php      # Payment processing
├── register.php     # User registration
└── ticket.php       # Ticket view
```

## Known Issues

- Some compatibility issues with PHP 8.1 and MariaDB 10.24
- Recommended to use PHP 5.6 or 7.4 for best compatibility

## Credits

- **Originally Developed By**: Sujoy Dcunha, Christina Pereira, Mark Coutinho
- **Modified By**: J. Karthik, Vasanth B, Afzal
- **Downloaded from**: codeastro.com

## License

This project is available for educational purposes.

## Support

For more projects and support, visit [codeastro.com](http://codeastro.com)