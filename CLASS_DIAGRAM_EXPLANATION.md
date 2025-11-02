# PrintCraft Services - Class Diagram Documentation

## Overview
This document provides a comprehensive explanation of the UML Class Diagram for the PrintCraft Services digital production platform.

## System Architecture

### 1. Core Domain Classes

#### Customer
**Responsibility:** Manages user accounts and authentication
- **Attributes:**
  - `customerId`: Unique identifier
  - `username`: Login credential
  - `password`: Encrypted authentication credential
  - `address`: Shipping/billing address
  - `paymentDetails`: Payment method information
  - `registrationDate`: Account creation timestamp

- **Methods:**
  - `register()`: Creates new customer account
  - `login()`: Authenticates user
  - `updateAccount()`: Modifies account information
  - `updateAddress()`: Updates shipping address
  - `updatePaymentDetails()`: Updates payment information
  - `createOrder()`: Initiates new order
  - `viewOrders()`: Retrieves order history

**Business Rules:**
- Every customer must have complete registration before placing orders
- Address and payment details are mandatory for order submission

---

#### Order
**Responsibility:** Central entity managing the complete order lifecycle
- **Attributes:**
  - `orderId`: Unique order identifier
  - `orderDate`: Order creation timestamp
  - `quantity`: Number of items to produce
  - `status`: Current order state (OrderStatus enum)
  - `totalAmount`: Calculated order cost

- **Methods:**
  - `validateOrder()`: Checks if all required data is present
  - `checkRequiredData()`: Verifies order and account completeness
  - `submit()`: Submits order for payment processing
  - `finalize()`: Marks order as ready for production
  - `placeOnHold()`: Suspends order due to quality issues
  - `notifyCustomer()`: Sends notifications to customer

**Business Rules:**
- Order cannot be submitted without complete customer data
- Payment must be authorized before finalization
- File quality must be approved before production

**State Transitions:**
```
DRAFT → PENDING_VALIDATION → AWAITING_PAYMENT → FINALIZED → IN_PRODUCTION → COMPLETED
                                      ↓
                              PAYMENT_FAILED
                                      ↓
                              (back to AWAITING_PAYMENT)
                                      
FINALIZED → ON_HOLD (if file quality fails)
```

---

#### Product (Abstract Class)
**Responsibility:** Base class for all product types
- **Attributes:**
  - `productId`: Unique product identifier
  - `productType`: Type enumeration (BOARD, SHEET, BINDER)
  - `materialQuality`: Quality level (STANDARD, PREMIUM, DELUXE)
  - `pricePerUnit`: Base price for single unit

- **Methods:**
  - `calculatePrice()`: Abstract method for price calculation
  - `getSpecifications()`: Returns product specifications

**Specialized Classes:**

##### Board
- **Additional Attributes:**
  - `dimensions`: Board size specifications
  - `thickness`: Material thickness

##### Sheet
- **Additional Attributes:**
  - `paperSize`: Standard paper size (A4, Letter, etc.)
  - `weight`: Paper weight (gsm)

##### Binder
- **Additional Attributes:**
  - `coverType`: RIGID or SOFT (BinderCoverType enum)
  - `ringSize`: Binding ring diameter
  - `capacity`: Number of sheets it can hold
- **Additional Methods:**
  - `setCoverType()`: Allows customer to choose cover type

**Design Pattern:** Template Method Pattern
- Base class defines structure, subclasses implement specific behavior

---

#### DigitalFile
**Responsibility:** Manages uploaded PDF files and quality validation
- **Attributes:**
  - `fileId`: Unique file identifier
  - `fileName`: Original file name
  - `fileFormat`: File type (PDF)
  - `uploadDate`: Upload timestamp
  - `fileSize`: File size in bytes
  - `status`: File state (FileStatus enum)
  - `rejectionReason`: Explanation if rejected

- **Methods:**
  - `upload()`: Handles file upload process
  - `validate()`: Performs comprehensive validation
  - `checkResolution()`: Verifies image resolution meets requirements
  - `checkFormat()`: Ensures correct file format
  - `checkLayoutAlignment()`: Validates layout specifications

**Business Rules:**
- Only PDF files are accepted
- File must pass quality checks before production
- Rejected files require customer to upload corrected version

---

### 2. Payment Processing

#### Payment
**Responsibility:** Manages payment transactions
- **Attributes:**
  - `paymentId`: Unique payment identifier
  - `amount`: Payment amount
  - `paymentDate`: Transaction timestamp
  - `status`: Payment state (PaymentStatus enum)
  - `transactionId`: External gateway transaction reference

- **Methods:**
  - `authorize()`: Requests payment authorization
  - `process()`: Completes payment transaction
  - `getStatus()`: Returns current payment status

**Payment Flow:**
```
PENDING → (sent to gateway) → AUTHORIZED → COMPLETED
                           ↓
                        DECLINED
```

---

#### FinancialGateway
**Responsibility:** External payment service integration
- **Attributes:**
  - `gatewayId`: Gateway identifier
  - `gatewayName`: Gateway service name
  - `apiEndpoint`: API connection URL

