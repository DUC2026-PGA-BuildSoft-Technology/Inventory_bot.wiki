# System Architecture

## Overview

The Smart-Stock Inventory Bot uses a simple client-server architecture powered by Telegram, Node.js, and PostgreSQL.

The system allows shop owners and staff to manage inventory remotely through Telegram commands.

---

# Architecture Diagram

```text
Telegram User
      ↓
Telegram Bot API
      ↓
Node.js + Express Server
      ↓
Business Logic Layer
      ↓
PostgreSQL Database (Neon)