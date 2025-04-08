# 🎸 Uptown Rentals Musical Instrument Rental System

Welcome to the official wiki for the Uptown Rentals Musical Instrument Rental System project!  
This system simulates a real-world instrument rental business and was developed as part of a database management course using MySQL.

---

## 📌 Project Overview

- **Course:** BUS 440 – Database Management  
- **University:** North Carolina State University  
- **Tools & Languages:** SQL, MySQL Workbench   
- **Project Type:** Individual Coursework

---

## 🧩 Key Features

- Designed a relational database from scratch using MySQL Workbench
- Built an Enhanced Entity-Relationship (EER) diagram to represent relationships between entities
- Created and populated multiple normalized tables such as customers, rentals, instruments, and staff
- Developed complex SQL queries for real-world business insights

---

## 🗃️ Database Tables

The system includes the following main tables:

- `CUSTOMER`: Stores personal details like name, age, and contact info
- `RENTAL`: Tracks rental activity, including rental and return dates, fees, and instrument info
- `INSTRUMENT`: Inventory of musical instruments with serial numbers and types
- `STAFF`: Employee details including names, roles, and email
- `RENTAL_HISTORY`: History of rentals for returning customers
- `MAINTENANCE`: Repairs and maintenance logs
- `RENTAL_TIER`: Classification for pricing (e.g., Basic, Premium)
- `PHONE_NUMBER`: Supports multiple phone numbers per customer

Each table is properly linked using primary and foreign keys to ensure referential integrity.

---

## 🧠 Sample SQL Queries

Here are some of the business problems solved using SQL:

```sql
-- 1. List customers with the most rentals
SELECT customerName, COUNT(*) AS totalRentals
FROM RENTAL
GROUP BY customerName
ORDER BY totalRentals DESC
LIMIT 5;

-- 2. Calculate how many days a rental is overdue
SELECT customerName, DATEDIFF(returnDate, dueDate) AS daysLate
FROM RENTAL
WHERE returnDate > dueDate;

-- 3. Total rental revenue by rental tier
SELECT rentalTier, SUM(dailyRentalFee) AS totalRevenue
FROM RENTAL
GROUP BY rentalTier;

-- 4. Staff performance for January 2025
SELECT staffName, COUNT(*) AS rentalsHandled
FROM RENTAL
WHERE MONTH(rentalDate) = 1 AND YEAR(rentalDate) = 2025
GROUP BY staffName
ORDER BY rentalsHandled DESC;

