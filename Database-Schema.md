# Database Schema

The Smart-Stock Inventory Bot uses PostgreSQL with Neon Database for storing user information and inventory data.

---

# Database: `smart_stock_inventory`

## Users Table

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