# Student Management System

## Project Overview

The Student Management System is a Python-based desktop application developed to manage student information and academic records.

The application provides separate interfaces for students and teachers, with database connectivity for managing and accessing academic information.

## Key Features

- User login and registration
- Separate student and teacher interfaces
- Student information management
- Add, update, delete and search student records
- Student academic information management
- Academic results and CGPA-related information retrieval
- Export student records to CSV
- MySQL database connectivity
- Graphical user interface

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Tkinter | Graphical user interface |
| MySQL | Database management |
| PyMySQL | Database connectivity |
| MySQL Connector | MySQL integration |
| Pandas | Data handling and export |
| FPDF | PDF generation |
| Tkcalendar | Calendar interface |
| Pillow | Image processing |

## Project Structure

```text
student-management-system/
│
├── login.py
├── Student.py
├── Teacher.py
│
├── bg.jpg
├── bg1.jpg
├── logo.png
├── password.png
├── student.png
├── student1.png
├── user.png
│
├── requirements.txt
├── .gitignore
├── .env.example
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/student-management-system.git
```

### 2. Navigate to the Project Folder

```bash
cd student-management-system
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

Windows:

```bash
.venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure the Database

- Install and configure MySQL.
- Create the required SMS database.
- Set up the database tables according to the application's SQL queries.
- Configure database credentials using environment variables.

### 7. Run the Application

```bash
python login.py
```

**Note:** A database schema export and setup instructions should be added before the project can be reproduced from a fresh installation.

## Project Type

Academic Project

## Author

Md Hasan

GitHub: https://github.com/mustaqirhasan-netizen