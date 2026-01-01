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
        int author_id "FK ON DELETE RESTRICT ON UPDATE CASCADE"
        string isbn "FK ON DELETE RESTRICT ON UPDATE CASCADE"
    }
    
    Inventory {
        int inventory_id PK
        string isbn "UNIQUE NOT NULL FK ON DELETE RESTRICT ON UPDATE CASCADE"
        int quantity_reserved "NOT NULL, DEFAULT 0, CHECK >= 0"
        int reorder_threshold "DEFAULT 10, CHECK >= 0"
        decimal unit_cost ">= 0"
        date last_restocked
    }

    Warehouse {
        int location PK
        int inventory_id "FK  ON DELETE RESTRICT ON UPDATE CASCADE"
        int quantity "NOT NULL DEFAULT 0, >= 0"
    }
    
    Books {
        string isbn PK
        string title "NOT NULL"
        int publication_year
    }
    
    Book_Categories {
       string isbn "FK ON DELETE CASCADE ON UPDATE CASCADE"
       int category_id "FK ON DELETE RESTRICT ON UPDATE CASCADE"
    }

    Categories {
        int category_id PK
        string category_name "NOT NULL UNIQUE"
    }
    
    Orders {
        int order_id PK
        int user_id FK "ON DELETE SET NULL ON UPDATE CASCADE"
        int shipping_address_id FK "ON DELETE SET NULL ON UPDATE CASCADE"
        int billing_address_id FK "ON DELETE SET NULL ON UPDATE CASCADE"
        date order_date "NOT NULL"
        date payment_date
        date shipment_date
        int status_id FK "ON DELETE RESTRICT ON UPDATE CASCADE"
    }
    
    Order_Items {
        int id PK
        int order_id FK "NOT NULL ON DELETE RESTRICT ON UPDATE CASCADE"
        int inventory_id FK "NOT NULL ON DELETE RESTRICT ON UPDATE CASCADE"
        int quantity "NOT NULL, > 0"
    }
    
    Users {
        int user_id PK
        string name "NOT NULL"
        string surname "NOT NULL"
        string email "NOT NULL UNIQUE"
        bool email_verified "NOT NULL, defualt FALSE"
        string phone
        string passhash "NOT NULL"
    }

    Addresses {
      int address_id PK
      int user_id "FK ON DELETE SET NULL ON UPDATE CASCADE"
      string street "NOT NULL"
      int building_nr "NOT NULL"
      int apartment_nr 
      string city "NOT NULL"
      string postal_code "NOT NULL"
      string country "NOT NULL"
      bool is_primary "NOT NULL"
    }

    Reviews {
        int review_id PK
        int user_id "FK ON DELETE SET NULL ON UPDATE CASCADE"
        string isbn "NOT NULL FK ON DELETE CASCADE ON UPDATE CASCADE"
        string review_body
        int stars "NOT NULL, >= 0, <= 5"
    }
    
    Statuses {
        int status_id PK
        string status_name "NOT NULL UNIQUE"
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

