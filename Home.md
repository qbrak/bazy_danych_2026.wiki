Welcome to the bazy_danych_2026 wiki!

## Current status

Here is the diagram for the database

```mermaid
erDiagram
    Authors {
        int author_id PK
        string name "NOT NULL"
    }
    
    Authorship {
        int author_id FK
        string isbn FK
    }
    
    Inventory {
        int inventory_id PK
        string isbn FK "NOT NULL"
        int quantity_reserved "NOT NULL, DEFAULT 0"
        int reorder_threshold "DEFAULT 10"
        decimal unit_cost "purchase price"
        date last_restocked
    }

    Warehouse {
        int location PK
        int inventory_id FK
        int quantity "NOT NULL DEFAULT 0"
    }
    
    Books {
        string isbn PK
        string title "NOT NULL"
        int publication_year
    }
    
    Book_Categories {
       string isbn FK
       int category_id FK
    }

    Categories {
        int category_id PK
        string category_name "NOT NULL"
    }
    
    Orders {
        int order_id PK
        int user_id FK "NOT NULL"
        int shipping_address_id FK "NOT NULL"
        int billing_address_id FK "NOT_NULL"
        date order_date "NOT NULL"
        date payment_date
        date shipment_date
        int status_id FK "NOT NULL"
    }
    
    Order_Items {
        int id PK
        int order_id FK "NOT NULL"
        int inventory_id FK "NOT NULL"
        int quantity "NOT NULL"
    }
    
    Users {
        int user_id PK
        string name "NOT NULL"
        string surname "NOT NULL"
        string email "NOT NULL"
        bool email_verified "NOT NULL, defualt FALSE"
        string phone
        string password "NOT NULL"
    }

    Addresses {
      int address_id PK
      int user_id FK
      string street "NOT NULL"
      int building_nr "NOT NULL"
      int apartment_nr 
      string city "NOT NULL"
      string postal_code 
      string country
      bool is_primary "NOT NULL"
    }

    Reviews {
        int review_id PK
        int user_id FK
        string isbn FK
        string review_body
        int stars "0-5"
    }
    
    Statuses {
        int status_id PK
        string status_name "NOT NULL"
    }

    Authors ||--o{ Authorship : writes
    Books ||--o{ Authorship : has
    Categories ||--o{ Book_Categories : contains
    Books ||--o{ Book_Categories : have
    Users ||--o{ Orders : places
    Orders ||--o{ Order_Items : contains
    Orders ||--o{ Addresses : contains
    Books ||--o{ Order_Items : included_in
    Statuses ||--o{ Orders : has
    Users ||--o{ Reviews : writes
    Users ||--o{ Addresses : has
    Books ||--o{ Reviews : has
    Books ||--|| Inventory : has
    Inventory ||--|| Warehouse : stored_in
    

```

Additionally, we have constraints on statuses:
| status_id | status_name  |
|-----------|--------------|
| 1         | oczekujące   |
| 2         | w realizacji |
| 3         | wysłane      |
| 4         | dostarczone  |
| 5         | anulowane    |

## Opus 4.5 suggestions

### Missing Tables to Consider

| Table | Purpose |
|-------|---------|
| `Cart` / `Cart_Items` | Shopping cart before checkout |
| `Wishlist` | Books users want to buy later |
| `Publishers` | Book publisher information |
| `Coupons` / `Discounts` | Promotional codes |
| `Payment_Methods` | Saved payment options |

### Schema Improvements

1. **Add timestamps everywhere:**
   ```sql
   created_at DATETIME NOT NULL
   updated_at DATETIME
   ```

