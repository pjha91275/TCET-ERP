# 🏫 TCET ERP — College Management System

A highly polished, responsive, and role-based College Enterprise Resource Planning (ERP) platform designed for Thakur College of Engineering & Technology (TCET). Built using a modern stack featuring **Flask** for the backend, **Supabase** for database operations and user management, and a premium **Dark Glassmorphism UI** styled with pure CSS. 

> 👥 **Team Project**
> This project was developed as a collaborative team effort by **Prince Jha** & **Sachin Jha**.

---

## 📸 User Interface & Styling 

The platform is designed with a premium, state-of-the-art **Dark Glassmorphism** design language.
- **Theme:** Translucent panels (`backdrop-filter: blur()`), vibrant neon glowing orbs in the background, and smooth hover animations.
- **Typography:** Display titles in **Syne** (for modern, bold accents) and body copy in **DM Sans** (for clean legibility).
- **Color Scheme:** Rich dark foundation (`#090d16` / `#0f172a`) paired with functional accent glows (Teal, Amber, Rose, Emerald Green, and Electric Blue).
- **Responsiveness:** Fluid sidebar navigation that collapses cleanly on mobile viewports.

---

## 🛠️ Tech Stack & Architecture

```mermaid
graph TD
    Client[Web Browser - HTML5/CSS3/Vanilla JS] <-->|Fetch API / JSON| Flask[Flask Backend - Python]
    Flask <-->|Supabase Client SDK| DB[(Supabase Database - PostgreSQL)]
    Env[Environment Config - .env] --> Flask
```

### Backend
- **Flask (v3.0.3):** Handles server routing, serving templates, API endpoint handling, and logic processing.
- **Supabase Python Client (v2.4.5):** Performs secure database queries and transactions.
- **Python Dotenv (v1.0.1):** Loads API credentials safely from local configuration.
- **Gunicorn:** Ready for deployment as a WSGI server.

### Frontend
- **HTML5:** Semantic architecture featuring interactive panels for dashboards.
- **CSS3:** Heavy customization using glassmorphic card grids, custom SVG circular progress rings, flexible grid/flexbox positioning, and micro-interactions.
- **Vanilla JavaScript:** Single Page Application (SPA) client-side routing, dynamically updates components without page reloads, processes REST API JSON responses, implements search and client filters.

---

## 📁 Project Structure

```
tcet-erp/
├── app.py                 # Flask backend server containing API endpoints
├── schema.sql             # PostgreSQL schemas & baseline mock data insertion
├── requirements.txt       # Python libraries & dependencies
├── .env.example           # Reference for configuring local environment variables
├── README.md              # Project documentation
├── templates/
│   └── index.html         # SPA view architecture containing login & dashboards
└── static/
    ├── style.css          # Core styles, keyframe animations, glassmorphism design tokens
    └── script.js          # Client-side SPA routing, interactive logic, API integration
```

---

## 🔐 Demo Credentials

Quick login credentials are pre-configured on the login screen for testing roles:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Student** | `student@tcet.ac.in` | `123456` |
| **Teacher** | `teacher@tcet.ac.in` | `123456` |
| **Admin** | `admin@tcet.ac.in` | `123456` |

---

## 🎨 Role-Specific Features

### 1. Student Dashboard
- **Overview Stat Cards:** High-impact metrics showing attendance rate, current CGPA, enrolled subjects count, and active assignment tasks. Includes custom animated SVG rings indicating grade percentages.
- **Subject Scores Chart:** Horizontal animated progress-bar chart mapping scores across subjects.
- **Grades & Marks Report:** Interactive grade sheet mapping out UT1, UT2, Mid-Sem, End-Sem, total marks, and letter grades.
- **Timetable:** Structured, color-coded weekly schedule mapping subjects and designated professors.
- **Notice Board:** Real-time categorized scroll feed displaying institutional updates tagged with priorities like `Urgent`, `Important`, `General`, and `Event`.
- **Attendance shortfalls:** Visual flags highlight any subject falling below the mandatory 75% attendance threshold.

### 2. Teacher Dashboard
- **Class Schedules:** Live timetable displaying current ongoing classes vs. upcoming lectures for the day.
- **Attendance Marker:** Real-time student roster listing names and roll numbers. Teachers can mark students present/absent with toggle switches or use the **Mark All Present** option.
- **Marks Entry:** Integrated input sheet to record UT1/UT2/Mid-Sem/End-Sem scores for students.
- **Notice Publisher:** Dedicated dashboard input form to write and post new announcements directly onto the Student Notice Board.

