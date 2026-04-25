# 🎓 University Student Registration & Results Management System

> **Database Design + Exploratory Data Analysis | Data Mining Course Project**

---

## 📋 Project Overview

A full-stack academic database system built on **SQL Server 2019**, covering student registration, course enrollment, grading, and attendance tracking — paired with a comprehensive **Exploratory Data Analysis (EDA)** on real university data.

**Key Stats from the Dataset:**
| Metric | Value |
|---|---|
| Students | 800 |
| Enrollments | 2,492 |
| Grade Records | 1,639 |
| Instructors | 30 |
| Mean Total Score | 71.2 |
| Mean GPA | 2.16 |
| Mean Attendance | 71.7% |
| Pass Rate | 41.5% |

---

## 🗂️ Repository Structure

```
university-db-project/
│
├── sql/
│   ├── university_data_base.sql   # Full schema (11 tables, constraints, indexes)
│   ├── Insert_Data.sql            # Seed data for all tables
│   ├── Quary.sql                  # 10 analytical SQL queries + views
│   └── CRUD.sql                   # Create, Read, Update, Delete operations
│
├── notebooks/
│   └── university_eda_notebook.ipynb  # Full EDA (20 requirements + 3 deep-dives)
│
├── data/
│   ├── university_data.xlsx       # Dataset export
│   └── ORANGE_DATA_PROJECT.ows    # Orange Data Mining workflow
│
└── reports/
    ├── DATA_MINING_FINAL_REPORT.pdf  # Full EDA report (42 pages)
    ├── ER-Digram__Report.pdf         # ER diagram documentation
    └── ER_diagram.xml                # draw.io ER diagram source file
```

---

## 🏗️ Database Schema

The system consists of **11 relational tables**:

```
Departments → Programs → Students
                      ↓
Courses → Sections → Enrollments → Grades
Semesters ↗              ↓
Instructors ↗         Attendance
CoursePrerequisites (self-ref on Courses)
```

**Key design decisions:**
- `AttendancePercentage` is a **PERSISTED computed column** (never manually entered)
- `UQ_StudentSection` prevents double-enrollment
- Soft-delete pattern for withdrawals before hard deletes
- IDENTITY strategies: Students start at 1000, Enrollments at 5000, Sections at 300

---

## 📊 EDA Highlights

### Top Findings

1. **Attendance ≠ Performance** — Correlation between attendance rate and total score is r = 0.000 (p = 0.996). Students with <60% attendance score nearly identically to those above 90%.

2. **Instructor Rank Paradox** — Lecturers produce higher average student scores (73.2) than Professors (69.6), explained entirely by course-level assignment (senior faculty teach harder 400-level courses).

3. **At-Risk Distribution** — 62.4% of students fall in Medium/High/Critical risk tiers. 107 students require immediate advising intervention.

4. **Assessment Consistency** — All score types center in the 69–73 range with similar distributions, confirming grading coherence across departments.

5. **Structural Attendance Problem** — Mean attendance has never exceeded 75% in any of the 6 observed semesters (2022–2024).

---

## ⚙️ How to Run

### Database Setup (SQL Server)
```sql
-- 1. Create the schema
-- Run: sql/university_data_base.sql

-- 2. Insert seed data
-- Run: sql/Insert_Data.sql

-- 3. Run analytical queries
-- Run: sql/Quary.sql

-- 4. Test CRUD operations
-- Run: sql/CRUD.sql
```

### EDA Notebook (Python)
```bash
pip install pandas numpy matplotlib seaborn scipy openpyxl
jupyter notebook notebooks/university_eda_notebook.ipynb
```

---

## 👥 Team

| Name |
|------|
| Eslam Tag Elser |
| Ahmed Shehta |
| Mohamed Hassan |
| Ahmed Ibrahim |
| Osama Mohamed |

**Supervised by:** Dr. Mohamed Sobhy

---

## 🛠️ Technologies Used

![SQL Server](https://img.shields.io/badge/SQL%20Server-2019-CC2927?logo=microsoft-sql-server)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)
![Orange](https://img.shields.io/badge/Orange-Data%20Mining-FA7D00)
