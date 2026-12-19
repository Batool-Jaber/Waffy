# 🐾 Waffy (وفي)

**A web-based pet care and animal services platform** that brings veterinary appointments, pet adoption, lost & found pets, an online pet store, donations, and a digital wallet into one place.

Graduation project, Al-Zaytoonah University of Jordan (2025/2026).
Supervisor: Dr. Wael Alzyadat.

🎥 **Demo video:** [Watch on YouTube](https://youtu.be/Jd_rleob6rs)

---

## 💡 The Problem

Pet-related services are scattered across social media pages, individual clinics, and separate stores. Appointments and medical records are often managed manually, adoption requests are unorganized, and lost-pet posts are easily missed or duplicated.

## ✅ The Solution

Waffy offers a single, role-based platform where pet owners, clinics, doctors, stores, and admins interact through structured and trusted workflows, including admin approval for clinics and stores.

---

## ✨ Features

| Module | What it does |
|---|---|
| 🔐 **Authentication** | Registration and login, email OTP verification, password hashing, role-based access control |
| 🐶 **Pet Management** | Pet profiles, images, and digital medical records |
| 🏥 **Clinics & Appointments** | Browse clinics, book appointments, track status, manage doctors and schedules |
| 🛒 **Store & Orders** | Product browsing, cart, checkout, order tracking, inventory management |
| 🏠 **Adoption** | Adoption posts, adoption requests, reservations, status management |
| 🔍 **Lost & Found** | Lost pet reports, tracking code, secret-question verification, reward support |
| ⚠️ **Dangerous Animal Reports** | Report and review dangerous animal sightings |
| 💰 **Wallet & Donations** | User and store wallets, transactions, rewards, donations |
| 🗺️ **Interactive Map** | Clinics, stores, and pet-related places |
| 📣 **Complaints & Notifications** | Complaint handling and in-app notifications |
| 🛡️ **Admin Panels** | Dashboards for Store Owner, Clinic Secretary, Doctor Admin, and Super Admin |

### User Roles
`User` · `Store Owner` · `Clinic Secretary` · `Doctor Admin` · `Super Admin`

---

## 🛠️ Tech Stack

- **Backend:** ASP.NET Core MVC (C#), Dapper
- **Database:** Microsoft SQL Server (57 tables)
- **Frontend:** HTML, CSS, JavaScript, Razor Views
- **Design:** Figma
- **Architecture:** Layered (Controllers → Services → Repository → Database) with Interfaces and Filters
- **Tools:** Git & GitHub, Notion (Agile/Scrum sprints), SQL Server Management Studio

## 🏗️ Project Structure

```
Waffy/
├── Controllers/    # MVC controllers
├── Services/       # Business logic
├── Repository/     # Data access (Dapper)
├── Interfaces/     # Contracts for services and repositories
├── Models/         # Entities and view models
├── Filters/        # Authorization and action filters
├── Helpers/        # Utility classes
├── Views/          # Razor views
└── wwwroot/        # Static files (CSS, JS, images)
```

## 📐 Documentation

The full project documentation includes use case diagrams, the ER schema, activity and sequence diagrams, functional requirements, and 130 manual test cases. See the [`docs/`](docs/) folder.

---

## 🚀 Run Locally

The project is not deployed online. To run it on your machine:

**Requirements:** .NET SDK, SQL Server, Visual Studio 2022

1. Clone the repository
   ```bash
   git clone https://github.com/Batool-Jaber/Waffy.git
   ```
2. Copy `Waffy/appsettings.example.json` to `Waffy/appsettings.json` and set your SQL Server connection string.
3. Create the database in SQL Server.
4. Open `Waffy.sln` in Visual Studio and press **F5**.

---

## 👩‍💻 My Role: Batool Jaber

**UI/UX Designer & Backend Developer**

**UI/UX**
- Designed user flows, wireframes, and responsive layouts in Figma
- Built a consistent visual identity across the user and admin interfaces

**Backend**
- Implemented backend modules with ASP.NET Core MVC, Dapper, and SQL Server
- Built the Super Admin Complaints page and the Doctor professional information flow
- Worked on the Adoption and Lost Pets features, image upload, and database design

---

## 👥 Team

- Renad Al-Siouri
- Batool Al-Masalmeh
- Batool Jaber
- Leyan Mugdadi

## 🔮 Future Work

Mobile apps, real payment gateway integration, real-time push notifications, expanded clinic and store partnerships, smarter live maps, and AI-based care recommendations.
