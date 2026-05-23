# User Stories and Feature Logic Map

# Smart-Stock Inventory Bot

---

# 1. User Registration Feature

## User Story

As a shop owner or staff member,  
I want to register automatically when I send `/start`,  
So that the system can recognize me and save my account information.

---

## Acceptance Criteria

- User sends `/start`
- System checks Telegram ID
- If user does not exist:
  - Create new account
  - Save user data into PostgreSQL
- If user exists:
  - Display welcome back message

---

## State Machine

```text
[Idle]
   |
   | User sends /start
   v
[Check User]
   |
   | User exists
   v
[Returning User]
   |
   | Send welcome back
   v
[Completed]

OR

[Check User]
   |
   | User not found
   v
[Create User]
   |
   | Save to database
   v
[New User Registered]
   |
   | Send welcome message
   v
[Completed]
```

---

# 2. Stock Checking Feature

## User Story

As a shop owner,  
I want to check product stock using Telegram,  
So that I can answer customer questions quickly.

---

## Acceptance Criteria

- User sends `/stock product_name`
- System searches inventory database
- Display stock quantity
- Display product status

---

## State Machine

```text
[Idle]
   |
   | User sends /stock
   v
[Validate Product]
   |
   | Product exists
   v
[Fetch Inventory]
   |
   | Retrieve stock data
   v
[Send Stock Result]
   |
   v
[Completed]

OR

[Validate Product]
   |
   | Product not found
   v
[Error State]
   |
   | Send product not found message
   v
[Completed]
```

---

# 3. Inventory Update Feature

## User Story

As a staff member,  
I want to update product quantity,  
So that inventory data stays accurate.

---

## Acceptance Criteria

- User sends `/update product quantity`
- System validates input
- Database updates stock quantity
- Bot confirms update success

---

## State Machine

```text
[Idle]
   |
   | User sends /update
   v
[Validate Input]
   |
   | Valid input
   v
[Update Database]
   |
   | Save new quantity
   v
[Send Success Message]
   |
   v
[Completed]

OR

[Validate Input]
   |
   | Invalid input
   v
[Error State]
   |
   | Send invalid format message
   v
[Completed]
```

---

# 4. Sales Recording Feature

## User Story

As a staff member,  
I want to record product sales,  
So that stock quantity decreases automatically.

---

## Acceptance Criteria

- User sends `/sell product quantity`
- System validates stock availability
- Reduce stock quantity
- Save transaction
- Display remaining stock

---

## State Machine

```text
[Idle]
   |
   | User sends /sell
   v
[Validate Product]
   |
   | Product exists
   v
[Check Stock]
   |
   | Enough stock
   v
[Reduce Inventory]
   |
   | Update database
   v
[Send Sale Confirmation]
   |
   v
[Completed]

OR

[Check Stock]
   |
   | Not enough stock
   v
[Insufficient Stock]
   |
   | Send warning message
   v
[Completed]
```

---

# 5. CRUD Dashboard Feature

## User Story

As an admin,  
I want to manage products from a dashboard,  
So that inventory can be maintained easily.

---

## Acceptance Criteria

- Admin can create product
- Admin can view product list
- Admin can update product
- Admin can delete product

---

## State Machine

```text
[Dashboard Open]
   |
   | Select Action
   v
[Create / Read / Update / Delete]
   |
   | Database operation success
   v
[Refresh Product List]
   |
   v
[Completed]

OR

[Database Error]
   |
   | Show error notification
   v
[Completed]
```

---

# 6. Authentication and Access Control

## User Story

As a system administrator,  
I want to control user roles,  
So that only authorized staff can manage inventory.

---

## Acceptance Criteria

- System checks user role
- Admin has full access
- Staff has limited access
- Unauthorized users denied

---

## State Machine

```text
[User Request]
   |
   | Check role
   v
[Authorization]
   |
   | Authorized
   v
[Access Granted]
   |
   v
[Feature Access]

OR

[Authorization]
   |
   | Unauthorized
   v
[Access Denied]
   |
   | Send warning message
   v
[Completed]
```

---

# Overall System Flow

```text
Telegram User
      ↓
Telegram Bot
      ↓
Node.js Backend
      ↓
Business Logic
      ↓
PostgreSQL Database
      ↓
Return Response
      ↓
Telegram User
```