# 🚗 DBMS Car Showroom Management System

A web-based **Car Showroom Management System** built using **PHP, MySQL, HTML, CSS and JavaScript**.
## 📌 Project Overview

The DBMS Car Showroom Management System is a web-based application that allows customers to register, login, browse available cars, view car details and book cars. It also provides functionality for managing customer bookings and showroom inventory.

## ✨ Key Features

### 👤 Customer Module

- User Registration & Login
- Browse Available Cars
- View Car Details
- View Car Specifications
- Book Available Cars
- View Booking Information

### 🔐 Admin Module

- Admin Login
- Manage Car Inventory
- Add New Cars
- View Customer Bookings
- Manage Orders & Bookings

- ## 🛠️ Technologies Used

- 🐘 PHP — Backend Development
- 🗄️ MySQL — Database Management
- 🌐 HTML5 — Website Structure
- 🎨 CSS3 — Styling & Layout
- ⚡ JavaScript — Client-side Functionality
- 🖥️ XAMPP — Local Development Server

- ## 🔄 System Workflow

```mermaid
flowchart TD

    subgraph Customer["👤 Customer Flow"]
        C1([Start])
        C2[Register / Login]
        C3[Browse Available Cars]
        C4[View Car Details]
        C5[Select Car]
        C6[Book Car]
        C7[Booking Stored in Database]
        C8([End])

        C1 --> C2 --> C3 --> C4 --> C5 --> C6 --> C7 --> C8
    end

    subgraph Admin["🛡️ Admin Flow"]
        A1([Admin Login])
        A2[Admin Dashboard]
        A3[Manage Cars]
        A4[Add / Update Cars]
        A5[View Customer Bookings]
        A6[Manage Orders & Bookings]
        A7([End])

        A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7
    end
```

## 📁 Project Structure

```text
DBMS-Car-Showroom/
│
├── images/
│   ├── about.png
│   ├── booking.png
│   ├── home.png
│   ├── login.png
│   └── signup.png
│
├── index.php
├── login.php
├── signup.php
├── about.html
├── contact.html
│
├── Car Brand & Model PHP Files
│   ├── toyota.php
│   ├── audi.php
│   ├── bmw.php
│   └── chevrolet.php
│
├── LICENSE
└── README.md
```
## 📸 Screenshots

### 🏠 Home Page
![Home Page](home.png)

### 👤 User Registration
![Signup Page](signup.png)

### 🔐 User Login
![Login Page](login.png)

### ℹ️ About Us
![About Page](about.png)

### 🚗 Car Booking
![Booking Page](booking.png)

