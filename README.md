# Smart Inventory Management System

[![Java](https://img.shields.io/badge/Java-JDK%208%2B-ED8B00?logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![MySQL](https://img.shields.io/badge/MySQL-JDBC-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

A desktop **Java Swing** and **MySQL** inventory management application featuring role-based login, a live dashboard, and CRUD workflows for **Products**, **Suppliers**, and **Sales** records.

---

## Architecture

```mermaid
flowchart LR
    UI["Java Swing GUI<br/>(LoginForm, Dashboard, ProductForm, SalesForm, SupplierForm)"] --> APP["Application Layer<br/>(App, Product, Sale, Supplier, User)"]
    APP --> DB["JDBC Connector<br/>(DatabaseConnection.java)"]
    DB <--> SQL["MySQL Database (inventory)<br/>users · suppliers · products · sales"]
```

---

## Key Features

- **Authentication:** Role-based user login (`LoginForm.java`, `User.java`).
- **Inventory & Supplier CRUD:** Manage products (`ProductForm.java`), supplier contacts (`SupplierForm.java`), and stock levels.
- **Sales Tracking:** Record sales transactions (`SalesForm.java`) linked to product inventory.
- **Database Schema:** Ready-to-import MySQL schema (`code/bin/resources/database/schema.sql`) with `users`, `suppliers`, `products`, and `sales` tables.

---

## Getting Started

### 1. Prerequisites
- Java Development Kit (**JDK 8+**)
- **MySQL Server**
- **MySQL Connector/J** (`mysql-connector-j`)

### 2. Clone & initialize the database

```bash
git clone https://github.com/sivamaniPITTALA/smart-inventory-system.git
cd smart-inventory-system

mysql -u root -p < code/bin/resources/database/schema.sql
```

Update your database host, username, and password in `config.properties` (inside `code/`).

### 3. Compile & run from `code/`

```bash
cd code
javac -cp ".;path/to/mysql-connector-j.jar" -d bin src/com/inventory/main/*.java
java -cp "bin;path/to/mysql-connector-j.jar" com.inventory.main.App
```

*(On Linux/macOS, replace `;` with `:` in `-cp`.)*

---

## Project Structure

```text
smart-inventory-system/
└── code/
    ├── src/com/inventory/main/   # App, DatabaseConnection, LoginForm, Dashboard, Product/Sale/Supplier forms & models
    └── bin/resources/database/   # schema.sql (MySQL schema)
```

---

## License

Licensed under the [MIT License](./LICENSE).
