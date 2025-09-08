Laboratory Management System
📌 Overview

The Laboratory Management System is a PHP and MySQL-based web application designed to manage laboratory tasks, users, departments, holidays, and leave requests. It provides role-based access for Admins and Users, making it suitable for managing day-to-day laboratory operations effectively.

✨ Features

User Authentication – Secure login/logout for admins and users

Task Management – Add, assign, and track laboratory tasks

Leave Management – Apply for and manage staff leave requests

Holiday Management – Add and view official holidays

Department Management – Organize staff by departments

User Management – Admin can add, update, and manage users

Reports & Records – View history of tasks, leaves, and lab activities

🛠️ Tech Stack

Frontend: HTML, CSS

Backend: PHP

Database: MySQL

Other: JavaScript, AJAX

📂 Project Structure
laboratory-management-system/
├── index.php                # User login page
├── user_login.php           # User dashboard
├── logout.php               # Logout functionality
├── admin/                   # Admin panel
│   ├── add_task.php         # Add new laboratory task
│   ├── task_list.php        # Task listing
│   ├── add_user.php         # Add new user
│   ├── add_department.php   # Department management
│   ├── holiday.php          # Holiday management
│   ├── leave-management.php # Leave requests
│   ├── profile.php          # Admin profile settings
│   └── ...                  # Other admin modules

🚀 How to Run

Clone the repository:

git clone https://github.com/your-username/laboratory-management-system.git
cd laboratory-management-system


Import the provided database.sql file into MySQL.

Update database credentials in config.php (or equivalent file).

Run the project using a local server (e.g., XAMPP, WAMP).

Access the system in your browser:

http://localhost/laboratory-management-system

👥 User Roles

Admin: Manage tasks, staff, departments, holidays, and leave requests

User: Login, view tasks, apply for leave, and track progress

🎯 Purpose

This project was created as part of a college assignment to demonstrate knowledge in web application development using PHP and MySQL. It provides a real-world example of how laboratories can efficiently manage their operations, staff activities, and schedules.
