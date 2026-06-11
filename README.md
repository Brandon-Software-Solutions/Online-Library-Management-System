# 📚 Library Management System

A web-based Library Management System built with **PHP** and **MySQL**, featuring separate portals for Admins and Students. The system streamlines book management, borrowing workflows, fine tracking, and student communication.

---

## 📋 Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Screenshots](#screenshots)
- [Contributing](#contributing)

---

## ✨ Features

### 🔐 Admin Portal
- Secure admin login and session management
- Add, edit, and manage book inventory by department
- View and approve/reject student book issue requests
- Track expired and returned books
- Monitor and manage overdue fines
- View all registered students
- Respond to student feedback/comments

### 🎓 Student Portal
- Student registration and login
- Browse available books by department
- Request book issues
- View personal borrowing history and issue status
- Check outstanding fines
- Update profile and password
- Submit feedback and comments

### 📖 Book Management
- Track book availability, quantity, edition, and department
- Automatic status updates (Available / Issued / Expired / Returned)
- Fine calculation for overdue returns (per day)

---

## 📁 Project Structure

```
Library-Management-System/
│
├── Admin_/                  # Admin panel
│   ├── index.php            # Admin login page
│   ├── a.php                # Admin dashboard
│   ├── books.php            # Manage book inventory
│   ├── add.php              # Add new books
│   ├── edit.php             # Edit book details
│   ├── request.php          # View book issue requests
│   ├── approve.php          # Approve/reject requests
│   ├── expired.php          # Expired/overdue books
│   ├── fine.php             # Fine management
│   ├── student.php          # View registered students
│   ├── issue_info.php       # Detailed issue information
│   ├── feedback.php         # View & respond to feedback
│   ├── connection.php       # Database connection
│   ├── logout.php           # Admin logout
│   ├── navbar.php           # Navigation bar
│   ├── sidenav.php          # Side navigation
│   ├── footer.php           # Footer
│   ├── style.css            # Custom styles
│   ├── bootstrap/           # Bootstrap framework
│   └── images/              # Admin panel images
│
├── Student_/                # Student panel
│   ├── index.php            # Student home page
│   ├── student_login.php    # Student login
│   ├── registration.php     # New student registration
│   ├── books.php            # Browse available books
│   ├── request.php          # Request a book
│   ├── issue_info.php       # View borrowing history
│   ├── expired.php          # View expired issues
│   ├── fine.php             # View outstanding fines
│   ├── profile.php          # Student profile
│   ├── edit.php             # Edit profile
│   ├── update_password.php  # Change password
│   ├── feedback.php         # Submit feedback
│   ├── test.php             # Book search/test
│   ├── connection.php       # Database connection
│   ├── logout.php           # Student logout
│   ├── navbar.php           # Navigation bar
│   ├── footer.php           # Footer
│   ├── style.css            # Custom styles
│   ├── bootstrap/           # Bootstrap framework
│   └── images/              # Student panel images
│
└── library.sql              # MySQL database dump
```

---

## 🗄️ Database Schema

| Table        | Description                                      |
|--------------|--------------------------------------------------|
| `admin`      | Admin credentials and profile information        |
| `student`    | Registered student accounts                      |
| `books`      | Book inventory with department and availability  |
| `issue_book` | Book issue records with dates and return status  |
| `fine`       | Overdue fine records per student per book        |
| `comments`   | Student and admin feedback/comment thread        |

---

## ⚙️ Requirements

- **PHP** 5.3+ (or later)
- **MySQL** 5.5+
- **Apache** web server (XAMPP / WAMP / LAMP recommended)
- A modern web browser

---

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/library-management-system.git
   ```

2. **Move to your server's root directory**
   ```bash
   # For XAMPP
   mv library-management-system/ /xampp/htdocs/

   # For WAMP
   mv library-management-system/ /wamp/www/
   ```

3. **Import the database**
   - Open **phpMyAdmin**
   - Create a new database named `library`
   - Click **Import** and select `library.sql`

4. **Configure the database connection**

   In both `Admin_/connection.php` and `Student_/connection.php`, update credentials as needed:
   ```php
   $conn = mysqli_connect("localhost", "root", "", "library");
   ```

5. **Start your server and open the app**
   ```
   http://localhost/library-management-system/Admin_/index.php   (Admin)
   http://localhost/library-management-system/Student_/index.php (Student)
   ```

---

## 🖥️ Usage

> ⚠️ **Security Notice:** Passwords in the database are currently stored as plain text — consider implementing hashing (e.g., `password_hash()`) before deploying to a production environment.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
