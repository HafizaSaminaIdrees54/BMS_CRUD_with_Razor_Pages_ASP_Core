# 📚 Book Management System (BMS) - CRUD with ASP.NET Core Razor Pages

[![.NET](https://img.shields.io/badge/.NET-9.0-purple.svg)](https://dotnet.microsoft.com/)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-Razor_Pages-blue.svg)](https://learn.microsoft.com/aspnet/core/razor-pages/)
[![SQL Server](https://img.shields.io/badge/Database-SQL_Server-red.svg)](https://www.microsoft.com/sql-server)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A clean, responsive, and functional **Book Management System (BMS)** built with **ASP.NET Core Razor Pages** and **ADO.NET (`Microsoft.Data.SqlClient`)** using a **Microsoft SQL Server** database.

---

## 🚀 Features

- 📖 **View Books**: Displays a list of all books stored in the database with their details.
- ➕ **Add New Book**: Form to add book title, author, description, publisher, status, and category.
- ✏️ **Edit Book Details**: Update existing book information with pre-populated form fields.
- ❌ **Delete Book**: Remove books from the database with confirmation.
- 🛡️ **SQL Injection Protection**: All database queries are executed using parameterized SQL commands.
- 🎨 **Responsive UI**: Built using Bootstrap 5 for clean desktop and mobile viewing.

---

## 🛠️ Tech Stack & Architecture

- **Framework**: [.NET 10](https://dotnet.microsoft.com/)
- **Application Type**: ASP.NET Core Razor Pages
- **Data Access**: ADO.NET (`Microsoft.Data.SqlClient` v5.2.2)
- **Database**: Microsoft SQL Server / LocalDB
- **Frontend / Styling**: Razor Pages (`.cshtml`), Bootstrap 5, CSS

---

## 📂 Project Structure

```text
BMS_CRUD_with_Razor_Pages_ASP_Core/
│
├── CRUD_Razor/                     # ASP.NET Core Project
│   ├── Models/
│   │   └── Book.cs                 # Book Data Model
│   ├── Pages/
│   │   ├── Books/
│   │   │   ├── Create.cshtml       # Add Book Page UI
│   │   │   ├── Create.cshtml.cs    # Add Book Logic
│   │   │   ├── Delete.cshtml       # Delete Confirmation UI
│   │   │   ├── Delete.cshtml.cs    # Delete Logic
│   │   │   ├── Edit.cshtml         # Edit Book UI
│   │   │   ├── Edit.cshtml.cs      # Edit Logic
│   │   │   ├── Index.cshtml        # Book Catalog UI
│   │   │   └── Index.cshtml.cs     # Book Catalog Logic
│   │   ├── Shared/
│   │   │   └── _Layout.cshtml      # Shared Navigation and Layout
│   │   └── ...
│   ├── appsettings.json            # Configuration and Connection Strings
│   ├── CRUD_Razor.csproj           # Project file and dependencies
│   └── Program.cs                  # Entry point & services configuration
│
├── database/
│   └── database.sql                # SQL Server schema and initial seed data
├── .gitignore                      # Git ignore rules for .NET
└── README.md                       # Project documentation
```

---

## 🗄️ Database Setup

1. Open **SQL Server Management Studio (SSMS)** or Azure Data Studio.
2. Open and execute the script located in [`database/database.sql`](database/database.sql):

```sql
CREATE DATABASE [BMS];
GO

USE [BMS];
GO

CREATE TABLE [dbo].[books] (
    [Id]          INT           IDENTITY (1, 1) NOT NULL PRIMARY KEY,
    [title]       NVARCHAR (50) NULL,
    [author]      NVARCHAR (50) NULL,
    [description] NVARCHAR (50) NULL,
    [publisher]   NVARCHAR (50) NULL,
    [status]      NVARCHAR (50) NULL,
    [category]    NVARCHAR (50) NULL
);
GO
```

---

## ⚙️ Configuration

The app expects a SQL Server database named `BMS`. The included script creates the database and its `books` table. Run `database/database.sql` once in SQL Server Management Studio (SSMS) or Visual Studio's SQL Server Object Explorer.

The current connection string in `CRUD_Razor/appsettings.json` uses the default SQL Server instance on this computer:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=BMS;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

If you use SQL Server Express or LocalDB instead, edit only the `Server` value. Common values are `Server=.\\SQLEXPRESS` and `Server=(localdb)\\MSSQLLocalDB`.

---

## 🏃 Running the Project Locally

### Open in Visual Studio 2022

1. Install Visual Studio 2022 with the **ASP.NET and web development** workload, the .NET 10 SDK, and SQL Server (LocalDB, Express, or Developer edition).
2. Open `BMS.sln` in Visual Studio. Set `CRUD_Razor` as the startup project if Visual Studio does not select it automatically.
3. Make sure the connection string in `CRUD_Razor/appsettings.json` matches your SQL Server instance, then run `database/database.sql` once.
4. Press **F5** (or **Ctrl+F5**) to start the website. Open `/Books` on the launched site to use the book catalog.

### Run from a terminal

From the folder containing `BMS.sln`, run:
   ```bash
   dotnet restore
   dotnet run --project CRUD_Razor/CRUD_Razor.csproj
   ```

Open the URL printed in the console and go to `/Books`.

---

## 👨‍💻 Author

**Ali Usman**
- GitHub: [@AliUsman080](https://github.com/AliUsman080)

This project was originally authored by Ali Usman. Keep this attribution when presenting or submitting the project.
