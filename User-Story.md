# Telegram Bot: Inventory Management

This page outlines the core requirements, user stories, and acceptance criteria for the Inventory Management Telegram Bot. 

## Table of Contents
1. [Epic Overview](#epic-overview)
2. [Feature-Level User Stories](#feature-level-user-stories)
   * [1. View Stock Levels](#1-view-stock-levels)
   * [2. Update Stock Quantities](#2-update-stock-quantities)
   * [3. Add a New Product](#3-add-a-new-product)
   * [4. Low Stock Alerts](#4-low-stock-alerts)
   * [5. Access Control & Security](#5-access-control--security)
3. [Acceptance Criteria](#acceptance-criteria)

---

## Epic Overview
**As a** small business owner or warehouse manager,  
**I want** to use a Telegram bot to interact with my inventory database,  
**So that** I can check stock, update quantities, and receive alerts instantly from my phone without opening a dedicated app or logging into a desktop dashboard.

---

## Feature-Level User Stories

### 1. View Stock Levels
**User Story:** As an authorized user, I want to query the stock level of a specific item by typing its name or SKU, so that I can quickly tell a customer if an item is available.

* **Commands:** 
  * `/check [SKU]`
  * `/search [Item Name]`
* **Expected Output:** 
  > 📦 **Item:** Coffee Beans (SKU: CB-01)  
  > 📊 **Current Stock:** 45 units  
  > 📍 **Location:** Shelf 3

### 2. Update Stock Quantities
**User Story:** As an authorized user, I want to add or remove stock directly in the chat, so that I can log incoming shipments or outgoing sales immediately.

* **Commands:** 
  * `/add [SKU] [Quantity]`
  * `/remove [SKU] [Quantity]`
* **Expected Output:** 
  > ✅ Added 10 units to Coffee Beans. New total: 55 units.

### 3. Add a New Product
**User Story:** As a manager, I want to add a brand new product to the system through a conversational flow, so that I don't have to wait until I'm at my computer to register new inventory.

* **Command:** `/newitem`
* **Flow:** Triggers a step-by-step prompt asking for Name, SKU, Category, and Initial Quantity.
* **Expected Output:** 
  > ✅ New item 'Espresso Cups' (SKU: EC-02) saved with 20 units.

### 4. Low Stock Alerts
**User Story:** As a manager, I want the bot to proactively message me when an item falls below its minimum threshold, so that I can reorder before we run out completely.

* **Trigger:** System detects `Current Stock < Minimum Threshold`.
* **Expected Output (Push Notification):** 
  > ⚠️ **Low Stock Alert:** Coffee Beans (SKU: CB-01) is down to 5 units! (Minimum required: 10).

### 5. Access Control & Security
**User Story:** As a business owner, I want the bot to only respond to approved Telegram User IDs, so that unauthorized people cannot view or manipulate my inventory data.

* **Implementation details:** The bot middleware must intercept all incoming messages and check the `chat_id` or `user_id` against a whitelist database table before passing the command to the handler.

---

## Acceptance Criteria

| Feature | Scenario | Acceptance Criteria (Given / When / Then) |
| :--- | :--- | :--- |
| **Search** | Item exists | **Given** I am authorized, **When** I type `/check 123`, **Then** I see the item details and current stock. |
| **Search** | Item missing | **Given** I am authorized, **When** I type `/check 999`, **Then** the bot replies "SKU 999 not found." |
| **Update** | Negative stock | **Given** I have 5 units, **When** I type `/remove 123 10`, **Then** the bot warns "Insufficient stock. Only 5 remaining." |
| **Security** | Unauthorized user | **Given** my Telegram ID is not in the DB, **When** I type `/check 123`, **Then** the bot replies "Access Denied" or ignores the message. |