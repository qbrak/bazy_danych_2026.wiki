Welcome to the bazy_danych_2026 wiki!

Here is a diagram of the database:

```mermaid
erDiagram
    Authors {
        int author_id PK
        string name
    }
    
    Authorship {
        int author_id FK
        int book_id FK
    }
    
    Books {
        string isbn PK
        string title
        int publication_year
        int category_id FK
    }
    
    Categories {
        int category_id PK
        string category_name
    }
    
    Orders {
        int order_id PK
        int user_id FK
        date order_date
        date payment_date
        date shipment_date
        decimal total
        int status_id FK
    }
    
    Order_Items {
        int order_id FK
        string isbn FK
        int quantity
    }
    
    Users {
        int user_id PK
        string name
        string surname
        string email
        string phone
        string password
    }
    
    Reviews {
        int user_id FK
        string isbn FK
        int stars
    }
    
    Statuses {
        int status_id PK
        string status_name
    }

    Authors ||--o{ Authorship : writes
    Books ||--o{ Authorship : has
    Categories ||--o{ Books : contains
    Users ||--o{ Orders : places
    Orders ||--o{ Order_Items : contains
    Books ||--o{ Order_Items : included_in
    Statuses ||--o{ Orders : has
    Users ||--o{ Reviews : writes
    Books ||--o{ Reviews : has
```