# Retail E-Commerce Business Documentation

## 1. Purpose and Scope

This document describes the business operations of a retail e-commerce platform that connects customers with products through online and multi-channel sales. It covers the complete lifecycle from customer registration and product cataloging through order placement, payment processing, and shipment fulfillment. The platform supports revenue analysis, customer segmentation, inventory management, and fulfillment operations across multiple sales channels.

## 2. Business Overview

The business operates a retail e-commerce platform managing eight core areas: customers who register and purchase; orders that capture purchase transactions; order items that detail individual products within each order; products organized into hierarchical categories; payments that settle financial obligations; shipments that fulfill physical delivery; and category summaries that support performance analysis. The platform tracks the complete journey from customer interaction through product selection, payment collection, and delivery confirmation.

```mermaid
flowchart LR
    Customer[Customer]
    Order[Order]
    OrderItem[Order Item]
    Product[Product]
    ProductCategory[Product Category]
    Payment[Payment]
    Shipment[Shipment]
    
    Customer -->|"places many"| Order
    Order -->|"is placed by exactly one"| Customer
    Order -->|"contains many"| OrderItem
    OrderItem -->|"belongs to exactly one"| Order
    OrderItem -->|"refers to exactly one"| Product
    Product -->|"appears in many"| OrderItem
    Product -->|"is classified in exactly one"| ProductCategory
    ProductCategory -->|"classifies many"| Product
    Payment -->|"settles exactly one"| Order
    Order -->|"is paid by many"| Payment
    Shipment -->|"delivers exactly one"| Order
    Order -->|"is fulfilled by many"| Shipment
    ProductCategory -->|"has parent at most one"| ProductCategory
    ProductCategory -->|"has child many"| ProductCategory
```

**Diagram 1.** Overview knowledge graph showing all core entities and their relationships in the retail e-commerce domain.

**Legend:**
- Solid border = supported by ontology
- Dashed orange border = inferred, needs confirmation

## 3. Business Processes

### 3.1 Order Placement and Processing

**Purpose:** Convert customer product selection into a confirmed order ready for fulfillment.

**Trigger:** [Inferred] Customer initiates checkout with selected products.

**Participants:**
- Customer
- [Inferred] Sales Channel System
- [Inferred] Order Management

**Steps:**
1. Customer selects products and quantities for purchase. [Inferred]
2. Customer provides shipping destination and confirms order details. [Inferred]
3. Sales Channel System creates order record with customer reference. [Inferred]
4. Order Management creates order item records for each product. [Inferred]

**Outcome:** Confirmed order with line items recorded and ready for payment and shipment.

**Rules:**
- An order must be placed by exactly one customer.
- An order must contain at least one order item.
- Each order item must refer to exactly one product.
- A product must be classified in exactly one product category.

```mermaid
flowchart TB
    classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
    
    Start((" ")) --> A1
    
    subgraph L1["Customer"]
        A1["Select products and quantities"]:::inferred
        A2["Provide shipping destination"]:::inferred
    end
    
    subgraph L2["Sales Channel System (inferred)"]
        B1["Create order record"]:::inferred
    end
    
    subgraph L3["Order Management (inferred)"]
        C1["Create order item records"]:::inferred
    end
    
    A1 --> A2
    A2 --> B1
    B1 --> C1
    C1 --> End(((" ")))
```

**Diagram 2.** Order Placement and Processing swimlane diagram showing how customers select products and the system creates order records with line items.

```mermaid
flowchart LR
    Customer[Customer]
    Order[Order]
    OrderItem[Order Item]
    Product[Product]
    ProductCategory[Product Category]
    
    Customer -->|"1. places many"| Order
    Order -->|"2. contains many"| OrderItem
    OrderItem -->|"3. refers to exactly one"| Product
    Product -->|"4. is classified in exactly one"| ProductCategory
```

**Diagram 3.** Path graph showing how to trace from a customer through their orders to the product categories they have purchased from.

| Path | Business question | Route |
|------|-------------------|-------|
| Customer Purchase History by Product Category | What product categories has a customer purchased from, and through which specific orders and products? | Customer → places → Order → contains → Order Item → refers to → Product → is classified in → Product Category |

**Illustrative example (not from the ontology):**
A customer browses the Electronics category and adds a laptop and a mouse to their cart. At checkout, they provide a shipping address in New York. The system creates an order linked to the customer with two order items: one for the laptop and one for the mouse, each referencing the respective product.