- **Methods:**
  - `authorizePayment()`: Validates and authorizes payment
  - `processTransaction()`: Executes payment transaction
  - `validatePaymentDetails()`: Checks payment information validity

**Integration Pattern:** Adapter/Gateway Pattern
- Abstracts external payment service communication

---

### 3. Production Management

#### ProductionOperator
**Responsibility:** Quality control and production approval
- **Attributes:**
  - `operatorId`: Unique operator identifier
  - `name`: Operator name
  - `employeeId`: Employee identification

- **Methods:**
  - `reviewOrder()`: Examines order for production readiness
  - `checkFileQuality()`: Validates digital file quality
  - `approveFile()`: Marks file as production-ready
  - `rejectFile()`: Rejects file with reason
  - `sendToProduction()`: Forwards approved order to production

**Quality Checks:**
1. Resolution verification
2. Format validation
3. Layout alignment check

---

#### ProductionSystem
**Responsibility:** Manages production workflow
- **Attributes:**
  - `systemId`: System identifier

- **Methods:**
  - `receiveOrder()`: Accepts finalized orders
  - `startProduction()`: Initiates production process
  - `trackProgress()`: Monitors production status
  - `completeProduction()`: Marks order as completed

---

### 4. Inventory Management

#### InventoryItem (Abstract Class)
**Responsibility:** Base class for inventory tracking
- **Attributes:**
  - `itemId`: Unique item identifier
  - `itemType`: Type enumeration (PAPER_STOCK, INK_CARTRIDGE)
  - `itemName`: Item description
  - `currentStock`: Current quantity in stock
  - `thresholdLevel`: Minimum stock level before replenishment
  - `unitPrice`: Cost per unit

- **Methods:**
  - `checkStockLevel()`: Verifies current stock status
  - `updateStock()`: Adjusts stock quantity
  - `isReplenishmentNeeded()`: Determines if reorder is required

**Specialized Classes:**

##### PaperStock
- **Additional Attributes:**
  - `paperType`: Type of paper
  - `weight`: Paper weight (gsm)
  - `color`: Paper color

##### InkCartridge
- **Additional Attributes:**
  - `inkColor`: Cartridge color
  - `capacity`: Ink volume
  - `cartridgeModel`: Model number

---

#### InventorySupervisor
**Responsibility:** Monitors inventory and ensures material availability
- **Attributes:**
  - `supervisorId`: Unique supervisor identifier
  - `name`: Supervisor name
  - `employeeId`: Employee identification

- **Methods:**
  - `monitorInventory()`: Continuously checks stock levels
  - `checkStockLevels()`: Returns items needing attention
  - `reviewReplenishmentRequests()`: Oversees reorder process

**Business Rules:**
- Production must never halt due to material shortage
- Proactive monitoring prevents stockouts

---

#### ReplenishmentRequest
**Responsibility:** Automatic stock replenishment system
- **Attributes:**
  - `requestId`: Unique request identifier
  - `requestDate`: Request creation timestamp
  - `quantity`: Amount to reorder
  - `urgency`: Priority level
  - `status`: Request state

- **Methods:**
  - `create()`: Generates new replenishment request
  - `send()`: Transmits request to supplier
  - `track()`: Monitors request fulfillment

**Automation Rule:**
- System automatically creates requests when `currentStock < thresholdLevel`

---

#### Supplier
**Responsibility:** External material providers
- **Attributes:**
  - `supplierId`: Unique supplier identifier
  - `supplierName`: Company name
  - `contactInfo`: Contact details
  - `address`: Supplier location
  - `supplierType`: Specialization (paper/ink)

- **Methods:**
  - `receiveReplenishmentRequest()`: Accepts reorder requests
  - `processOrder()`: Fulfills material order
  - `deliverMaterials()`: Ships materials to facility

---

## Relationships Explained

### 1. Association Relationships

#### Customer ↔ Order (1 to many)
- One customer can place multiple orders
- Each order belongs to exactly one customer
- **Multiplicity:** 1 customer → 0..* orders

#### Order → Product (Composition)
- Each order contains exactly one product
- Product cannot exist without an order
- **Multiplicity:** 1 order → 1 product
- **Type:** Composition (strong ownership)

#### Order → DigitalFile (1 to 1)
- Each order includes one digital file
- File is required for order processing
- **Multiplicity:** 1 order → 1 file

#### Order → Payment (1 to 1)
- Each order requires one payment
- Payment is mandatory for order finalization
- **Multiplicity:** 1 order → 1 payment

#### Payment → FinancialGateway (many to 1)
- Multiple payments processed through one gateway
- Gateway handles all payment authorizations
- **Multiplicity:** * payments → 1 gateway

#### ProductionOperator → Order (1 to many)
- One operator reviews multiple orders
- Each order reviewed by one operator
- **Multiplicity:** 1 operator → * orders

#### ProductionOperator → DigitalFile (1 to many)
- One operator checks multiple files
- Quality control responsibility
- **Multiplicity:** 1 operator → * files

#### InventorySupervisor → InventoryItem (1 to many)
- One supervisor monitors multiple items
- Comprehensive inventory oversight
- **Multiplicity:** 1 supervisor → * items

