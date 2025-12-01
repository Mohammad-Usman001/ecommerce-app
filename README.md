Laravel E-Commerce Application

A full–featured E-Commerce Web Application built using Laravel, with a complete User Panel and Admin Panel powered by Spatie Laravel Permissions for Role-Based Access Control (RBAC).
This application includes user registration, authentication, database-driven cart system, checkout functionality, category-wise product management, order management, and a powerful admin dashboard.

Features
 User Features

User Registration & Login

Secure Authentication using Laravel authentication

Product browsing with category-wise filtering

Add items to Cart (stored in Database, not session)

Update and remove cart items

Checkout with order creation

View order history and order details

Admin Panel (with Spatie RBAC)
 Super Admin

Full access to all modules

Manage:

Categories

Products

Orders

Users

Roles & Permissions

 Other Admin Roles

Restricted access based on assigned permissions

Manage products

Manage categories

View and update orders

Dashboard access based on role capabilities

 Admin Dashboard

Overview of:

Total Orders

Products

Categories

Registered Users

Quick stats and order summaries

Product and sales insights

 Technologies Used
Backend Framework

Laravel (PHP)

Packages

Spatie Laravel Permission (Role & Permission management)

Laravel Breeze 

Database

MySQL

Frontend

Blade Templates

Bootstrap 

Project Structure
app/
 ├── Http/
 ├── Models/
 ├── Policies/
 ├── Middleware/
 └── ...
database/
resources/
routes/
public/

Key Modules
User Module

Authentication

Product browsing

Cart (DB Stored)

Checkout

Orders Management

Product Module

CRUD for products

Category-based sorting

Order Module

Checkout logic

Admin order viewing

Order status updates

Role & Permission Module (Spatie)

Create roles

Assign permissions

Protect routes and admin sections

🛡 Security

Laravel CSRF Protection

Hashed user passwords

RBAC with Spatie Permissions

Route middleware authorization

Screenshots
<img width="1920" height="916" alt="User Dashboard" src="https://github.com/user-attachments/assets/a5331e3d-5fa1-48e0-a97d-0671130cd583" />


<img width="1920" height="909" alt="checkout page" src="https://github.com/user-attachments/assets/3d6d91fb-cf22-4d44-997c-b95ab430d499" />


<img width="1920" height="911" alt="Admin Dashboard" src="https://github.com/user-attachments/assets/a6cd73cc-dc9c-4ecf-9d92-349cc4bbd3b7" />