---

### 3.2 Payment Processing

**Purpose:** Collect and confirm payment for a placed order.

**Trigger:** [Inferred] Order is confirmed and ready for payment.

**Participants:**
- Customer
- [Inferred] Payment Gateway
- [Inferred] Payment Processing

**Steps:**
1. Customer selects payment method and provides payment details. [Inferred]
2. Payment Gateway processes payment transaction through selected gateway. [Inferred]
3. [Inferred] Decision: Is payment successful?
   - If yes: continue to step 4
   - If no: return to step 1 for retry [Inferred]
4. Payment Processing records payment with transaction reference and status. [Inferred]
5. Payment Processing updates payment status based on gateway response. [Inferred]

**Outcome:** Payment transaction settled and order marked as paid.

**Rules:**
- Each payment settles exactly one order.
- An order may be paid by many payment transactions.

```mermaid
flowchart TB
    classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
    
    Start((" ")) --> A1
    
    subgraph L1["Customer"]
        A1["Select payment method"]:::inferred
    end
    
    subgraph L2["Payment Gateway (inferred)"]
        B1["Process payment transaction"]:::inferred
    end
    
    subgraph L3["Payment Processing (inferred)"]
        C1["Record payment with reference"]:::inferred
        C2["Update payment status"]:::inferred
    end
    
    A1 --> B1
    B1 --> D{"Payment successful?"}:::inferred
    D -->|"Yes"| C1
    D -->|"No"| A1
    C1 --> C2
    C2 --> End(((" ")))
```

**Diagram 4.** Payment Processing swimlane diagram showing the payment collection flow with a decision point for payment success or failure.

```mermaid
flowchart LR
    Payment[Payment]
    Order[Order]
    Customer[Customer]
    
    Payment -->|"1. settles exactly one"| Order
    Order -->|"2. is placed by exactly one"| Customer
```

**Diagram 5.** Path graph showing how to trace a payment transaction back to the customer who made it.

| Path | Business question | Route |
|------|-------------------|-------|
| Payment to Customer Attribution | Which customer made a payment, and what did they order? | Payment → settles → Order → is placed by → Customer |

**Illustrative example (not from the ontology):**
A customer completes an order and chooses to pay with a credit card. The payment gateway processes the transaction and returns a success response. The system records the payment with the transaction reference from the gateway and updates the payment status to Settled.

---

### 3.3 Order Fulfillment and Shipment

**Purpose:** Pick, pack, and ship ordered products to the customer.

**Trigger:** [Inferred] Order is paid and ready for fulfillment.

**Participants:**
- [Inferred] Warehouse Operations
- [Inferred] Shipping Carrier
- [Inferred] Fulfillment Management

**Steps:**
1. Warehouse Operations retrieves products based on order items. [Inferred]
2. Warehouse Operations packages products for shipment. [Inferred]
3. Fulfillment Management creates shipment record with carrier and tracking number. [Inferred]
4. Shipping Carrier dispatches shipment and updates status. [Inferred]
5. Shipping Carrier delivers shipment to customer destination. [Inferred]

**Outcome:** Shipment delivered to customer with tracking confirmation.

**Rules:**
- Each shipment delivers exactly one order.
- An order may be fulfilled by many shipments.

```mermaid
flowchart TB
    classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
    
    Start((" ")) --> A1
    
    subgraph L1["Warehouse Operations (inferred)"]
        A1["Retrieve products based on order items"]:::inferred
        A2["Package products for shipment"]:::inferred
    end
    
    subgraph L2["Fulfillment Management (inferred)"]
        B1["Create shipment record with tracking"]:::inferred
    end
    
    subgraph L3["Shipping Carrier (inferred)"]
        C1["Dispatch shipment and update status"]:::inferred
        C2["Deliver shipment to customer"]:::inferred
    end
    
    A1 --> A2
    A2 --> B1
    B1 --> C1
    C1 --> C2
    C2 --> End(((" ")))
```

**Diagram 6.** Order Fulfillment and Shipment swimlane diagram showing the warehouse picking, packing, and carrier delivery process.

```mermaid
flowchart LR
    Order[Order]
    OrderItem[Order Item]
    Product[Product]
    Shipment[Shipment]
    
    Order -->|"1. contains many"| OrderItem
    OrderItem -->|"2. refers to exactly one"| Product
    Order -->|"3. is fulfilled by many"| Shipment
```

