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

## 2. Database Schema

The Smart-Stock Inventory Bot uses PostgreSQL with Neon Database for storing user information and inventory data.

---

# Database: `smart_stock_inventory`

## 2.1 Users Table

Stores Telegram user registration data.

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    telegram_id BIGINT UNIQUE NOT NULL,
    username VARCHAR(255),
    first_name VARCHAR(255),
    last_name VARCHAR(255),
    role VARCHAR(50) DEFAULT 'staff',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);