# Group Member Workload Distribution

## Member 01 - Product Management

CRUD:
- Add product
- View/search products
- Edit product
- Delete product

Files:
- Product.java
- ProductFileRepository.java
- ProductService.java
- ProductServiceImpl.java
- ProductController.java
- templates/product/*

## Member 02 - Category Management

CRUD:
- Add category
- View/search categories
- Edit category
- Delete category

Files:
- Category.java
- CategoryFileRepository.java
- CategoryService.java
- CategoryServiceImpl.java
- CategoryController.java
- templates/category/*

## Member 03 - Supplier Management

CRUD:
- Add supplier
- View/search suppliers
- Edit supplier
- Delete supplier

Files:
- Supplier.java
- SupplierFileRepository.java
- SupplierService.java
- SupplierServiceImpl.java
- SupplierController.java
- templates/supplier/*

## Member 04 - Stock In Management

CRUD:
- Add stock-in record
- View stock-in records
- Edit stock-in record
- Delete stock-in record

Important logic:
- Stock In increases product quantity.

## Member 05 - Stock Out Management

CRUD:
- Add stock-out record
- View stock-out records
- Edit stock-out record
- Delete stock-out record

Important logic:
- Stock Out decreases product quantity.
- System prevents stock-out if quantity is not enough.

## Member 06 - User & Role Management

CRUD:
- Add user
- View/search users
- Edit user
- Delete user

Roles:
- ADMIN
- STAFF
