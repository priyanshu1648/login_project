# 🔐 LoginSystem — Beginner C# Windows Forms Project

A clean, well-commented **Login & Registration System** built with C# and Windows Forms.
Perfect for beginners learning C#, OOP, and basic UI development.

---

## 📁 Folder Structure

```
LoginSystem/
│
├── LoginSystem.csproj          ← Project configuration file
├── Program.cs                  ← App entry point (Main method)
│
├── Models/
│   └── User.cs                 ← User data class (Id, Username, Email, etc.)
│
├── Services/
│   └── UserService.cs          ← Business logic: Register, Login, GetAllUsers
│
├── Utils/
│   └── Validator.cs            ← Input validation helpers (email, username, etc.)
│
└── Forms/
    ├── LoginForm.cs            ← Login screen logic
    ├── LoginForm.Designer.cs   ← Login screen UI layout
    ├── RegisterForm.cs         ← Registration screen logic
    ├── RegisterForm.Designer.cs← Registration screen UI layout
    ├── DashboardForm.cs        ← Dashboard screen logic
    └── DashboardForm.Designer.cs ← Dashboard screen UI layout
```

---

## ✅ Features

| Feature | Description |
|---|---|
| 🔐 Login | Validates username + password against registered users |
| 📝 Register | Validates all fields, prevents duplicate usernames/emails |
| 👤 Dashboard | Shows logged-in user's info and total user count |
| 👥 View Users | Lists all registered users (for learning/demo purposes) |
| 👁 Show Password | Toggle to reveal/hide password input |
| ⚠ Error Messages | Clear, friendly messages for every validation error |
| 🚪 Logout | Returns to login screen with confirmation dialog |

---

## 🚀 How to Run

### Prerequisites
- Windows 10 or 11
- [.NET 6 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/6.0) (or newer)
- Visual Studio 2022 **or** Visual Studio Code

---

### Option 1: Using Visual Studio 2022 (Recommended for Beginners)

1. Open **Visual Studio 2022**
2. Click **"Open a project or solution"**
3. Navigate to the `LoginSystem` folder and select `LoginSystem.csproj`
4. Press **F5** (or click the ▶ Run button)
5. The Login window will open!

---

### Option 2: Using Command Line (dotnet CLI)

```bash
# Step 1: Go to the project folder
cd LoginSystem

# Step 2: Build the project (checks for errors)
dotnet build

# Step 3: Run the project
dotnet run
```

---

## 🎮 How to Use the App

1. **First time?** → Click **"Don't have an account? Register here"**
2. Fill in your Full Name, Username, Email, and Password → Click **Create Account**
3. You'll be taken back to Login automatically
4. Enter your **Username** and **Password** → Click **Sign In**
5. The **Dashboard** opens showing your account info
6. Click **"View All Users"** to see everyone registered (in this session)
7. Click **"Log Out"** to return to the login screen

> ⚠️ Note: Data is stored in memory only. It resets when the app closes.
> In a real app, you'd use a database (like SQLite or SQL Server).

---

## 📚 Concepts You'll Learn

- ✅ **Classes and Objects** — `User` class, `UserService` class
- ✅ **Methods and Return Values** — `Register()`, `Login()` returning tuples
- ✅ **Lists** — Storing users in `List<User>`
- ✅ **Validation** — Regex-based input checking in `Validator.cs`
- ✅ **Events** — Button clicks, checkbox changes, link clicks
- ✅ **Forms Navigation** — Opening, hiding, and closing forms
- ✅ **Dependency Injection (basic)** — Passing `UserService` between forms
- ✅ **OOP Principles** — Separation of concerns (Models / Services / Forms)

---

## 🔧 Want to Extend This Project?

Here are ideas to level up:

| Idea | Difficulty |
|---|---|
| Save users to a text/JSON file | ⭐ Easy |
| Add a "Forgot Password" screen | ⭐⭐ Medium |
| Connect to SQLite database | ⭐⭐ Medium |
| Hash passwords with SHA256 | ⭐⭐ Medium |
| Add profile picture support | ⭐⭐⭐ Hard |
| Build an Admin panel | ⭐⭐⭐ Hard |
