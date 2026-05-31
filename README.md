# Inventory and Stock Management System

SE1020 Object Oriented Programming project.

## Technology Stack

- Java 17
- Spring Boot MVC
- Thymeleaf HTML templates
- CSS / JavaScript
- **Text file read/write storage**

## Important

This version does **not** use MySQL, Neon, PostgreSQL, MongoDB, JPA, or Hibernate database storage.

All data is stored in `.txt` files inside the `data/` folder.

## Run

```bash
mvn spring-boot:run
```

Open:

```text
http://localhost:8080
```

Default login:

```text
Admin: admin / admin123
Staff: staff / staff123
```

## Data Storage Files

The app automatically creates these files:

```text
data/categories.txt
data/suppliers.txt
data/products.txt
data/stock_in.txt
data/stock_out.txt
data/users.txt
data/audit-log.txt
```

## Group Parts

1. Product Management
2. Category Management
3. Supplier Management
4. Stock In Management
5. Stock Out / Sales Management
6. User & Role Management

## OOP Concepts

- Encapsulation: private fields and getters/setters
- Inheritance: BaseEntity, Person, StockTransaction, AdminUser, StaffUser
- Polymorphism: displayDetails(), calculateStockEffect(), getAccessLevel()
- Abstraction: service interfaces and abstract classes
- Information Hiding: file read/write logic is hidden inside repository classes
