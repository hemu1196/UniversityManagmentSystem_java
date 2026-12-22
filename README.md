# Academic Nexus — University Management System (Java CLI)

A menu-driven Java console application demonstrating layered Object-Oriented Programming (OOP) architecture across Administrator, Faculty, and Student portals.

**Links:** [Source Code](https://github.com/hemu1196/UniversityManagmentSystem_java)

---

## Overview

Academic Nexus models core university workflows in pure Core Java with ANSI-styled CLI tables and input validation. Data is stored in memory using Singleton repositories pre-loaded with sample records, keeping the focus on clean separation of concerns between domain models, repositories, services, and console views.

## Features by Role

- **Administrator:** Manage departments and HoDs, create/list courses with capacity and faculty assignment, view student/faculty rosters, and inspect summary statistics (enrollments, class caps, average GPA).
- **Faculty:** View assigned teaching schedule and rosters, submit/update letter grades, and log attendance percentages with threshold markers.
- **Student:** View enrolled courses/grades/attendance, compute GPA from credits and grade weights, enroll/drop courses within seat capacity, and review/simulate tuition fee payments.

## Architecture

| Package | Responsibility |
|---|---|
| `com.university.model` | Domain objects (`User`, `Student`, `Professor`, `Course`, `Department`) |
| `com.university.repository` | Singleton in-memory stores with pre-seeded sample data |
| `com.university.service` | Validation, business rules, grading, GPA, and login checks |
| `com.university.ui` | Role-based console menus and formatted views |
| `com.university.util` | Unicode box tables, ANSI styling, and input helpers |

## Getting Started

### Prerequisites
- JDK 8 or higher

### Compile & Run
```bash
git clone https://github.com/hemu1196/UniversityManagmentSystem_java.git
cd UniversityManagmentSystem_java
mkdir -p bin
javac -d bin $(find src -name "*.java")
java -cp bin com.university.Main
```
**Verified audit check (Dec 22, 2026):** `javac` compiled all source files cleanly on OpenJDK 25 (0 errors).

### Pre-Seeded Demo Accounts (Local Academic Use)
| Role | Username | Password |
|---|---|---|
| Administrator | `admin` | `admin123` |
| Faculty | `turing` | `prof123` |
| Student | `hema` | `student123` |

## Known Limitations

- In-memory storage resets every time the application exits (no database or file persistence).
- No automated JUnit tests or Maven/Gradle build file are currently included.
- Repository name contains the original spelling `Managment` to preserve existing links.

## Author

**Hemachandra Pinjala** ([@hemu1196](https://github.com/hemu1196))

## License

No license file is currently included in this repository. All rights remain reserved by the author unless a license is explicitly added.
