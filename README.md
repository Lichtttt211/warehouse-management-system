# Warehouse Management System

![Java](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-Java%20Swing%20(NetBeans)-007396)
![Database](https://img.shields.io/badge/Database-MySQL%20(JDBC)-4479A1?logo=mysql&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-MVC%20%2B%20DAO-brightgreen)

A desktop **Warehouse Management System** (*Aplikasi Gudang*) developed as an **Object-Oriented Programming (OOP / PBO)** course project. Built with **Java Swing** and **MySQL**, structured cleanly using the **MVC (Model-View-Controller)** and **DAO (Data Access Object)** design patterns.

---

## Features

- **User Authentication & Session (`FormLogin`, `UserSession`)**
  - Role/account login validation and active session tracking.
- **Central Dashboard (`FormMenuUtama`)**
  - Quick navigation to all warehouse modules from a unified dashboard (*Dashboard Gudang*).
- **Category Management (`FormKategori`)**
  - Create, read, update, and delete product categories (*Kelola Kategori*).
- **Product Management (`FormProduk`)**
  - Manage product records, categories, and inventory data (*Kelola Produk*).
- **Warehouse Management (`FormGudang`)**
  - Manage warehouse entries with custom visual status indicators (*Kelola Gudang*).
- **Inventory Log (`FormInventoryLog`)**
  - Record and monitor stock movement logs (*Inventory Log*).
- **Employee & Account Management (`FormKaryawan`)**
  - Manage staff data and application user accounts (*Kelola Karyawan / Akun*).
- **Activity Log (`FormLogAktivitas`)**
  - Track user operations and audit history across the system (*Log Aktivitas*).

---

## Architecture & Project Structure

The project applies OOP principles—**encapsulation**, **abstraction**, **interfaces**, and **separation of concerns**—through an **MVC + DAO** architecture:

```text
warehouse-management-system/
├── aplikasigudang/
│   └── AplikasiGudang.class        # Application entry point
└── mvc/
    ├── Controller/                 # Business logic & UI coordination
    │   ├── GudangController
    │   ├── InventoryLogController
    │   ├── KaryawanController
    │   ├── KategoriController
    │   ├── LogAktivitasController
    │   ├── ProdukController
    │   └── UserController
    ├── DAO/                        # MySQL JDBC implementations
    │   ├── AkunDAO, GudangDAO, InventoryLogDAO, KaryawanDAO,
    │   └── KategoriDAO, LogAktivitasDAO, ProdukDAO, UserDAO
    ├── DAOInterface/               # Data access abstractions (interfaces)
    │   ├── GudangDAOInterface, InventoryLogDAOInterface,
    │   ├── KaryawanDAOInterface, KategoriDAOInterface,
    │   └── ProdukDAOInterface, UserDAOInterface
    ├── Koneksi/                    # Database connection & user session
    │   ├── KoneksiDB
    │   └── UserSession
    ├── model/                      # Domain entity classes
    │   └── Gudang, InventoryLog, Karyawan, Kategori, LogAktivitas, Produk, User
    └── View/                       # Java Swing forms (.form & JFrame classes)
        ├── FormLogin, FormMenuUtama, FormKategori, FormProduk,
        └── FormGudang, FormInventoryLog, FormKaryawan, FormLogAktivitas
```

---

## Tech Stack

- **Language:** Java (JDK 25)
- **UI Framework:** Java Swing (NetBeans GUI Builder)
- **Database:** MySQL / MariaDB
- **Driver:** MySQL Connector/J (`com.mysql.cj.jdbc.Driver`)
- **Design Pattern:** MVC (Model-View-Controller) + DAO / DAO Interface

---

## Getting Started

### Prerequisites
- **Java Development Kit (JDK 25)** or compatible newer JDK
- **MySQL / MariaDB Server** (e.g., via XAMPP / Laragon / MySQL Community Server)
- **MySQL Connector/J** (`.jar` driver)

### Database Setup
1. Start your MySQL server on `localhost:3306`.
2. Create the database named **`db_gudang_pbo`** (as configured in `mvc.Koneksi.KoneksiDB`):
   ```sql
   CREATE DATABASE db_gudang_pbo;
   ```
3. Import your project SQL schema/tables into `db_gudang_pbo`.

### Running the Application
1. Clone this repository:
   ```bash
   git clone https://github.com/Lichtttt211/warehouse-management-system.git
   cd warehouse-management-system
   ```
2. Run the application with the MySQL Connector/J JAR on the classpath:
   - **Windows (PowerShell / CMD):**
     ```powershell
     java -cp ".;path\to\mysql-connector-j.jar" aplikasigudang.AplikasiGudang
     ```
   - **macOS / Linux:**
     ```bash
     java -cp ".:path/to/mysql-connector-j.jar" aplikasigudang.AplikasiGudang
     ```
