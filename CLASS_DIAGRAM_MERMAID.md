# Class Diagram

```mermaid
classDiagram
    class Displayable {
        <<interface>>
        +displayDetails() String
    }

    class BaseEntity {
        <<abstract>>
        -Long id
        -LocalDateTime createdAt
        -LocalDateTime updatedAt
        +markCreated()
        +markUpdated()
    }

    class Person {
        <<abstract>>
        -String name
        -String email
        -String phone
        -String address
        +getContactDetails() String
    }

    class Product {
        -String sku
        -String name
        -BigDecimal unitPrice
        -int quantity
        +increaseStock(int)
        +decreaseStock(int)
        +isLowStock() boolean
        +displayDetails() String
    }

    class Category {
        -String name
        -String description
        +displayDetails() String
    }

    class Supplier {
        -String companyName
        +getContactDetails() String
        +displayDetails() String
    }

    class StockTransaction {
        <<abstract>>
        -Long productId
        -int quantity
        -LocalDate transactionDate
        +calculateStockEffect() int
        +getTransactionType() String
    }

    class StockIn {
        -Long supplierId
        +calculateStockEffect() int
        +getTransactionType() String
    }

    class StockOut {
        -String reason
        +calculateStockEffect() int
        +getTransactionType() String
    }

    class UserAccount {
        -String username
        -String password
        -UserRole role
        +getAccessLevel() String
    }

    class AdminUser {
        +getAccessLevel() String
    }

    class StaffUser {
        +getAccessLevel() String
    }

    Displayable <|.. BaseEntity
    BaseEntity <|-- Product
    BaseEntity <|-- Category
    BaseEntity <|-- Person
    Person <|-- Supplier
    Person <|-- UserAccount
    UserAccount <|-- AdminUser
    UserAccount <|-- StaffUser
    BaseEntity <|-- StockTransaction
    StockTransaction <|-- StockIn
    StockTransaction <|-- StockOut
```
