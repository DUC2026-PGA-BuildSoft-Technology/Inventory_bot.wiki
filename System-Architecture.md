# System Architecture

## Smart-Stock Inventory Bot Architecture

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

# System Workflow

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

# Components Used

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

# Architecture Benefits

- Real-time Telegram communication
- Secure database storage
- Cloud deployment support
- Easy team collaboration
- Scalable backend structure
- Remote inventory management