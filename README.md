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
| Search | Elasticsearch (Cloud) |
| Email | SMTP (Gmail App Password) |

---

## 📁 Project Structure

```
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
```

---

## ⚙️ Getting Started

### Prerequisites
- .NET 8 SDK
- PostgreSQL
- Redis
- RabbitMQ
- Elasticsearch (local or cloud)
- Gmail account with App Password enabled

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Query_Management_System.git
   cd Query_Management_System
   ```

2. **Configure appsettings.json**

   Copy the example config file and fill in your own values:
   ```bash
   cp appsettings.example.json MVC/appsettings.json
   ```

   Then update `MVC/appsettings.json` with your credentials:

   ```json
   {
     "ConnectionStrings": {
       "pgconn": "Server=localhost;Port=5432;User Id=YOUR_DB_USER;Password=YOUR_DB_PASSWORD;Database=YOUR_DB_NAME;",
       "Redis": "localhost:6379"
     },
     "Elasticsearch": {
       "Uri": "https://YOUR_ELASTICSEARCH_URL:443",
       "Username": "YOUR_ELASTIC_USERNAME",
       "Password": "YOUR_ELASTIC_PASSWORD"
     },
     "EmailSettings": {
       "Email": "YOUR_EMAIL@gmail.com",
       "Password": "YOUR_GMAIL_APP_PASSWORD",
       "Host": "smtp.gmail.com",
       "Port": 587
     }
   }
   ```

   > ⚠️ **Never commit `appsettings.json` with real credentials.** It is already added to `.gitignore`.

3. **Run the application**
   ```bash
   cd MVC
   dotnet run
   ```

4. Open your browser at `https://localhost:5001`

---

## 🔒 Environment & Security Notes

- `appsettings.json` contains sensitive credentials and **must not be pushed to GitHub**
- Use `appsettings.example.json` as a template — it contains only placeholder values
- Add `appsettings.json` to your `.gitignore`:
  ```
  **/appsettings.json
  ```
- For Gmail SMTP, use an **App Password** (not your account password):
  Go to → Google Account → Security → 2-Step Verification → App Passwords

---

## 👥 Team

This is a group project developed as part of our academic curriculum.

---

## 📄 License

This project is for educational purposes.