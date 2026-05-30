# System Architecture

# 1. Smart-Stock Inventory Bot Architecture

```text
+-------------------+
| Telegram User     |
| (Owner / Staff)   |
+-------------------+
          |
          v
+-------------------+
| Telegram Bot API  |
+-------------------+
          |
          v
+-------------------+
| Node.js Backend   |
| Express + Telegraf|
+-------------------+
          |
          v
+-------------------+
| PostgreSQL DB     |
| Neon Database     |
+-------------------+
          |
          v
+-------------------+
| Render Hosting    |
+-------------------+
```

---

## 1.1 System Workflow

```text
User sends Telegram command
        ↓
Telegram Bot receives command
        ↓
Node.js backend processes request
        ↓
Backend checks PostgreSQL database
        ↓
Database returns result
        ↓
Bot sends response back to user
```

---

## 1.2 Components Used

| Component | Purpose |
| :--- | :--- |
| Telegram | User communication |
| BotFather | Create Telegram bot |
| Telegraf | Telegram bot framework |
| Node.js | Backend runtime |
| Express.js | Backend server |
| PostgreSQL | Store user and inventory data |
| Neon DB | Cloud PostgreSQL provider |
| Render | Deploy backend online |
| GitHub | Version control and collaboration |

---

## 1.3 Architecture Benefits

- Real-time Telegram communication
- Secure database storage
- Cloud deployment support
- Easy team collaboration
- Scalable backend structure
- Remote inventory management

---

# 2. Database Design

The Smart-Stock Inventory Bot uses PostgreSQL (Neon Database) to manage users, inventory, sales records, stock updates, and notifications.

---

## 2.1 Entity Relationship Diagram (ERD)

### USERS

Stores Telegram user information.

```sql
users
-----
id (PK)
telegram_id (UNIQUE)
username
first_name
last_name
role
created_at
updated_at
```

---

### PRODUCTS

Stores inventory products.

```sql
products
--------
id (PK)
barcode (UNIQUE)
product_name
category
color
size
stock_quantity
price
status
created_at
updated_at
```

---

### SALES

Stores product sales transactions.

```sql
sales
-----
id (PK)
product_id (FK)
user_id (FK)
quantity
total_price
sold_at
```

---

### STOCK_LOGS

Stores inventory update history.

```sql
stock_logs
----------
id (PK)
product_id (FK)
user_id (FK)
action_type
quantity_changed
note
created_at
```

---

### NOTIFICATIONS

Stores low-stock and inventory alerts.

```sql
notifications
-------------
id (PK)
product_id (FK)
message
status
created_at
```

---

## 2.2 Relationship Diagram

```text
┌───────────────┐
│     USERS     │
└───────┬───────┘
        │
        │ 1 : N
        ▼

┌───────────────┐
│     SALES     │
└───────▲───────┘
        │
        │ N : 1
        ▼

┌───────────────┐
│   PRODUCTS    │
└───────┬───────┘
        │
        ├─────────────┐
        │             │
        ▼             ▼

┌───────────────┐  ┌───────────────┐
│  STOCK_LOGS   │  │ NOTIFICATIONS │
└───────▲───────┘  └───────▲───────┘
        │                  │
        └────── USERS ─────┘
```

---

## 2.3 Physical ERD

```text
USERS
-----
PK id
telegram_id
username
first_name
last_name
role
created_at
updated_at

        │
        │ 1:N
        ▼

SALES
-----
PK id
FK product_id
FK user_id
quantity
total_price
sold_at

        ▲
        │
        │ N:1
        ▼

PRODUCTS
--------
PK id
barcode
product_name
category
color
size
stock_quantity
price
status
created_at
updated_at

        │
        ├─────────────┐
        │             │
        ▼             ▼

STOCK_LOGS      NOTIFICATIONS
----------      -------------
PK id           PK id
FK product_id   FK product_id
FK user_id      message
action_type     status
quantity_changed
note
created_at      created_at
```

---

## 2.4 Database Relationships

| Parent Table | Child Table | Relationship |
| :--- | :--- | :--- |
| users | sales | One-to-Many |
| products | sales | One-to-Many |
| users | stock_logs | One-to-Many |
| products | stock_logs | One-to-Many |
| products | notifications | One-to-Many |

---

## 2.5 Core Telegram Commands

| Command | Description |
| :--- | :--- |
| `/start` | Register user |
| `/help` | Show available commands |
| `/view_catalog` | Display product catalog |
| `/check_stock [barcode]` | Check product stock |
| `/sell [barcode] [qty]` | Record sale transaction |
| `/update_stock [barcode] [qty]` | Update inventory quantity |

---

## 2.6 Example Workflow

### Check Stock

```text
User
 ↓
/check_stock 885001
 ↓
Telegram Bot
 ↓
Node.js Backend
 ↓
Query Products Table
 ↓
Return Product Stock
 ↓
Send Response to User
```

### Record Sale

```text
User
 ↓
/sell 885001 2
 ↓
Telegram Bot
 ↓
Node.js Backend
 ↓
Insert into Sales Table
 ↓
Update Product Stock
 ↓
Insert Stock Log
 ↓
Send Success Message
```

---

## 2.7 Future Improvements

- Barcode Scanner Integration
- Low Stock Auto Notifications
- Daily Sales Reports
- Multi-Branch Inventory Management
- Dashboard Analytics
- Role-Based Permissions
- Export Reports to Excel/PDF

---

## 2.8 Technology Stack

| Layer | Technology |
| :--- | :--- |
| Frontend | Telegram Interface |
| Bot Framework | Telegraf |
| Backend | Node.js + Express.js |
| Database | PostgreSQL |
| Cloud Database | Neon |
| Hosting | Render |
| Version Control | GitHub |

---

## 2.9 Development Team

| Name | Role |
| :--- | :--- |
| LORN David | Project Manager |
| Udom Vathna | Backend Developer |
| Meurn Chettra | Database & API Developer |

---

## 2.10 Current Project Status

### Week 8 Deliverables

✅ System Architecture Completed  
✅ Database ERD Completed  
✅ Relationship Diagram Completed  
✅ PostgreSQL Schema Designed  
✅ Telegram Bot Integration In Progress  
✅ GitHub Agile Workflow Active