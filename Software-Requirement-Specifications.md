# Software Requirements Specification (SRS)
**Project Name:** Telegram Inventory Management & POS Bot  
**Date:** May 23, 2026  
**Document Version:** v1.0  

---
## 1. Target User Personas
This section defines the core user groups identified during the discovery phase.

### 1.1 Persona: Store Owner

* **Description:** Stakeholders responsible for overall business operations, multisite branch tracking, and final financial reporting.
* **Key Attributes:** Data-driven, requires high-level summaries, focused on automation and security.
* **Interview Cohort:**
  * **User A (David):** Business Owner managing 3 distinct retail branch locations.

### 1.2 Persona: Sales Staff / Cashier (Seller)

* **Description:** Frontline users handling customer service, quick product availability inquiries, and processing sales transactions.
* **Key Attributes:** Mobile-first, requires high speed, communication-focused, sensitive to system latency.
* **Interview Cohort:**
  * **User A (Chettra):** Sales Staff focused on rapid real-time multi-branch communication.
  * **User B (Sochhiet):** Sales Staff focused on instant stock verification and easy daily sales extraction.

### 1.3 Persona: Stock Manager

* **Description:** Back-office or warehouse users responsible for inventory incoming/outgoing pipelines and maintaining system integrity.
* **Key Attributes:** Organization-focused, prone to manual entry fatigue, requires audit logging (receipts/notifications).
* **Interview Cohort:**
  * **User A (Anonymous):** Stock Manager responsible for Stock In, Stock Out, and system variance auditing.

---

## 2. User Interview Insights & Pain Points

*Derived from raw interview data collected on May 23, 2026.*

### 2.1 Owner Insights

* **David:** "Currently, we use a manual process. Staff have to physically go to the shelves... and count items. I want a barcode system where selling an item automatically deducts it from the database so data doesn't overlap."

### 2.2 Sales Staff (Seller) Insights

* **Chettra:** "The main problem is that communication is slow. I want the system to be fast and make checking products easy."
* **Sochhiet:** "I face two main problems: not knowing exactly how many items are left in stock, and finding it difficult to extract sales data reports. Physical checking takes up most of my time."

### 2.3 Stock Manager Insights

* **Stock Manager:** "When I manually record data, I often forget certain products or lose the data entirely. I want clear data logging with attached receipts for Stock In, alongside automated Low Stock and Stock Update notifications sent to the Owner and Staff."

---

## 3. Functional Feature Summary

This section translates user needs into high-level features, structured by user role.

### 3.1 Owner & Management Features

| Feature ID | Feature Name | Description | Priority (High/Med/Low) |
| --- | --- | --- | --- |
| **REQ-M01** | Multi-Branch Centralization | As an Owner, I want a single database tracking inventory across 3 branch locations so data never overlaps. | High |
| **REQ-M02** | Daily Financial Sales Report | As an Owner, I want an automated daily report detailing total items sold, broken down by category, with total revenue. | High |
| **REQ-M03** | Multilingual Interface | As an Owner, I want the bot interface to support both English and Khmer text menus. | Medium |

### 3.2 Sales Staff (Seller) Features

| Feature ID | Feature Name | Description | Priority (High/Med/Low) |
| --- | --- | --- | --- |
| **REQ-S01** | Barcode Real-time Stock Check | As a Seller, I want to scan or type a product barcode to instantly see remaining stock levels without leaving customers. | High |
| **REQ-S02** | Automated Point-of-Sale Deduction | As a Seller, I want the bot to automatically deduct stock from the database instantly when an item is sold. | High |
| **REQ-S03** | Individual Sales Extraction | As a Seller, I want to quickly extract a localized sales report of my transactions to save time at closing. | Medium |

### 3.3 Stock Manager Features

| Feature ID | Feature Name | Description | Priority (High/Med/Low) |
| --- | --- | --- | --- |
| **REQ-K01** | Inventory CRUD & Receipts | As a Stock Manager, I want to perform Add, Update, and Stock Out actions while attaching digital invoice/receipt references. | High |
| **REQ-K02** | Automated Critical Alerts | As a Stock Manager, I want the bot to broadcast automated notifications for 'Low Stock' or 'Out of Stock' items. | High |
| **REQ-K03** | Multi-Role Adjustment Reports | As a Stock Manager, I want any manual stock updates to trigger a sync report broadcasted instantly to Owner, Stock Managers, and Staff. | Medium |

---

## 4. Next Steps & Traceability

* [ ] Map features to technical sprint tasks (Laravel controllers/migrations + Telegram Bot API integration).
* [ ] Create the centralized SQL database schema mapping products to `Barcode` as the primary key.
* [ ] Prototype the barcode scanner parser inside the Telegram interface.
* [ ] Validate notification Webhooks for Low Stock alerts.