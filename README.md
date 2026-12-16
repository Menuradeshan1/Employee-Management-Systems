# Employee Management System

A Windows desktop application for managing employee records, built as a group project at the University of Vavuniya.

## Features

- **Login screen** to enter the application
- **Dashboard** with navigation to every module
- **Employees**: add, view, update and delete employee records (with checks for empty fields, e-mail and phone number)
- **Departments**: add, edit, delete and view departments
- **Attendance**: record and view employee attendance
- **Salary**: record and view salary details
- **Reports** and an **About** page

## Screenshots

| Login | Dashboard |
|---|---|
| ![Login](docs/screenshots/login.png) | ![Dashboard](docs/screenshots/dashboard.png) |

| Add employee | Department |
|---|---|
| ![Add employee](docs/screenshots/add-employee.png) | ![Department](docs/screenshots/department.png) |

| Attendance |
|---|
| ![Attendance](docs/screenshots/attendance.png) |

## Tech stack

- C# on .NET Framework 4.8
- Windows Forms
- ADO.NET with SQL Server LocalDB (`Departmentdb.mdf`)
- Visual Studio

## How to run

1. Install Visual Studio with the **.NET desktop development** workload (this includes SQL Server LocalDB).
2. Open `forms/forms.slnx` (or `forms/forms.csproj`).
3. Open `forms/App.config` and change the `AttachDbFilename` path in the connection string so it points to `Departmentdb.mdf` on your computer.
4. Build and run (F5).

## Team

- Shashidu Chanuka
- Himash Anjana
- Hansaka Shashintha
- Pulasthi Mihiran
- Menura Deshan

## Possible improvements

- Use parameterised SQL queries everywhere
- Replace the fixed login with accounts stored in the database
- Use a relative database path so no setup is needed
