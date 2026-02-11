💰 FINTRACK PRO – CLI Finance Manager

I made a program that helps people manage their money. It is a command line thing that I built using Python and some other tools like SQLite and SQLAlchemy. This program is, like a finance manager that people can use.

This project is really helpful for people who want to manage their expenses. It lets users track their subscriptions and monitor how money they are spending each month. The project also helps users make sense of their money by generating reports. These reports are made using two methods: one is called ORM and the other is called Raw SQL queries. The project is, about managing daily expenses and making it easier for users to stay on top of their monthly budgets and daily expenses.

🚀 Features

✅ Add Category

✅ Add / Update / Delete Expenses

✅ Search Expenses by Date

✅ Category-wise Expense Report (Using SQL JOIN + GROUP BY)

✅ Add & View Subscriptions

✅ Set Monthly Budget

✅ Budget Alert System

✅ Persistent SQLite Storage

🛠️ The Technologies I Used

Python 3

SQLite Database

SQLAlchemy ORM

Raw SQL Queries

Command Line Interface (CLI)

🏗️ Project Structure

fintrack.py

fintrack.db (auto-created)

README.md

🧩 Database Design

Tables

categories

id (Primary Key)

name

expenses

id (Primary Key)

title

amount

date

category_id (Foreign Key)

subscriptions

id (Primary Key)

name

amount

next_date

budgets

id (Primary Key)

month

limit_amount

🔗 Relationship

Category (1) --------> Expense (Many)

A category of expenses can have different expenses in it. The category can include expenses.

Each expense is part of one category.

🔄 Application Flow

Start Program

↓

Connect to SQLite Database

↓

Create Tables (if not exists)

↓

Display CLI Menu

↓

User Selects Operation

↓

Execute Function

↓

Database Operation (ORM / Raw SQL)

↓

Display Result

↓

Return to Menu

⚙️ Installation & Setup

1️⃣ Clone Repository

git clone https:(https://github.com/VelamalaRahul/Fin_TracK_Project/blob/main/Fintrack.py)

cd fintrack-pro

2️⃣ Install Requirements

pip install sqlalchemy

3️⃣ Run Application

python fintrack.py

The fintrack.db database file is going to be made for you. This means you do not have to do anything to create the fintrack.db database file because it will be created automatically when you need it.

📋 CLI Menu Options

===== FINTRACK =====

1. Add Category

2. Add Expense

3. Update Expense

4. Delete Expense

5. Search Expense by Date

6. Category Expense Report

7. Add Subscription

8. Show Subscriptions

9. Set Monthly Budget

10. Budget Alert

11. Exit

Here is a sample of the SQL that was used 📊

SELECT c.name, SUM(e.amount)

FROM categories c

JOIN expenses e

ON c.id = e.category_id

GROUP BY c.name;

Used to calculate total expenses per category.

💡 Learning Outcomes

Understanding ORM (Object Relational Mapping)

Implementing CRUD operations

Writing Raw SQL for analytics

Using JOIN and GROUP BY

Designing modular CLI applications

Handling database relationships

🎯 Why This Project?

This project shows us what it can do. It is a demonstration of the project. The project is, about showing people what the project is capable of. The project demonstrates things that the project can do.

Practical use of Python with databases

Real-world expense tracking logic

Clean architecture using ORM

SQL aggregation and reporting

Interview-ready backend development skills

🔮 Future Enhancements

📤 CSV Export

🌐 Flask Web Interface

🔐 User Authentication

📊 Chart Visualization

📱 REST API Integration

👨‍💻 Author

Rahul Velamala

🏁

FinTrack Pro is a finance manager that you can use in a command line interface. It uses something called SQLAlchemy ORM to do things like create, read, update and delete financial data. FinTrack Pro also uses Raw SQL to look at information and get insights, from it. FinTrack Pro is a finance manager that helps you manage your finances in a way.

It is suitable for academic projects, resume showcase, and technical interviews.

⭐ If You Like This Project

Give it a star ⭐ on GitHub!
