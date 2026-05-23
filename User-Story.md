# User Stories with Persona, Technical Action, and Business Value

# Smart-Stock Inventory Bot

---

# 1. User Registration Feature

## User Story

### Persona Role
Shop Owner or Staff Member

### Technical Action
When the user sends `/start`, the Telegram bot captures the Telegram ID and checks PostgreSQL to determine whether the user already exists.

### Business Value
Allows the system to recognize users automatically and provide secure personalized access to inventory services.

---

## Logic Flow

```text
User sends /start
        ↓
Bot receives Telegram ID
        ↓
Check PostgreSQL database
        ↓
User exists?
   ├── Yes → Welcome back message
   └── No  → Register new user
                    ↓
             Save user data
                    ↓
             Send welcome message
```

---

# 2. Stock Checking Feature

## User Story

### Persona Role
Shop Owner

### Technical Action
The user sends `/stock product_name` and the backend retrieves inventory information from PostgreSQL.

### Business Value
Allows the owner to answer customer questions quickly without contacting shop staff manually.

---

## Logic Flow

```text
User sends /stock
        ↓
Validate product name
        ↓
Search inventory database
        ↓
Product found?
   ├── Yes → Return stock quantity
   └── No  → Return product not found
```

---

# 3. Inventory Update Feature

## User Story

### Persona Role
Shop Staff

### Technical Action
The user sends `/update product quantity` and the backend updates the product quantity in PostgreSQL.

### Business Value
Ensures inventory records remain accurate and updated in real time.

---

## Logic Flow

```text
User sends /update
        ↓
Validate input
        ↓
Update database quantity
        ↓
Save changes
        ↓
Return success message
```

---

# 4. Sales Recording Feature

## User Story

### Persona Role
Shop Staff

### Technical Action
The user sends `/sell product quantity` and the backend subtracts inventory quantity from PostgreSQL.

### Business Value
Automatically tracks product sales and prevents inventory inconsistencies.

---

## Logic Flow

```text
User sends /sell
        ↓
Validate product
        ↓
Check stock quantity
        ↓
Enough stock?
   ├── Yes → Reduce inventory
   │              ↓
   │        Save transaction
   │              ↓
   │        Return remaining stock
   │
   └── No  → Return insufficient stock
```

---

# 5. CRUD Dashboard Feature

## User Story

### Persona Role
Admin or Manager

### Technical Action
The admin manages products through a web dashboard connected to PostgreSQL using Create, Read, Update, and Delete operations.

### Business Value
Provides a centralized system for inventory management and reduces manual spreadsheet editing.

---

## Logic Flow

```text
Admin opens dashboard
        ↓
Select CRUD operation
        ↓
Process database action
        ↓
Refresh inventory table
        ↓
Display updated results
```

---

# 6. Authentication and Role Management

## User Story

### Persona Role
System Administrator

### Technical Action
The backend checks user roles before allowing inventory operations.

### Business Value
Protects inventory data and restricts unauthorized access.

---

## Logic Flow

```text
User sends request
        ↓
Check user role
        ↓
Authorized?
   ├── Yes → Allow access
   └── No  → Deny request
```