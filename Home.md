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
        int book_id FK
    }
    
    Inventory {
        int inventory_id PK
        string isbn FK "NOT NULL"
        int quantity_in_stock "NOT NULL, DEFAULT 0"
        int quantity_reserved "NOT NULL, DEFAULT 0"
        int reorder_threshold "DEFAULT 10"
        decimal unit_cost "purchase price"
        string location "warehouse/shelf location"
        date last_restocked
    }
    
    Books {
        string isbn PK
        string title "NOT NULL"
        int publication_year
        int category_id FK
        bool is_active 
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
        decimal total "NOT NULL"
        int status_id FK "NOT NULL"
    }
    
    Order_Items {
        int order_id FK "NOT NULL"
        int inventory_id FK "NOT NULL"
        int quantity "NOT NULL"
    }
    
    Users {
        int user_id PK
        bool is_active 
        string name "NOT NULL"
        string surname "NOT NULL"
        string email "NOT NULL"
        string phone
        string password "NOT NULL"
    }

    Addresses {
      int address_id PK
      int user_id FK
      string label
      string street "NOT NULL"
      string city "NOT NULL"
      string postal_code 
      string country
      bool is_primary
    }

    Reviews {
        int user_id FK
        string isbn FK
        string reviews_text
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
    Orders ||--o{ Addresses : contains
    Books ||--o{ Order_Items : included_in
    Statuses ||--o{ Orders : has
    Users ||--o{ Reviews : writes
    Users ||--o{ Addresses : has
    Books ||--o{ Reviews : has
    Books ||--|| Inventory : has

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
| `Inventory` | Stock quantity tracking |
| `Coupons` / `Discounts` | Promotional codes |
| `Payment_Methods` | Saved payment options |

### Schema Improvements

1. **Books → Categories**: Currently one-to-many. Consider a junction table `Book_Categories` for many-to-many (a book can belong to multiple genres)

2. **Add `price` to Books table** — I don't see it currently

3. **Add `unit_price` to Order_Items** — to capture the price at time of purchase (prices change over time!)

4. **Add timestamps everywhere:**
   ```sql
   created_at DATETIME NOT NULL
   updated_at DATETIME
   ```

5. **Add `is_active` / `soft delete`** — for users and books instead of hard deleting

6. **User email verification:**
   ```sql
   email_verified BOOLEAN DEFAULT FALSE
   ```
```
