# Hospital / Clinic Management System

## Overview

A MySQL-based database project designed to manage basic hospital and clinic operations. The project stores information about patients, doctors, appointments, treatments, and payments using relational tables and foreign key relationships.

## Technologies Used

- MySQL
- SQL
- MySQL Workbench

## Database Structure

The project contains the following tables:

| Table | Purpose |
|---|---|
| `patients` | Stores patient information |
| `doctors` | Stores doctor details |
| `appointments` | Manages patient appointments with doctors |
| `treatments` | Stores treatment and diagnosis information |
| `payments` | Records treatment payments and payment modes |

## Database Relationships

- Patients can have multiple appointments.
- Doctors can have multiple appointments.
- Appointments are connected to treatments.
- Treatments are connected to payment records.

Foreign keys are used to connect related records across tables.

## SQL Features Used

- Database design
- Table creation
- Primary keys and foreign keys
- Constraints
- Joins
- Data insertion
- Views
- Aggregate queries
- Data analysis and reporting

## Reporting

The project includes a `hospital_report` view that combines information from patients, doctors, appointments, treatments, and payments.

It provides information such as:

- Patient name
- Doctor name
- Diagnosis
- Treatment cost
- Payment mode

## Project Files

```text
Hospital-Management-SQL/
│
├── README.md
├── hospital_db_patients.sql
├── hospital_db_doctors.sql
├── hospital_db_appointments.sql
├── hospital_db_treatments.sql
├── hospital_db_payments.sql
└── hospital_db_routines.sql
```

## How to Run

1. Open MySQL Workbench.
2. Create or select the `hospital_db` database.
3. Execute the SQL files in the following order:

   - `hospital_db_patients.sql`
   - `hospital_db_doctors.sql`
   - `hospital_db_appointments.sql`
   - `hospital_db_treatments.sql`
   - `hospital_db_payments.sql`
   - `hospital_db_routines.sql`

4. Explore the tables and execute SQL queries to analyze hospital data.

## Learning Outcomes

This project helped practice relational database design, SQL queries, foreign key relationships, data management, and creating a reporting view using MySQL.

---

Project Type: SQL Database Project  
Database: MySQL
