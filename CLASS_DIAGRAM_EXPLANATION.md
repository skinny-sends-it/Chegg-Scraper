# PrintCraft Services - Class Diagram Documentation

## Overview
This class diagram represents the complete PrintCraft Services digital production platform, modeling the entire workflow from customer registration through order placement, payment processing, production, and inventory management.

## Main Components

### 1. Customer Management
**Customer Class**
- Attributes: customerId, username, password, address, paymentDetails
- Responsibilities: Account registration, login, order placement, file uploads
- Relationship: One customer can place multiple orders (1 to many)

### 2. Order Management
**Order Class**
- Attributes: orderId, orderDate, quantity, material, status
- Business Logic:
  - Verifies all required data before submission
  - Notifies customer of missing information
  - Tracks order through various states (OrderStatus enum)
- Relationships:
  - Belongs to one Customer
  - Contains exactly one Product
  - Includes one DigitalFile
  - Has one Payment
  - May generate one ProductionOrder

**OrderStatus Enum**: INITIATED, PENDING_DATA, SUBMITTED, PAYMENT_AUTHORIZED, FINALIZED, ON_HOLD, IN_PRODUCTION

### 3. Product Hierarchy
**Abstract Product Class** (Base class)
- Common attributes: productId, productType, basePrice
- Subclasses:
  1. **VisualBoard**: dimensions, finish
  2. **InfoSheet**: paperSize, colorMode
  3. **Binder**: coverType (RIGID/SOFT enum), ringSize, capacity

### 4. Digital File Management
**DigitalFile Class**
- Attributes: fileId, fileName, fileFormat, uploadDate, fileSize
- Requirements: Must be PDF format
- Quality checks performed during production review

### 5. Payment Processing
**Payment Class**
- Attributes: paymentId, amount, paymentDate, status
- Status tracking via PaymentStatus enum

**FinancialGateway Class**
- Handles payment authorization
- Sends approval/rejection notifications
- Multiple payments can be processed through one gateway

**PaymentStatus Enum**: PENDING, AUTHORIZED, FAILED, COMPLETED

### 6. Production Management
**ProductionOrder Class**
- Attributes: productionId, orderId, productionDate, qualityStatus
- Generated from finalized orders
- Can be placed on hold if quality issues arise

**ProductionOperator Class**
- Attributes: operatorId, name, specialization
- Responsibilities:
  - Reviews production orders
  - Performs quality checks on uploaded files
  - Approves or rejects files for production
- One operator can review multiple production orders

**FileQualityCheck Class**
- Validates: resolution, format, layout alignment
- Each production order undergoes one quality check
- Links to the DigitalFile being validated

**QualityStatus Enum**: PENDING_REVIEW, APPROVED, REJECTED, ON_HOLD

### 7. Inventory Management
**Abstract InventoryItem Class** (Base class)
- Common attributes: itemId, itemName, currentStock, minimumThreshold, unitPrice
- Key method: isBelowThreshold() triggers automatic replenishment
- Subclasses:
  1. **PaperStock**: paperType, weight, color
  2. **InkCartridge**: inkColor, cartridgeType, volume

**InventorySupervisor Class**
- Attributes: supervisorId, name, contactInfo
- Responsibilities:
  - Monitors all inventory items
  - Ensures production continuity
  - Triggers replenishment when needed

**ReplenishmentRequest Class**
- Attributes: requestId, requestDate, quantity, urgency, status
- Automatically issued when stock falls below threshold
- Sent to appropriate supplier

**Supplier Class**
- Attributes: supplierId, name, contactInfo, supplierType
- SupplierType: PAPER_SUPPLIER or INK_SUPPLIER
- Receives and processes replenishment requests

**RequestStatus Enum**: ISSUED, SENT, ACKNOWLEDGED, FULFILLED

## Key Business Rules

1. **Pre-Order Requirements**:
   - Customer must have complete account information (address, payment details)
   - Order must specify: product type, quantity, material
   - Digital file (PDF) must be uploaded

2. **Order Verification Flow**:
   - System checks for complete data
   - Notifies customer if information is missing
   - Only complete orders proceed to payment

3. **Payment Authorization**:
   - Payment sent to FinancialGateway
   - If successful: order finalized and sent to production
   - If failed: customer notified to correct payment information

4. **Production Quality Control**:
   - Operator reviews file quality (resolution, format, layout)
   - Non-compliant files: order placed on hold
   - Customer must submit corrected version

5. **Automatic Inventory Management**:
   - System monitors stock levels continuously
   - Automatic replenishment requests when below threshold
   - Requests routed to correct supplier type (paper/ink)

## Relationships and Multiplicities

| From | To | Multiplicity | Type |
|------|-----|--------------|------|
| Customer | Order | 1 to many | Association |
| Order | Product | 1 to 1 | Composition |
| Order | DigitalFile | 1 to 1 | Association |
| Order | Payment | 1 to 1 | Association |
| Payment | FinancialGateway | many to 1 | Association |
| Order | ProductionOrder | 1 to 0..1 | Association |
| ProductionOperator | ProductionOrder | 1 to many | Association |
| ProductionOrder | FileQualityCheck | 1 to 1 | Association |
| InventorySupervisor | InventoryItem | 1 to many | Association |
| InventoryItem | ReplenishmentRequest | 1 to many | Association |
| ReplenishmentRequest | Supplier | many to 1 | Association |

## Design Patterns Applied

1. **Inheritance**: Product hierarchy, InventoryItem hierarchy
2. **Composition**: Order contains Product
3. **Enumeration**: Status tracking throughout the system
4. **Abstraction**: Abstract classes for extensibility

## To Generate the Diagram

Use PlantUML to render the diagram:
```bash
java -jar plantuml.jar printcraft_class_diagram.puml
```

Or use an online PlantUML editor: http://www.plantuml.com/plantuml/

## File Information
- Diagram file: `printcraft_class_diagram.puml`
- Total classes: 16
- Enums: 6
- Abstract classes: 2
