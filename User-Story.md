# Telegram Inventory Management Bot 📦

## Project Overview
A Telegram-based inventory management and Point of Sale (POS) bot designed to streamline operations across 3 retail branches. The bot replaces manual stock counting by allowing staff to check real-time inventory, process sales, and automate stock deductions directly from Telegram.

## Target Audience
* **Store Owners:** To monitor daily sales and overall inventory health.
* **Staff / Cashiers:** To quickly verify stock availability for customers and process transactions.

## Core Features
* **Real-Time Stock Inquiry:** Staff can scan or input a product's barcode to instantly check remaining stock levels without leaving the sales floor.
* **Automated Stock Deduction:** When a sale is logged, the system automatically deducts the sold quantity from the central database to maintain accurate inventory.
* **CRUD Operations:** Authorized staff can Add, Edit, and Track product details.
* **Multi-Language Support:** The bot interface supports both **English** and **Khmer**, with database entry fully supporting Latin characters.

## Product Data Model
Each item in the database will track the following attributes:
* `Item Name`
* `Category` (e.g., Glasses, Shoes, Pants)
* `Barcode / SKU` (Primary Key for quick scanning)
* `Price`
* `Current Quantity`

## Reporting & Analytics
* **Daily Sales Reports:** Automated summaries generated at the end of each day.
* **Report Data Points:** 
  * Total items sold.
  * Breakdown of sales by category.
  * Total revenue generated.

## Current Pain Points Addressed
* Eliminates the need for manual, physical stock counting.
* Reduces customer wait times by providing instant stock availability answers.
* Centralizes inventory data across all 3 branch locations.