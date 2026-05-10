# 🗂️ Query Management System

A full-stack **Query Management Web Application** built with **ASP.NET Core MVC**, designed to streamline the process of raising, tracking, and resolving queries across three role levels — **User**, **Employee**, and **Admin**.

---

## 🚀 Features

- 🔐 **Role-Based Access** — Separate dashboards for Admin, Employee, and User
- 📝 **Query Management** — Users can raise queries with title, description, and priority (Low / Medium / High)
- 🔄 **Status Tracking** — Queries move through Open → In Progress → Solved
- 👨‍💼 **Employee Assignment** — Admins can assign queries to employees
- 💬 **Comments** — Employees can add resolution comments to queries
- 📧 **Email Notifications** — Welcome emails and OTP-based Forgot Password flow
- ⚡ **Redis Caching** — Fast session management and data caching
- 🐇 **RabbitMQ** — Message queuing for background processing
- 🔍 **Elasticsearch** — Full-text search on queries
- 📊 **Admin Dashboard** — Manage users, employees, and all queries

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | ASP.NET Core MVC, Bootstrap 5, Kendo UI, jQuery |
| Backend | C#, ASP.NET Core 8 |
| Database | PostgreSQL (via Npgsql) |
| Caching | Redis (StackExchange.Redis) |
| Messaging | RabbitMQ |
| Search | Elasticsearch |
| Email | SMTP Email Service |

---

## 📁 Project Structure

Query_Management_System/
├── MVC/                        # Presentation Layer
│   ├── Controllers/            # Account, Admin, Employee, Query, User
│   ├── Views/                  # Razor views for each role
│   └── Templates/              # Email HTML templates
├── Repository/                 # Data & Business Logic Layer
│   ├── Implementations/        # Repository classes
│   ├── Interfaces/             # Contracts / Interfaces
│   ├── Models/                 # Entity models
│   └── Services/               # Redis, RabbitMQ, Elasticsearch, Email

---

## ⚙️ Getting Started

### Prerequisites
- .NET 8 SDK
- PostgreSQL
- Redis
- RabbitMQ
- Elasticsearch

### Setup
1. Clone the repository
```bash
   git clone https://github.com/YOUR_USERNAME/Query_Management_System.git
```
2. Update connection strings in `appsettings.json`
3. Run the application
```bash
   dotnet run
```

---

## 👥 Team

This is a group project developed as part of our academic curriculum.