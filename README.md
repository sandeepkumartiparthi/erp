# University ERP Grid Core

University ERP Grid Core is a secure, multi-tier Enterprise Resource Planning (ERP) web application tailored for engineering college branch and roster management. Designed on top of Django 6.x, the system enforces strict security clearance boundaries across four distinct user roles: System Administrators, Heads of Departments (HODs), Instructors (Teachers), and Learners (Students).

---

## Key Features by Role

### 1. 🛡️ System Administrator
* **Secure Portal Gateway**: Dedicated entrypoint for system-wide supervisors (Django superusers).
* **HOD Management**: Provision and manage Head of Department (HOD) accounts and profiles.
* **Audit Trails & Security Logs**: Comprehensive, real-time audit log tracking system-wide mutations and actions.

### 2. 🎓 Head of Department (HOD)
* **Branch-Level Isolation**: View and manage instructors (Teachers) and learners (Students) strictly limited to their own department (e.g., CSE, ECE, EEE, MECH, CIVIL).
* **Dynamic Analytics Dashboard**:
  - Department average CGPA performance display.
  - Attendance distribution visualizer (Defaulters under 75%, Passing 75-85%, and Elite 85-100%).
* **Faculty Provisioning**: Onboard new branch instructors and manage their detailed profiles.
* **Audit Tracking**: Review department-specific action history logs.

### 3. 👩‍🏫 Instructor (Teacher)
* **Student Directory**: Access a roster of students enrolled in the instructor's department.
* **Dynamic Grading Control**: Update student performance metrics including Mid-1, Mid-2, and Semester-End (External) marks.
* **Bulk Attendance Processing**: Mark daily attendance records synchronously using a batch status selection matrix.
* **Student Onboarding**: Direct pipeline to onboard new student profiles within their branch.
* **Academic Analytics**: View grade distribution summaries (`F`, `B`, and `A` grade thresholds).

### 4. 👨‍🎓 Learner (Student)
* **Performance Scorecard**: Individual student dashboard containing:
  - SGPA (Semester Grade Point Average) calculator for current semester.
  - Historical grades query grouped by semester tabs.
  - Normalization metric charts (comparing Internal Marks %, External Marks %, and Daily Attendance %).
* **Personal Profile Details**: Access registration numbers, branch affiliation, current semester, contact information, and admission category.

---

## Academic Automation & Logic Rules

The system embeds several predefined academic computation rules inside the Django Model layer (`save()` overrides):

### 1. Weighted Internal Marks (Out of 30)
Instead of standard averages, internal marks are calculated using a **best-effort 80/20 split** between the two mid-semester examinations:
\[\text{Internal Marks} = (\text{Best Mid Score} \times 0.8) + (\text{Worst Mid Score} \times 0.2)\]
*Maximum allowable score: 30.0 marks.*

### 2. Attendance Percentage Engine
Attendance is computed dynamically from daily status logs:
* **Full Present (Both Sessions)**: 1.0 day weight.
* **Half Day (One Session)**: 0.5 day weight.
* **Absent (No Sessions)**: 0.0 day weight.

The percentage is calculated as:
\[\text{Attendance \%} = \left(\frac{\text{Days Present}}{\text{Total Days Conducted}}\right) \times 100\]

### 3. SGPA Calculation Matrix
Semester Grade Point Average (SGPA) is calculated using credit-weighted point associations:
* **Grade Point Chart**:
  - `S` (Outstanding): 10 points
  - `A` (Excellent): 9 points
  - `B` (Very Good): 8 points
  - `C` (Good): 7 points
  - `D` (Fair): 6 points
  - `E` (Pass): 5 points
  - `F` (Fail): 0 points
* **Calculation**:
  \[\text{SGPA} = \frac{\sum (\text{Grade Points} \times \text{Course Credits})}{\text{Total Registered Course Credits}}\]

### 4. Lateral Entry Semester Fallback
To prevent data entry discrepancies, any student created under the **Lateral Entry** admission type (Direct Entry into the 2nd Year / 3rd Semester) is automatically forced to start at semester **2-1** as the minimum boundary, overriding any accidental `1-1` or `1-2` selections.

---

## Technical Stack & Database Schema

* **Backend Framework**: Django 6.0.5 (Python 3.13)
* **Database**: SQLite3 (Local file-based system)
* **Frontend Design**: Modern Glassmorphism layout styling using raw CSS variables, responsive HTML5, and Chart.js for data visualization.

### Relational Models
1. **`HODProfile`**: Maps to standard Django `User` and stores name, department, and phone details.
2. **`TeacherProfile`**: Links to `User`, tracks salary, subject specialization, experience, and branch department.
3. **`StudentProfile`**: Links to `User`, contains grading fields (Mid1, Mid2, External, CGPA), admission type, and current semester.
4. **`DailyAttendanceLog`**: Tracks attendance dates and status flags (`FULL`, `HALF`, `ABSENT`), linked to a student and recorder (teacher).
5. **`StudentSubjectGrade`**: Stores semester-wise academic grades (`S`, `A`, `B` etc.) and credits for specific courses.
6. **`HistoryLog`**: Stores transaction audits including modifiers, role types, action descriptions, timestamps, and old/new state comparisons.

---

## Folder Structure

```text
myproject/
│
├── db.sqlite3                  # Local SQLite Database
├── manage.py                   # Django Management CLI
├── README.md                   # Project Documentation
│
├── myproject/                  # Core Project Configuration
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py             # App Configuration & Settings
│   ├── urls.py                 # Core Project Routing Gateway
│   └── wsgi.py
│
└── erp/                        # Main ERP Application
    ├── __init__.py
    ├── admin.py                # Django Admin Register Hooks
    ├── apps.py
    ├── forms.py                # Validation Rules & Form Layout Styling
    ├── models.py               # Academic Database Models & Calculations
    ├── pagination.py           # Custom Page Paginator Utility
    ├── urls.py                 # App specific routes
    ├── views.py                # Dashboard Handlers & Controllers
    │
    ├── static/                 # Static Styles & Scripting Assets
    │
    └── templates/erp/          # Glassmorphism HTML templates
        ├── base.py
        ├── base_hod.html
        ├── base_student.html
        ├── base_teacher.html
        ├── index.html          # Gateway portal entry point
        ├── login.html
        ├── student_dashboard.html
        ├── teacher_dashboard.html
        └── ...
```

---

## Installation & Local Setup

### 1. Prerequisites
Ensure you have **Python 3.10+** and **Git** installed on your local machine.

### 2. Clone the Repository
```bash
git clone https://github.com/sandeepkumartiparthi/erp.git
cd erp
```

### 3. Set Up Virtual Environment
Create and activate a Python virtual environment:
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 4. Install Dependencies
Install Django and database adapters:
```bash
pip install django
```

### 5. Apply Migrations
Set up database tables:
```bash
python manage.py migrate
```

### 6. Create Superuser (System Admin)
Create the master supervisor account:
```bash
python manage.py createsuperuser
```
Follow the interactive prompts to define the admin username, email, and password.

### 7. Run the Development Server
Start the local server:
```bash
python manage.py runserver
```
Navigate to `http://127.0.0.1:8000/` in your web browser to enter the Portal.
