# User Stories with Mermaid Logic Flow

# Smart-Stock Inventory Bot

---

# 1. User Registration Feature

## Persona Role
Shop Owner or Staff Member

## Technical Action
The user sends `/start` and the bot checks PostgreSQL for an existing Telegram ID.

## Business Value
Allows automatic user registration and personalized access.

---

## Mermaid State Machine

```mermaid
stateDiagram-v2
    [*] --> ReceiveStartCommand

    ReceiveStartCommand --> CheckUserDatabase

    CheckUserDatabase --> ExistingUser : User Exists
    CheckUserDatabase --> NewUser : User Not Found

    ExistingUser --> WelcomeBackMessage
    WelcomeBackMessage --> [*]

    NewUser --> SaveUserData
    SaveUserData --> RegistrationSuccess
    RegistrationSuccess --> [*]
```

---

# 2. Stock Checking Feature

## Persona Role
Shop Owner

## Technical Action
The user sends `/stock product_name` and the system retrieves stock information from PostgreSQL.

## Business Value
Allows quick customer response without calling shop staff.

---

## Mermaid State Machine

```mermaid
stateDiagram-v2
    [*] --> ReceiveStockCommand

    ReceiveStockCommand --> ValidateProduct

    ValidateProduct --> ProductFound : Valid Product
    ValidateProduct --> ProductNotFound : Invalid Product

    ProductFound --> FetchInventory
    FetchInventory --> SendStockResult
    SendStockResult --> [*]

    ProductNotFound --> ErrorMessage
    ErrorMessage --> [*]
```

---

# 3. Inventory Update Feature

## Persona Role
Shop Staff

## Technical Action
The user sends `/update product quantity` to update inventory quantity in PostgreSQL.

## Business Value
Keeps inventory records accurate in real time.

---

## Mermaid State Machine

```mermaid
stateDiagram-v2
    [*] --> ReceiveUpdateCommand

    ReceiveUpdateCommand --> ValidateInput

    ValidateInput --> UpdateDatabase : Valid Input
    ValidateInput --> InvalidInput : Invalid Input

    UpdateDatabase --> SaveChanges
    SaveChanges --> SuccessMessage
    SuccessMessage --> [*]

    InvalidInput --> ErrorMessage
    ErrorMessage --> [*]
```

---

# 4. Sales Recording Feature

## Persona Role
Shop Staff

## Technical Action
The user sends `/sell product quantity` and the backend reduces inventory quantity.

## Business Value
Tracks sales automatically and prevents inventory inconsistency.

---

## Mermaid State Machine

```mermaid
stateDiagram-v2
    [*] --> ReceiveSellCommand

    ReceiveSellCommand --> ValidateProduct

    ValidateProduct --> CheckStock

    CheckStock --> EnoughStock : Stock Available
    CheckStock --> InsufficientStock : Low Stock

    EnoughStock --> ReduceInventory
    ReduceInventory --> SaveTransaction
    SaveTransaction --> SendConfirmation
    SendConfirmation --> [*]

    InsufficientStock --> WarningMessage
    WarningMessage --> [*]
```

---

# 5. CRUD Dashboard Feature

## Persona Role
Admin or Manager

## Technical Action
Admin manages inventory products through a web dashboard connected to PostgreSQL.

## Business Value
Provides centralized inventory management and easier product maintenance.

---

## Mermaid State Machine

```mermaid
stateDiagram-v2
    [*] --> OpenDashboard

    OpenDashboard --> SelectAction

    SelectAction --> CreateProduct
    SelectAction --> ReadProducts
    SelectAction --> UpdateProduct
    SelectAction --> DeleteProduct

    CreateProduct --> RefreshTable
    ReadProducts --> RefreshTable
    UpdateProduct --> RefreshTable
    DeleteProduct --> RefreshTable

    RefreshTable --> [*]
```

---

# 6. Authentication and Role Management

## Persona Role
System Administrator

## Technical Action
The backend validates user roles before allowing inventory actions.

## Business Value
Protects inventory data from unauthorized access.

---

## Mermaid State Machine

```mermaid
stateDiagram-v2
    [*] --> UserRequest

    UserRequest --> CheckRole

    CheckRole --> Authorized : Valid Role
    CheckRole --> Unauthorized : Invalid Role

    Authorized --> GrantAccess
    GrantAccess --> [*]

    Unauthorized --> DenyAccess
    DenyAccess --> [*]
```