Welcome to the bazy_danych_2026 wiki!

Here is a diagram of the database:

```mermaid
erDiagram
    Authors {
        int author_id PK
        string name "NOT NULL"
    }
    
    Authorship {
        int author_id FK
        int book_id FK
    }
    
    Books {
        string isbn PK
        string title "NOT NULL"
        int publication_year
        int category_id FK
    }
    
    Categories {
        int category_id PK
        string category_name "NOT NULL"
    }
    
    Orders {
        int order_id PK
        int user_id FK "NOT NULL"
        date order_date "NOT NULL"
        date payment_date
        date shipment_date
        decimal total "NOT NULL"
        int status_id FK "NOT NULL"
    }
    
    Order_Items {
        int order_id FK "NOT NULL"
        string isbn FK "NOT NULL"
        int quantity "NOT NULL"
    }
    
    Users {
        int user_id PK
        string name "NOT NULL"
        string surname "NOT NULL"
        string email "NOT NULL"
        string phone
        string password "NOT NULL"
    }
    
    Reviews {
        int user_id FK
        string isbn FK
        int stars "1-5"
    }
    
    Statuses {
        int status_id PK
        string status_name "NOT NULL"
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

Additionally, we have constraints on statuses:
| status_id | status_name  |
|-----------|--------------|
| 1         | oczekujące   |
| 2         | w realizacji |
| 3         | wysłane      |
| 4         | dostarczone  |
| 5         | anulowane    |