**Diagram 7.** Path graph showing the connection between what was ordered (products) and how it was delivered (shipment).

| Path | Business question | Route |
|------|-------------------|-------|
| Order Fulfillment Chain | For a given order, what products were purchased, and how was the order shipped to the customer? | Order → contains → Order Item → refers to → Product; Order → is fulfilled by → Shipment |

**Illustrative example (not from the ontology):**
After payment is confirmed, warehouse staff receive a picking list showing the laptop and mouse from the order. They retrieve both items from inventory, package them together, and hand the package to UPS. The system creates a shipment record with the UPS tracking number and updates the status as the carrier scans the package at dispatch and delivery.

---

## 4. Business Entities

### 4.1 Customer

**What it is:** A registered individual who interacts with the retail platform, maintaining demographic and contact information for order placement and communication.

**Why it matters:** Customers are the source of all revenue and the target of marketing and retention efforts. Understanding customer behavior, preferences, and segmentation enables targeted campaigns and personalized experiences.

**What it connects to:**
- Customer places many Orders
- Order is placed by exactly one Customer

**Which processes use it:**
- Order Placement and Processing
- Payment Processing (via Order)

```mermaid
flowchart LR
    Customer[Customer]
    Order[Order]
    
    Customer -->|"places many"| Order
    Order -->|"is placed by exactly one"| Customer
```

**Diagram 8.** Neighbourhood graph for Customer showing all entities directly connected to customers.

---

### 4.2 Order

**What it is:** A purchase transaction capturing what a customer wants to buy, where it should be shipped, and the total financial value including discounts, taxes, and fees.

**Why it matters:** Orders represent the primary revenue-generating events and drive all downstream fulfillment activities. They are the central hub connecting customers, products, payments, and shipments.

**What it connects to:**
- Order is placed by exactly one Customer
- Customer places many Orders
- Order contains many Order Items
- Order Item belongs to exactly one Order
- Order is paid by many Payments
- Payment settles exactly one Order
- Order is fulfilled by many Shipments
- Shipment delivers exactly one Order

**Which processes use it:**
- Order Placement and Processing
- Payment Processing
- Order Fulfillment and Shipment

```mermaid
flowchart LR
    Customer[Customer]
    Order[Order]
    OrderItem[Order Item]
    Payment[Payment]
    Shipment[Shipment]
    
    Order -->|"is placed by exactly one"| Customer
    Customer -->|"places many"| Order
    Order -->|"contains many"| OrderItem
    OrderItem -->|"belongs to exactly one"| Order
    Order -->|"is paid by many"| Payment
    Payment -->|"settles exactly one"| Order
    Order -->|"is fulfilled by many"| Shipment
    Shipment -->|"delivers exactly one"| Order
```

**Diagram 9.** Neighbourhood graph for Order showing all entities directly connected to orders.

---

### 4.3 Order Item

**What it is:** A line within an order specifying a particular product, how many units are wanted, the price per unit, any discount applied, and the resulting line value.

**Why it matters:** Order items provide the granular product-level detail needed for inventory management, product performance analysis, and revenue attribution. They link orders to specific products.

**What it connects to:**
- Order Item belongs to exactly one Order
- Order contains many Order Items
- Order Item refers to exactly one Product
- Product appears in many Order Items

**Which processes use it:**
- Order Placement and Processing
- Order Fulfillment and Shipment

```mermaid
flowchart LR
    Order[Order]
    OrderItem[Order Item]
    Product[Product]
    
    OrderItem -->|"belongs to exactly one"| Order
    Order -->|"contains many"| OrderItem
    OrderItem -->|"refers to exactly one"| Product
    Product -->|"appears in many"| OrderItem
```

**Diagram 10.** Neighbourhood graph for Order Item showing all entities directly connected to order items.

---

### 4.4 Product

**What it is:** A sellable item in the catalog with a unique SKU, descriptive information, pricing, brand association, category classification, and inventory availability.

**Why it matters:** Products are what customers purchase and represent the inventory assets that generate revenue. Product performance drives merchandising, pricing, and inventory decisions.

**What it connects to:**
- Product appears in many Order Items
- Order Item refers to exactly one Product
- Product is classified in exactly one Product Category
- Product Category classifies many Products