#### InventoryItem → ReplenishmentRequest (1 to many)
- One item can trigger multiple requests over time
- Automatic replenishment mechanism
- **Multiplicity:** 1 item → 0..* requests

#### ReplenishmentRequest → Supplier (many to 1)
- Multiple requests sent to one supplier
- Supplier specialization (paper or ink)
- **Multiplicity:** * requests → 1 supplier

---

### 2. Inheritance (Generalization)

#### Product Hierarchy
```
Product (abstract)
├── Board
├── Sheet
└── Binder
```
- **Purpose:** Code reuse and polymorphism
- **Pattern:** Template Method Pattern
- Common attributes/methods in base class
- Specialized behavior in subclasses

#### InventoryItem Hierarchy
```
InventoryItem (abstract)
├── PaperStock
└── InkCartridge
```
- **Purpose:** Unified inventory management
- Different material types with common tracking
- Specialized attributes per material type

---

### 3. Dependency Relationships

#### Enumerations (Type Safety)
- **Order uses:** ProductType, OrderStatus
- **Product uses:** MaterialQuality
- **Binder uses:** BinderCoverType
- **Payment uses:** PaymentStatus
- **DigitalFile uses:** FileStatus
- **InventoryItem uses:** InventoryItemType

**Benefits:**
- Type safety at compile time
- Clear state definitions
- Prevents invalid values

---

## Design Patterns Applied

### 1. Template Method Pattern
- **Location:** Product class hierarchy
- **Purpose:** Define algorithm structure in base class, allow subclasses to override specific steps
- **Implementation:** `calculatePrice()` method

### 2. State Pattern
- **Location:** Order status management
- **Purpose:** Allow object to alter behavior when internal state changes
- **Implementation:** OrderStatus enum with state transitions

### 3. Observer Pattern
- **Location:** Inventory monitoring
- **Purpose:** Automatic notification when stock falls below threshold
- **Implementation:** InventoryItem triggers ReplenishmentRequest

### 4. Strategy Pattern
- **Location:** Product pricing
- **Purpose:** Different pricing algorithms for different product types
- **Implementation:** Each product type has unique price calculation

### 5. Adapter/Gateway Pattern
- **Location:** FinancialGateway
- **Purpose:** Abstract external service integration
- **Implementation:** Gateway interface to payment service

---

## Business Process Flows

### Order Processing Flow
```
1. Customer logs in
2. Customer creates order
   - Selects product type
   - Specifies quantity
   - Chooses material quality
   - (If binder) Selects cover type
   - Uploads PDF file
3. System validates order data
   - Checks product specifications
   - Verifies customer address
   - Validates payment details
4. If data incomplete → Notify customer
5. If data complete → Submit order
6. System sends payment to FinancialGateway
7. Gateway authorizes payment
   - If declined → Notify customer
   - If approved → Finalize order
8. ProductionOperator reviews order
9. Operator checks file quality
   - Resolution check
   - Format validation
   - Layout alignment
10. If quality fails → Place on hold, notify customer
11. If quality passes → Send to production
12. ProductionSystem processes order
13. Order completed
```

### Inventory Replenishment Flow
```
1. InventorySupervisor monitors inventory
2. System checks stock levels continuously
3. When currentStock < thresholdLevel:
   - System creates ReplenishmentRequest
   - Request includes item details and quantity
4. Request sent to appropriate Supplier
   - Paper requests → Paper supplier
   - Ink requests → Ink supplier
5. Supplier receives and processes request
6. Supplier delivers materials
7. Stock updated in system
8. Production continues without interruption
```

---

## Key Business Rules

### Order Management
1. Customer must have complete account before ordering
2. All order data must be validated before submission
3. Payment must be authorized before production
4. File quality must be approved by operator

### Payment Processing
1. Payment authorization required for all orders
2. Failed payments prevent order finalization
3. Customer notified of payment issues

### Quality Control
1. All files must pass quality checks
2. Rejected files require customer resubmission
3. Orders on hold until quality issues resolved

### Inventory Management
1. Stock levels monitored continuously
2. Automatic replenishment when below threshold
3. Production must never halt due to material shortage
4. Separate suppliers for paper and ink

---

## Extensibility Considerations

### Adding New Product Types
1. Create new class extending Product
2. Implement `calculatePrice()` method
3. Add specific attributes
4. Update ProductType enumeration

### Adding New Material Types
1. Create new class extending InventoryItem
2. Add specific attributes
3. Update InventoryItemType enumeration
4. Configure supplier relationships

### Adding New Payment Gateways
1. Implement FinancialGateway interface
2. Configure gateway-specific settings
3. Update payment routing logic

---

## Conclusion

This class diagram provides a comprehensive object-oriented design for the PrintCraft Services platform. It incorporates:

- **Clear separation of concerns** (order management, payment, production, inventory)
- **Extensibility** through inheritance and polymorphism
- **Type safety** through enumerations
- **Business rule enforcement** through validation methods
- **Automation** for inventory management
- **Quality assurance** through operator review process

The design supports all specified requirements while maintaining flexibility for future enhancements.