### 3. Admin Dashboard
- **Analytics & Statistics:** Track global college health indicators, including overall student counts, active staff members, total active courses, and average campus-wide GPA.
- **Department Distribution Chart:** Clean, visual gauges mapping out student populations across branches (Computer Engineering, IT, Electronics, Mechanical, Civil).
- **System Activity Feed:** Audit trail tracking admin operations (e.g. mark entry, attendance records, notices, new student registrations).
- **Faculty Management:** Complete faculty logs. Allows registering new teachers by inputting Name, Emp ID, Department, Designation, Email, and subjects taught.
- **Student Management:** Central registry database showing all students. Admins can register new students and instantly query specific names using the live client-side search bar.

---

## 🗄️ Database Schema (`schema.sql`)

The database is built on **PostgreSQL** hosted via **Supabase**. The core tables consist of:

1. **`users`**: Manages system authentication.
   - `id` (Serial, PK), `email` (Unique), `password`, `role`, `name`, `info`.
2. **`students`**: Stores demographics and aggregate attendance records.
   - `id` (Serial, PK), `name`, `roll` (Unique), `dept`, `year`, `email` (Unique), `attendance` (Int).
3. **`teachers`**: Stores active faculty registry.
   - `id` (Serial, PK), `name`, `empid` (Unique), `dept`, `desig`, `subjects`, `email` (Unique).
4. **`marks`**: Keeps academic records of examinations.
   - `id` (Serial, PK), `roll_no`, `subject`, `code`, `ut1`, `ut2`, `mid_sem`, `end_sem`, `total`, `grade`.
5. **`attendance_records`**: Records daily roll calls.
   - `id` (Serial, PK), `class_name`, `subject`, `date`, `student_roll`, `status`.
6. **`notices`**: Holds institutional posts.
   - `id` (Serial, PK), `title`, `category`, `message`, `posted_by`, `created_at`.

---

## 🌐 API Reference (Flask Endpoints)

| HTTP Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/` | Serves the single-page application dashboard (`index.html`). |
| **POST** | `/login` | Authenticates users against the DB and returns role-based info. |
| **GET** | `/students` | Retrieves list of all registered students. |
| **GET** | `/teachers` | Retrieves list of all registered faculty. |
| **GET** | `/marks` | Queries exam marks for a specific student (`roll_no` parameter). |
| **POST** | `/attendance` | Saves a batch of daily attendance records for a class. |
| **GET** | `/notices` | Fetches institutional notice boards sorted chronologically. |
| **POST** | `/notices` | Creates and inserts a new notice. |
| **POST** | `/add_student` | Registers a new student and generates matching credentials in `users`. |
| **POST** | `/add_teacher` | Registers a new teacher and generates matching credentials in `users`. |
| **POST** | `/add_marks` | Enters a batch of test grades for students. |
| **GET** | `/dashboard_data` | Aggregates role-specific metrics for Students, Teachers, or Admins. |

---

## 🚀 Setup & Installation Instructions

### 📋 Prerequisites
- **Python 3.8+** installed on your system.
- A **Supabase** account with a clean project setup.

### 1. Database Setup
1. Log in to your [Supabase Dashboard](https://supabase.com/).
2. Open the **SQL Editor** in your Supabase project.
3. Copy the contents of [schema.sql](schema.sql) and execute it. This will create all required tables and populate them with baseline mock data.

### 2. Environment Configuration
Create a `.env` file in the root folder of the project, using [.env.example](.env.example) as a template:
```env
SUPABASE_URL="https://your-project-id.supabase.co"
SUPABASE_KEY="your-supabase-service-role-or-anon-key"
```

### 3. Local Installation
1. Clone the repository and navigate into the root directory.
2. Create a Python virtual environment:
   ```bash
   python -m venv venv
   ```
3. Activate the virtual environment:
   - **Windows:**
     ```bash
     venv\Scripts\activate
     ```
   - **macOS/Linux:**
     ```bash
     source venv/bin/activate
     ```
4. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### 4. Running the Application
Start the Flask local development server:
```bash
python app.py
```
Open your web browser and navigate to:
```
http://localhost:5000
```

---

## 📜 License

This project is open-source and available under the MIT License.