**Which processes use it:**
- Order Placement and Processing
- Order Fulfillment and Shipment

```mermaid
flowchart LR
    Product[Product]
    OrderItem[Order Item]
    ProductCategory[Product Category]
    
    Product -->|"appears in many"| OrderItem
    OrderItem -->|"refers to exactly one"| Product
    Product -->|"is classified in exactly one"| ProductCategory
    ProductCategory -->|"classifies many"| Product
```

**Diagram 11.** Neighbourhood graph for Product showing all entities directly connected to products.

---

### 4.5 Product Category

**What it is:** A classification grouping for products that can be organized hierarchically with parent-child relationships, enabling multi-level product organization and reporting.

**Why it matters:** Categories enable product organization, navigation, merchandising strategy, and performance analysis at different levels of aggregation. Category managers can evaluate performance from individual products through subcategories to parent categories.

**What it connects to:**
- Product Category classifies many Products
- Product is classified in exactly one Product Category
- Product Category has parent at most one Product Category
- Product Category has child many Product Categories

**Which processes use it:**
- Order Placement and Processing (via Product)

```mermaid
flowchart LR
    ProductCategory[Product Category]
    Product[Product]
    PC2[Product Category]
    
    ProductCategory -->|"classifies many"| Product
    Product -->|"is classified in exactly one"| ProductCategory
    ProductCategory -->|"has parent at most one"| PC2
    ProductCategory -->|"has child many"| PC2
    PC2 -->|"has parent at most one"| ProductCategory
    PC2 -->|"has child many"| ProductCategory
```

**Diagram 12.** Neighbourhood graph for Product Category showing the hierarchical self-relationship and connection to products.

---

### 4.6 Payment

**What it is:** A financial transaction that settles an order using a specific payment method and gateway, recording the amount paid, currency, transaction reference, and completion timestamp.

**Why it matters:** Payments convert orders into actual cash flow and confirm revenue recognition. Understanding payment behavior, method preferences, and timing is critical for cash flow management and customer analysis.

**What it connects to:**
- Payment settles exactly one Order
- Order is paid by many Payments

**Which processes use it:**
- Payment Processing

```mermaid
flowchart LR
    Payment[Payment]
    Order[Order]
    
    Payment -->|"settles exactly one"| Order
    Order -->|"is paid by many"| Payment
```

**Diagram 13.** Neighbourhood graph for Payment showing all entities directly connected to payments.

---

### 4.7 Shipment

**What it is:** A physical delivery of an order's products through a carrier, tracked by a tracking number and recording dispatch and delivery timestamps along with destination details.

**Why it matters:** Shipments fulfill the customer's order and directly impact customer satisfaction and delivery performance metrics. Tracking shipment timing and carrier performance is essential for operational excellence.

**What it connects to:**
- Shipment delivers exactly one Order
- Order is fulfilled by many Shipments

**Which processes use it:**
- Order Fulfillment and Shipment

```mermaid
flowchart LR
    Shipment[Shipment]
    Order[Order]
    
    Shipment -->|"delivers exactly one"| Order
    Order -->|"is fulfilled by many"| Shipment
```

**Diagram 14.** Neighbourhood graph for Shipment showing all entities directly connected to shipments.

---

### 4.8 Category Summary

**What it is:** A pre-computed aggregation of category data that improves performance for category-level analysis.

**Why it matters:** Category summaries enable faster reporting and analysis of category performance without repeatedly processing detailed transaction data, supporting responsive business intelligence.

**What it connects to:**
No direct relationships to other entities are defined in the ontology.

**Which processes use it:**
Not directly used in the defined processes; supports analytical queries.

---

## 5. How It All Fits Together

Start with a **Customer**. The customer places many **Orders**, each of which is placed by exactly one customer. An order contains many **Order Items**, and each order item belongs to exactly one order. Each order item refers to exactly one **Product**, and a product appears in many order items. Each product is classified in exactly one **Product Category**, and a product category classifies many products. A product category has parent at most one product category, forming a hierarchy, and has child many product categories.

An order is paid by many **Payments**, and each payment settles exactly one order. This links the commercial transaction to financial settlement. An order is fulfilled by many **Shipments**, and each shipment delivers exactly one order. This connects the purchase to physical delivery.

