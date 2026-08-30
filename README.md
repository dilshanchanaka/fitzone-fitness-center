# FitZone Fitness Center 🏋️‍♂️

A full-stack web application for a fitness center, built with **PHP and MySQL**. FitZone streamlines membership registration, class scheduling, and payments for members, while giving administrators a full dashboard to manage packages, bookings, and content.

> Year 2, Semester 1 — Web Application Development (CSE5009) — HD in Computing & Software Engineering, ICBT Campus (Cardiff Metropolitan University)

---

## 📖 Overview

FitZone was designed to solve a common problem for small fitness centers: manual, paper-based membership and booking management. The platform gives members a self-service portal for registration, payments, and scheduling, while admins get a centralized dashboard for overseeing packages, bookings, and the public-facing website content — all backed by a relational MySQL database.

The project began with competitor research and UX planning (site map, wireframes) before implementation, and the resulting application covers the full member and admin lifecycle.

---

## ✨ Features

### Public Site
- Home, About, Services, Membership, Gallery, and Blog pages
- Contact form with email notifications
- Member registration and login

### Member Portal
- Personal dashboard for tracking membership status
- Payment management (partial and full payments)
- Class schedule viewing

### Admin Panel
- Membership package and category management
- Booking management (new, partial-payment, and full-payment bookings)
- Blog post and content management
- Booking and registration reports
- User/trainer management

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP |
| Database | MySQL |
| Frontend | HTML5, CSS3, JavaScript |
| Email | PHPMailer (SMTP) |
| UI Libraries | Bootstrap, DataTables, Chart.js, jQuery |

---

## 📂 Project Structure

```
gym/
├── admin/              # Admin panel (packages, bookings, reports, blog)
│   ├── include/        # Shared config, header, footer, sidebar
│   ├── css/ js/         # Admin panel assets
│   └── *.php
├── login1/              # Admin authentication & dashboard
├── members/             # Member-facing portal (payments, schedule)
├── database/            # SQL schema (fitness_center.sql, gymdb.sql)
├── images/               # Site imagery
├── blogposts/            # Blog content assets
├── index.html            # Public homepage
├── membership.html       # Membership plans page
├── services.html          # Services page
├── contact.html / contact_process.php   # Contact form + handler
├── signup.php / login.php               # Member auth
├── process_registration.php             # Registration handler
└── send_email.php        # PHPMailer email handler
```

---

## ⚙️ Setup & Installation

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) (or any Apache + PHP + MySQL stack)
- A web browser

### Steps

1. **Clone the repository** into your XAMPP `htdocs` folder:
   ```bash
   cd C:\xampp\htdocs
   git clone https://github.com/dilshanchanaka/fitzone-fitness-center.git gym
   ```

2. **Start Apache and MySQL** from the XAMPP Control Panel.

3. **Create the database:**
   - Open [phpMyAdmin](http://localhost/phpmyadmin)
   - Create a new database (e.g. `gymdb`)
   - Import the schema from `database/gymdb.sql` (and/or `database/fitness_center.sql`)

4. **Configure the database connection:**
   - Open `admin/include/config.php`
   - Update the constants to match your local setup:
     ```php
     define('DB_HOST', 'localhost');
     define('DB_USER', 'root');
     define('DB_PASS', '');
     define('DB_NAME', 'gymdb');
     ```

5. **Configure email sending (optional):**
   - Open `send_email.php`
   - Replace the placeholder SMTP host, username, and password with your own mail credentials to enable registration/contact form emails

6. **Run the app:**
   - Visit `http://localhost/gym/` in your browser

---

## 🔒 Security Note

This is an academic project. Before deploying it anywhere beyond local development:
- Move database and SMTP credentials into environment variables rather than hardcoding them
- Add proper input validation/sanitization throughout
- Enforce HTTPS and secure session handling

---

## 📌 Status

This project was built as a Year 2, Semester 1 assignment for the Web Application Development (CSE5009) module and is not actively maintained for production use.

---

## 👤 Author

**H.M. Chanaka Dilshan Jayarathna**
HD in Computing & Software Engineering, ICBT Campus (Cardiff Metropolitan University)
