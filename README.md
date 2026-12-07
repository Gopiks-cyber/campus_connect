# Campus Connect 🎓

### A Unified Digital Campus Utility Platform

Campus Connect is a web-based college utility application designed to bring essential campus services into a single, authenticated platform.

It provides students with a centralized place to report lost and found items, request and donate blood, access campus announcements, participate in cultural events, and buy or sell items within their college community.

Instead of depending on scattered WhatsApp groups, physical notice boards, and word-of-mouth communication, Campus Connect makes campus interactions more organized, accessible, and manageable.

**MCA Mini Project**  
**Project Guide:** Dr. Pramod K

---

## 📌 Table of Contents

- [Problem Statement](#-problem-statement)
- [Our Solution](#-our-solution)
- [Key Features](#-key-features)
- [Application Modules](#-application-modules)
- [Technology Stack](#-technology-stack)
- [Application Architecture](#-application-architecture)
- [Database Design](#-database-design)
- [Security Features](#-security-features)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Configuration](#-environment-configuration)
- [Future Enhancements](#-future-enhancements)
- [Team](#-team)

---

## 🚩 Problem Statement

College communities often rely on disconnected communication channels to manage everyday activities.

| Campus Need | Existing Challenge |
|---|---|
| Lost & Found | Important messages get buried in WhatsApp groups |
| Blood Requests | No centralized tracking of requests and donors |
| Announcements | Information is scattered across notice boards and messages |
| Cultural Events | Event information is often shared informally |
| Buying & Selling | No dedicated platform for student transactions |
| Administration | Limited visibility into student activities and requirements |

These fragmented communication methods make it difficult for students to access important information efficiently.

## 💡 Our Solution

Campus Connect brings these essential services together in one web application.

Students can register and log in using their Roll ID, access different campus utility modules, and interact with other students through a centralized platform.

Administrators have a dedicated dashboard to manage users, monitor platform activity, and oversee campus content.

The application uses role-based access control to distinguish between student and administrator functionalities.

## ✨ Key Features

### 1. Authentication & User Management
- Student registration and login using Roll ID.
- Secure password hashing using bcrypt.
- Session-based authentication.
- Role-based access for students and administrators.

### 2. Lost & Found
- Report lost or found belongings.
- Provide item descriptions, locations, and dates.
- Upload optional item photographs.
- Allow users to post as the finder or requester.

### 3. Blood Centre
- Create blood requests with blood group, required units, hospital, and urgency.
- Allow students to respond as potential donors.
- Enable requesters to view donor responses.
- Centralize campus blood donation requests.

### 4. Campus Feed
- Centralized announcement and event feed.
- Admin-published campus announcements.
- Cultural event updates.
- Optional images and event dates.

### 5. Student Marketplace
- List products for sale or exchange.
- Specify price, category, and item condition.
- Upload product photographs.
- Provide a dedicated space for student-to-student listings.

### 6. Admin Dashboard
- View platform-wide statistics.
- Manage registered users.
- Delete user accounts.
- Monitor and oversee platform content.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| SQLite | Relational database |
| Jinja2 | Server-side HTML templating |
| bcrypt | Password hashing |
| HTML5 | Application structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Client-side interactivity |

## 🏗️ Application Architecture

Campus Connect follows a modular Flask architecture using Blueprints to separate application functionalities.

**Application flow:**

1. A user accesses the web application through the browser.
2. Flask receives and processes incoming requests.
3. Authentication and role-based access checks determine permissions.
4. The appropriate Blueprint handles the requested functionality.
5. The application interacts with the SQLite database.
6. Jinja2 renders the resulting data into HTML templates.
7. The response is returned to the user's browser.

## 🗄️ Database Design

The application uses SQLite as its relational database.

The database is automatically created when the application is initialized.

**Main database tables:**

| Table | Purpose |
|---|---|
| `users` | Stores registered user information and roles |
| `lost_found` | Stores lost and found item reports |
| `blood_requests` | Stores blood donation requests |
| `donors` | Stores donor responses |
| `campus_feed` | Stores announcements and event updates |
| `marketplace` | Stores student marketplace listings |

## 🔐 Security Features

Security is considered throughout the application's implementation.

- **Password Protection:** bcrypt password hashing prevents storing passwords in plain text.
- **Session Management:** Session-based authentication manages logged-in users.
- **Role-Based Authorization:** Routes verify user roles before providing access to restricted functionality.
- **SQL Injection Prevention:** Parameterized SQL queries are used for database operations.
- **File Upload Validation:** Uploads are restricted to supported image formats.
- **Filename Sanitization:** Werkzeug's `secure_filename` helps sanitize uploaded filenames.
- **Upload Size Restriction:** Maximum upload size is limited to 16 MB.

## 📂 Project Structure

```text
campus_connect/
│
├── app.py
├── config.py
├── database.py
├── requirements.txt
│
├── routes/
│   ├── __init__.py
│   ├── auth.py
│   ├── lost_found.py
│   ├── blood_centre.py
│   ├── campus_feed.py
│   ├── marketplace.py
│   └── admin.py
│
├── templates/
│   ├── auth/
│   ├── admin/
│   ├── lost_found/
│   ├── blood_centre/
│   ├── campus_feed/
│   └── marketplace/
│
└── static/
    ├── css/
    ├── js/
    └── uploads/
```

## 🚀 Getting Started

Follow these instructions to run Campus Connect locally.

### Prerequisites

- Python 3.10 or later
- pip (Python package manager)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Gopiks-cy/campus_connect.git
```

### 2. Navigate to the project directory

```bash
cd campus_connect
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```powershell
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
python app.py
```

### 7. Access the application

Open your browser and visit:

```text
http://127.0.0.1:5000
```

Register a student account and log in to explore the platform.

## ⚙️ Environment Configuration

The application supports the following environment variables:

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Flask session signing key |
| `ADMIN_SECRET_KEY` | Secret key required for administrator registration |

For security, use environment variables instead of committing sensitive configuration values to the repository.

## 🔮 Future Enhancements

Potential improvements include:

- Email or push notifications for urgent blood requests.
- Search and filtering across application modules.
- CSRF protection and form rate limiting.
- Production deployment using Gunicorn or Waitress.
- Additional reporting and analytics for administrators.

## 👥 Team

*Campus Connect – Connecting Students, Simplifying Campus Life.*