Following the complete order-to-cash cycle: a customer places an order containing order items that refer to products. The order is paid by payments that settle the financial obligation. The order is fulfilled by shipments that deliver the products to the customer's destination. This end-to-end flow traces from customer intent through product selection, payment collection, and delivery confirmation.

```mermaid
flowchart LR
    Customer[Customer]
    Order[Order]
    OrderItem[Order Item]
    Payment[Payment]
    Shipment[Shipment]
    
    Customer -->|"1. places many"| Order
    Order -->|"2. contains many"| OrderItem
    Order -->|"3. is paid by many"| Payment
    Order -->|"4. is fulfilled by many"| Shipment
```

**Diagram 15.** Path graph showing the complete revenue cycle from customer order through product selection, payment, and delivery.

| Path | Business question | Route |
|------|-------------------|-------|
| Complete Order-to-Cash Cycle | For a customer's order, what products were purchased, how was payment received, and how was delivery completed? | Customer → places → Order → contains → Order Item; Order → is paid by → Payment; Order → is fulfilled by → Shipment |

For category performance analysis: a product category has child many product categories, allowing hierarchical rollup. Each child category classifies many products, and each product appears in many order items. This path allows the business to roll up sales performance from individual products through subcategories to parent categories.

```mermaid
flowchart LR
    PC1[Product Category]
    PC2[Product Category]
    Product[Product]
    OrderItem[Order Item]
    
    PC1 -->|"1. has child many"| PC2
    PC2 -->|"2. classifies many"| Product
    Product -->|"3. appears in many"| OrderItem
```

**Diagram 16.** Path graph showing how to roll up sales performance from products through subcategories to parent categories.

| Path | Business question | Route |
|------|-------------------|-------|
| Product Category Hierarchy Performance | How do parent categories perform based on their child categories and the products within them? | Product Category → has child → Product Category → classifies → Product → appears in → Order Item |

---

## 6. Business Rules and Policies

**Customer and Order Rules:**
- An order must be placed by exactly one customer. This ensures every purchase transaction is attributed to a specific customer for revenue tracking and customer analysis.
- A customer places many orders. This supports customer lifetime value analysis and purchase history tracking.

**Order Composition Rules:**
- An order must contain at least one order item. This ensures every order has actual products being purchased.
- Each order item must belong to exactly one order. This maintains clear order structure and prevents line items from being shared across multiple orders.
- Each order item must refer to exactly one product. This ensures clear product attribution for inventory and revenue analysis.

**Product Organization Rules:**
- A product must be classified in exactly one product category. This ensures consistent product organization and prevents ambiguous category assignments.
- A product category may have at most one parent category. This maintains a clean hierarchical tree structure for category organization.

**Financial Settlement Rules:**
- Each payment settles exactly one order. This ensures clear payment-to-order attribution for financial reconciliation.
- An order may be paid by many payments. This supports partial payments, payment plans, and multiple payment methods for a single order.

**Fulfillment Rules:**
- Each shipment delivers exactly one order. This ensures clear shipment-to-order tracking for delivery management.
- An order may be fulfilled by many shipments. This supports split shipments when products ship from different locations or at different times.

---

## 7. Business Glossary

**Carrier:** The shipping company responsible for physically transporting and delivering a shipment, such as UPS, FedEx, or USPS.

**Category Summary:** A pre-computed aggregation of category data that improves performance for category-level analysis by storing row counts and ranges.

**Cost Price:** The business's cost to acquire or produce a product, used for margin analysis.

**Currency:** The monetary unit used for pricing and financial transactions, such as USD, EUR, or GBP.

**Customer:** A registered individual who interacts with the retail platform, maintaining demographic and contact information for order placement and communication.

**Customer Segment:** A classification assigned to customers such as Premium, Standard, or VIP, used for targeted marketing and service differentiation.

**Discount Amount:** The monetary value of discounts applied to an order, reducing the amount the customer pays.

**Line Total:** The value of a single order item calculated from quantity, unit price, and any line-level discount percentage.

**Order:** A purchase transaction capturing what a customer wants to buy, where it should be shipped, and the total financial value including discounts, taxes, and fees.

**Order Item:** A line within an order specifying a particular product, how many units are wanted, the price per unit, any discount applied, and the resulting line value.

**Order Status:** The current processing state of an order such as Completed, Pending, or Cancelled, indicating where the order is in its lifecycle.

