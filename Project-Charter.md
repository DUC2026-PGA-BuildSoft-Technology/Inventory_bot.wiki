# Project Charter (Revised Week 5)

## 1. Problem Statement

The selected SME is a wholesale garment or electronics shop in Orussey Market. The shop owner is often outside the store and cannot directly check inventory availability.

When customers ask about products such as “Red XL Shirt” or electronic accessories, the owner must contact shop staff to manually check physical stock on the shelf. This process wastes time, slows customer response, and creates inventory communication problems.

The business needs a Telegram bot because Telegram is already widely used by both the owner and staff for daily communication. A Telegram bot is faster, cheaper, and easier to access compared to building a full mobile application or e-commerce website.

The Smart-Stock Inventory Bot solves this problem by allowing the owner and staff to check and manage inventory directly through Telegram commands.

---

## 2. Project Objectives (SMART)

### Specific
The bot will:
* Check product stock in real time
* Update inventory quantity
* Record product sales
* Manage inventory through a CRUD dashboard
* Connect Telegram with Google Sheets using Node.js

### Measurable
The project will be considered successful if:
* The bot responds within 5 seconds
* The system handles at least 10 concurrent users
* Inventory updates correctly in Google Sheets
* CRUD dashboard performs Create, Read, Update, and Delete operations successfully
* The Telegram bot processes all 3 core commands without errors

### Achievable
The team will use:
* Node.js backend
* Telegram Bot API
* Google Sheets API
* Render cloud hosting
* Simple HTML, CSS, and JavaScript dashboard

The project scope is small enough to complete within the remaining 7 weeks.

### Relevant
The solution directly solves the SME’s inventory communication problem by removing the need for manual phone calls between the owner and staff.

### Time-bound
The project will be completed, tested, and demonstrated by Week 12 of the semester.

---

## 3. Scope Boundaries

### In-Scope (Features We WILL Build)

#### Telegram Bot Features
* `/stock` command for checking inventory
* `/update` command for updating stock quantity
* `/sell` command for recording sales

#### Dashboard Features
* Product CRUD management
* Product search functionality
* Low stock warning display
* Inventory table display

#### Backend Features
* Telegram Bot API integration
* Google Sheets API integration
* Express.js REST API
* Render deployment

---

### Out-of-Scope (Features We Will NOT Build)

* Credit card or online payment processing
* AI chatbot functionality
* Mobile application development
* Multi-language support
* Barcode scanner hardware integration
* Advanced analytics system
* SMS notification system
* Multi-store inventory synchronization

---

## 4. Technical Constraints

| Category | Constraint |
| :--- | :--- |
| Budget | Less than $5,000 |
| Platform | Telegram Bot API |
| Backend | Node.js with Express.js |
| Database | Google Sheets API |
| Hosting | Render |
| Frontend | HTML, CSS, JavaScript |
| Deployment Deadline | Week 12 |
| Version Control | GitHub Repository |
| Collaboration Method | Agile Sprint Workflow |