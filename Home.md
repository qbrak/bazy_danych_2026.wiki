Welcome to the bazy_danych_2026 wiki!

## Current status

Here is the diagram for the database

```mermaid
erDiagram
    Authors {
        int author_id PK
        varchar(50) name "NOT NULL"
        varchar(50) surname "NOT NULL"
    }
    
    Authorship {
        int author_id "FK ON DELETE RESTRICT ON UPDATE CASCADE"
        string isbn "FK ON DELETE RESTRICT ON UPDATE CASCADE"
    }
    
    Inventory {
        int inventory_id "PK"
        string isbn "UNIQUE NOT NULL FK ON DELETE RESTRICT ON UPDATE CASCADE"
        int quantity_reserved "NOT NULL, DEFAULT 0, CHECK >= 0"
        int reorder_threshold "DEFAULT 10, CHECK >= 0"
        timestamp last_restocked
    }

    Warehouse {
        int location "PK"
        int inventory_id "FK ON DELETE RESTRICT ON UPDATE CASCADE"
        int quantity "NOT NULL DEFAULT 0, CHECK >= 0"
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
        int category_id "PK"
        string category_name "NOT NULL UNIQUE"
    }
    
    Orders {
        int order_id "PK"
        int shipping_address_id "FK ON DELETE SET NULL ON UPDATE CASCADE"
        int billing_address_id "FK ON DELETE SET NULL ON UPDATE CASCADE"
        timestamp order_time "NOT NULL"
        timestamp payment_time
        timestamp shipment_time
        int status_id "FK ON DELETE RESTRICT ON UPDATE CASCADE"
        comment _TRIGGER_CONTRAINT "check user_id consistency for shipping and billing address"
    }

    Prices {
        int price_id    "INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY"
        string isbn        "TEXT NOT NULL REFERENCES books(isbn)"
        decimal unit_price  "DECIMAL(7, 2) NOT NULL"
        timestamp valid_from  "TIMESTAMP NOT NULL DEFAULT NOW()"
        timestamp valid_until "TIMESTAMP,  -- NULL means current"
    }
    
    Order_Items {
        int id "PK"
        int order_id "FK NOT NULL ON DELETE RESTRICT ON UPDATE CASCADE"
        int inventory_id "FK NOT NULL ON DELETE RESTRICT ON UPDATE CASCADE"
        int price_id   "FK NOT NULL ON DELETE RESTRICT ON UPDATE CASCADE"
        int quantity "NOT NULL, > 0"
    }
    
    Users {
        int user_id "PK"
        varchar(50) name "NOT NULL"
        varchar(50) surname "NOT NULL"
        varchar(100) email "NOT NULL UNIQUE"
        bool email_verified "NOT NULL, defualt FALSE"
        varchar(20) phone
        char(64) passhash "NOT NULL -- hashed password, always has 64 bytes"
    }

    Addresses {
      int address_id "PK"
      int user_id "FK ON DELETE SET NULL ON UPDATE CASCADE"
      varchar(100) street "NOT NULL"
      int building_nr "NOT NULL"
      int apartment_nr 
      varchar(100) city "NOT NULL"
      varchar(15) postal_code "NOT NULL"
      varchar(100) country "NOT NULL"
      bool is_primary "NOT NULL"
      comment _TRIGGER_CONTRAINT "check at most one address_id is primary for each user"

    }

    Reviews {
        int review_id "PK"
        int user_id "FK ON DELETE SET NULL ON UPDATE CASCADE"
        string isbn "NOT NULL FK ON DELETE CASCADE ON UPDATE CASCADE"
        varchar(2000) review_body "-- varchar limits maximum length"
        timestamp review_date "NOT NULL"
        decimal(1) stars "NOT NULL, CHECK 0 <= stars AND stars <= 5"
    }
    
    Statuses {
        int status_id PK
        string status_name "NOT NULL UNIQUE"
    }

    Authors ||--o{ Authorship : writes
    Books ||--o{ Authorship : has
    Categories ||--o{ Book_Categories : contains
    Books ||--o{ Book_Categories : have
    Orders ||--o{ Order_Items : contains
    Prices ||--|| Order_Items : has
    Orders ||--o{ Addresses : contains
    Inventory ||--o{ Order_Items : contains
    Statuses ||--o{ Orders : has
    Users ||--o{ Reviews : writes
    Users ||--o{ Addresses : has
    Books ||--o{ Reviews : has
    Books ||--|| Inventory : has
    Inventory ||--|| Warehouse : stored_in

    

```

The enumeration table for statuses will look like this:
| status_id | status_name  |
|-----------|--------------|
| 1         | oczekujące   |
| 2         | w realizacji |
| 3         | wysłane      |
| 4         | dostarczone  |
| 5         | anulowane    |

The Categories table will be similar

***

Triggers will be used to ensure that every customer has at most one primary address,
and that the adresses used in order belong to the user that made the order.


## Current Project Code Statistics (excluding SQL files) as of 2026 Jan 19th

| File Type | Lines |
|-----------|------:|
| JavaScript (.js) | 2,660 |
| Python (.py) | 1,648 |
| CSS (.css) | 1,462 |
| HTML (.html) | 310 |
| **Total** | **6,080** |
<br/>
<br/>

<br/>


 