**Payment:** A financial transaction that settles an order using a specific payment method and gateway, recording the amount paid, currency, transaction reference, and completion timestamp.

**Payment Gateway:** The service provider that processes payment transactions, such as Stripe or PayPal.

**Payment Status:** The current state of a payment transaction such as Settled, Pending, or Failed, indicating whether funds have been successfully collected.

**Product:** A sellable item in the catalog with a unique SKU, descriptive information, pricing, brand association, category classification, and inventory availability.

**Product Category:** A classification grouping for products that can be organized hierarchically with parent-child relationships, enabling multi-level product organization and reporting.

**Sales Channel:** The medium through which an order is placed, such as online web store, mobile app, or physical in-store purchase.

**Shipment:** A physical delivery of an order's products through a carrier, tracked by a tracking number and recording dispatch and delivery timestamps along with destination details.

**Shipment Status:** The current state of a shipment such as In Transit, Delivered, or Pending, tracking the physical progress of the delivery.

**Shipping Fee:** The charge for physically delivering the order to the customer's specified destination.

**SKU (Stock Keeping Unit):** A unique code that identifies a specific product variant in the inventory system.

**Stock Quantity:** The number of units of a product currently available in inventory.

**Subtotal:** The sum of all line items in an order before applying order-level discounts and taxes.

**Tax Amount:** The monetary value of taxes applied to an order, added to the amount the customer pays.

**Total Amount:** The final amount the customer pays for an order, including all line items, discounts, taxes, and shipping fees.

**Tracking Number:** A unique code assigned by a shipping carrier to track the progress and location of a shipment.

**Transaction Reference:** A unique code from the payment processor identifying a specific payment transaction.

**Unit Price:** The price charged for a single unit of a product at the time of order or as listed in the product catalog.

---

## 8. Open Questions for Business Review

**Process Triggers and Initiation (applies to Order Placement and Processing, Payment Processing, Order Fulfillment and Shipment):**
1. What event or action triggers the start of order placement? Does the customer click a checkout button, or is there another mechanism? *Owner: Sales Channel Manager*
2. What triggers payment processing? Is it automatic after order confirmation, or does the customer initiate it separately? *Owner: Payment Operations Manager*
3. What triggers order fulfillment? Is it automatic when payment is settled, or is there a manual review step? *Owner: Fulfillment Operations Manager*

**Role Identification and Responsibilities (applies to all processes):**
4. Which system or team acts as the Sales Channel System? Is this the web application, mobile app, or a unified commerce platform? *Owner: IT Operations Manager*
5. Who or what constitutes Order Management? Is this an automated system, or does a team review orders? *Owner: Order Operations Manager*
6. Which system or team handles Payment Processing? Is this integrated with the payment gateway, or is there a separate reconciliation team? *Owner: Finance Manager*
7. Who constitutes Warehouse Operations? Is this a third-party logistics provider, or an internal team? *Owner: Fulfillment Operations Manager*
8. What is the role of Fulfillment Management? Is this a system that creates shipment records, or a team that coordinates with carriers? *Owner: Fulfillment Operations Manager*

**Decision Criteria and Business Logic (applies to Payment Processing):**
9. What criteria determine if a payment is successful? Is it solely the gateway response, or are there additional fraud checks or validation rules? *Owner: Payment Operations Manager*
10. When a payment fails, what retry logic applies? How many attempts are allowed, and are there restrictions on payment methods? *Owner: Payment Operations Manager*

**Process Steps and Sequencing (applies to all processes):**
11. In Order Placement and Processing, are all steps automatic, or do any require manual intervention? For example, does someone review orders before creating line items? *Owner: Order Operations Manager*
12. In Order Fulfillment and Shipment, is product retrieval and packaging done by the same team, or are these separate roles? *Owner: Warehouse Manager*

**Relationship and Entity Usage:**
13. Can an order exist without payment? For example, are there orders on credit terms or orders awaiting payment? *Owner: Finance Manager*
14. Can an order be shipped before payment is settled? Are there business scenarios where fulfillment starts before payment confirmation? *Owner: Fulfillment Operations Manager*

**High-Impact Gaps:**
15. How are order modifications, cancellations, and returns handled? The current model does not capture these critical customer service scenarios. *Owner: Customer Service Manager*

---

## 9. Review Checklist

**Order Placement and Processing:**
- Are the steps for selecting products and providing shipping destination accurate and complete?
- Is the Sales Channel System role correctly identified? Should it be split into multiple roles?
- Is the Order Management role correctly identified? Are there additional steps between order creation and line item creation?
- Do the relationships between Customer, Order, Order Item, and Product match how orders are actually created in the business?
- Are there additional decision points in this process that are not captured?

**Payment Processing:**
- Are the steps for selecting payment method and processing transactions accurate and complete?
- Is the Payment Gateway role correctly identified? Are there multiple gateways that should be distinguished?
- Is the Payment Processing role correctly identified? Should it be split into authorization and settlement roles?
- Does the decision point for payment success accurately reflect the business logic?
- Do the relationships between Payment and Order match how payments are actually recorded?
- Are there additional rules about payment timing, partial payments, or payment methods?

**Order Fulfillment and Shipment:**
- Are the steps for retrieving, packaging, and shipping products accurate and complete?
- Is the Warehouse Operations role correctly identified? Should picking and packing be separate roles?
- Is the Fulfillment Management role correctly identified? Are there additional coordination steps?
- Is the Shipping Carrier role correctly identified? Do carriers update statuses directly in the system?
- Do the relationships between Order, Shipment, and Order Item match how fulfillment is actually tracked?
- Are there additional rules about shipment consolidation, split shipments, or carrier selection?

**Customer Purchase History by Product Category Path:**
- Does this path accurately represent how the business analyzes customer purchasing patterns?
- Are there additional entities or relationships needed to support customer segmentation by category?
- Is the connection from Product to Product Category sufficient for category-level analysis?

**Order Fulfillment Chain Path:**
- Does this path accurately represent how the business tracks order fulfillment?
- Are there additional entities needed to link products to inventory locations or fulfillment centers?
- Is the connection between Order Items and Shipments sufficient to track which products are in which shipment?

**Payment to Customer Attribution Path:**
- Does this path accurately represent how the business attributes payments to customers?
- Are there scenarios where payments need to be attributed differently, such as gift purchases or corporate accounts?

**Product Category Hierarchy Performance Path:**
- Does this path accurately represent how the business rolls up category performance?
- Are there additional levels in the category hierarchy that are not captured?
- Is the connection from Order Item to Product sufficient for revenue attribution to categories?

**Complete Order-to-Cash Cycle Path:**
- Does this path accurately represent the complete revenue cycle from order to delivery?
- Are there additional steps or entities needed to track the full lifecycle?
- Are there scenarios where the sequence differs, such as payment after delivery?

**Customer Entity:**
- Does the description of what Customer is and why it matters match the business understanding?
- Are the relationships to Order accurate and complete?
- Are there additional entities that Customer should connect to, such as customer service interactions or loyalty programs?

**Order Entity:**
- Does the description of what Order is and why it matters match the business understanding?
- Are the relationships to Customer, Order Item, Payment, and Shipment accurate and complete?
- Are there additional entities that Order should connect to, such as promotions or discounts?

**Order Item Entity:**
- Does the description of what Order Item is and why it matters match the business understanding?
- Are the relationships to Order and Product accurate and complete?
- Are there scenarios where Order Items connect to other entities, such as inventory reservations?

**Product Entity:**
- Does the description of what Product is and why it matters match the business understanding?
- Are the relationships to Order Item and Product Category accurate and complete?
- Are there additional entities that Product should connect to, such as suppliers or product variants?

**Product Category Entity:**
- Does the description of what Product Category is and why it matters match the business understanding?
- Are the hierarchical relationships (parent/child) accurate and complete?
- Are there scenarios where categories have multiple parents or cross-category relationships?

**Payment Entity:**
- Does the description of what Payment is and why it matters match the business understanding?
- Are the relationships to Order accurate and complete?
- Are there scenarios where Payments connect to other entities, such as refunds or chargebacks?

**Shipment Entity:**
- Does the description of what Shipment is and why it matters match the business understanding?
- Are the relationships to Order accurate and complete?
- Are there scenarios where Shipments connect to other entities, such as warehouses or inventory locations?

**Category Summary Entity:**
- Does the description of what Category Summary is and why it matters match the business understanding?
- Should Category Summary connect to Product Category or other entities?
- Is this entity actually used in business processes, or is it purely for analytical performance?