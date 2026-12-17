# Retail Semantic Model Business Documentation

## 1. Purpose and Scope

This document describes the retail business operations covering customer purchases, product sourcing from suppliers, store operations, and logistics. It explains how customers place orders at stores for products provided by suppliers and delivered through shipments. The scope includes customer relationships, order fulfillment, product catalog management, store locations, supplier partnerships, and shipment tracking across the retail value chain.

## 2. Business Overview

The retail business operates physical store locations where customers purchase products. Suppliers provide products to the retail catalog and ship them to stores to maintain inventory availability. The business tracks customer purchasing behavior, loyalty tiers, and lifetime spending. Each order connects a customer, a store, and a product, capturing the transaction timestamp, total amount, payment method, and status. Stores receive shipments from suppliers containing products, with dispatch dates, arrival dates, delivery status, and weight tracked for logistics coordination. Products are categorized, priced, and may carry organic certification or origin information. Suppliers are evaluated based on country of operation, certification credentials, and performance ratings.

**Diagram 1: Retail Operations Overview**

```mermaid
flowchart LR
  Customer[Customer] -->|"places many"| Order[Order]
  Order -->|"is placed by exactly one"| Customer
  Order -->|"is placed at exactly one"| Store[Store]
  Store -->|"has many"| Order
  Order -->|"references exactly one"| Product[Product]
  Product -->|"is referenced by many"| Order
  Product -->|"is provided by exactly one"| Supplier[Supplier]
  Supplier -->|"provides many"| Product
  Shipment[Shipment] -->|"originates from exactly one"| Supplier
  Supplier -->|"is responsible for many"| Shipment
  Shipment -->|"is delivered to exactly one"| Store
  Store -->|"receives many"| Shipment
  Shipment -->|"contains exactly one"| Product
  Product -->|"is included in many"| Shipment
```

**Legend:**
- Solid border = supported by the ontology
- Dashed orange border = [Inferred], needs business confirmation

## 3. Business Processes

### 3.1 Customer Order Placement and Fulfillment

**Purpose:** Capture and complete a customer purchase transaction at a retail store.

**Trigger:** [Inferred] Customer selects a product to purchase at a store location.

**Participants:**
- Customer [Inferred]
- Store Staff [Inferred]
- Payment System [Inferred]

**Steps:**
1. Customer [Inferred] selects product at store location (Product, Store)
2. Store Staff [Inferred] creates order record linking customer, product, and store (Order, Customer, Product, Store)
3. Store Staff [Inferred] records order timestamp and calculates total amount (Order)
4. Customer [Inferred] provides payment using selected payment method (Order)
5. Payment System [Inferred] processes payment and updates order status (Order)
6. Store Staff [Inferred] completes order and provides product to customer (Order, Product)

**Outcome:** [Inferred] Order is completed with payment processed and product provided to customer.

**Rules:**
- An order must be placed by exactly one customer
- An order must be placed at exactly one store
- An order must reference exactly one primary product
- Order identifier and total amount are mandatory

**Diagram 2: Customer Order Placement and Fulfillment Process**

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Customer (inferred)"]
    A1["Select product at store location"]:::inferred
    A4["Provide payment using selected payment method"]:::inferred
  end
  
  subgraph L2["Store Staff (inferred)"]
    B1["Create order record linking customer, product, and store"]:::inferred
    B2["Record order timestamp and calculate total amount"]:::inferred
    B3["Complete order and provide product to customer"]:::inferred
  end
  
  subgraph L3["Payment System (inferred)"]
    C1["Process payment and update order status"]:::inferred
  end
  
  A1 --> B1
  B1 --> B2
  B2 --> A4
  A4 --> D{"Payment successful?"}:::inferred
  D -->|"Yes"| C1
  D -->|"No"| A4
  C1 --> B3
  B3 --> Fin(((" ")))
```

**Diagram 3: Customer Purchase to Supplier Source Path**

```mermaid
flowchart LR
  Customer[Customer] -->|"1. places many"| Order[Order]
  Order -->|"2. references exactly one"| Product[Product]
  Product -->|"3. is provided by exactly one"| Supplier[Supplier]
```

| Hop | From | Relationship | To | Business Question |
|-----|------|--------------|-----|-------------------|
| 1 | Customer | places many | Order | Which orders did this customer place? |
| 2 | Order | references exactly one | Product | Which product was purchased? |
| 3 | Product | is provided by exactly one | Supplier | Which supplier provides this product? |

**Business Meaning:** This path reveals which suppliers ultimately serve which customers through their product purchases. By following orders back through products to suppliers, the business can understand which suppliers support which customer segments, enabling strategic decisions about supplier relationships based on customer value and loyalty tiers.

**Illustrative example (not from the ontology):**
A Gold-tier customer places an order at Store A for Product X. Product X is provided by Supplier S, which holds Fair Trade certification and a 4.8 rating. The business can prioritize maintaining the relationship with Supplier S because their products attract high-value customers.

### 3.2 Supplier Product Shipment to Store

**Purpose:** Deliver products from supplier to store location to maintain inventory availability.

**Trigger:** [Inferred] Store requires product replenishment or supplier initiates scheduled delivery.

**Participants:**
- Supplier [Inferred]
- Logistics Coordinator [Inferred]
- Store Receiving Staff [Inferred]

**Steps:**
1. Supplier [Inferred] prepares product shipment for specific store (Shipment, Product, Supplier, Store)
2. Supplier [Inferred] records dispatch date and shipment weight (Shipment)
3. Logistics Coordinator [Inferred] updates shipment status to "In Transit" (Shipment)
4. Logistics Coordinator [Inferred] monitors shipment delivery progress (Shipment)
5. Store Receiving Staff [Inferred] receives shipment at store location (Shipment, Store)
6. Store Receiving Staff [Inferred] records arrival date and updates status to "Delivered" (Shipment)

**Outcome:** [Inferred] Products arrive at store and are available for customer orders.

**Rules:**
- A shipment must originate from exactly one supplier
- A shipment must be delivered to exactly one store
- A shipment must contain exactly one product
- Shipment identifier and weight are mandatory
- Arrival date may be null for in-transit shipments

**Diagram 4: Supplier Product Shipment to Store Process**

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Supplier (inferred)"]
    A1["Prepare product shipment for specific store"]:::inferred
    A2["Record dispatch date and shipment weight"]:::inferred
  end
  
  subgraph L2["Logistics Coordinator (inferred)"]
    B1["Update shipment status to In Transit"]:::inferred
    B2["Monitor shipment delivery progress"]:::inferred
    B3["Update status to Delayed and notify stakeholders"]:::inferred
  end
  
  subgraph L3["Store Receiving Staff (inferred)"]
    C1["Receive shipment at store location"]:::inferred
    C2["Record arrival date and update status to Delivered"]:::inferred
  end
  
  A1 --> A2
  A2 --> B1
  B1 --> B2
  B2 --> D{"Shipment on schedule?"}:::inferred
  D -->|"No"| B3
  D -->|"Yes"| C1
  B3 --> C1
  C1 --> C2
  C2 --> Fin(((" ")))
```

**Diagram 5: Supplier Product Delivery to Store Path**

```mermaid
flowchart LR
  Supplier[Supplier] -->|"1. provides many"| Product[Product]
  Product -->|"2. is included in many"| Shipment[Shipment]
  Shipment -->|"3. is delivered to exactly one"| Store[Store]
```

| Hop | From | Relationship | To | Business Question |
|-----|------|--------------|-----|-------------------|
| 1 | Supplier | provides many | Product | Which products does this supplier provide? |
| 2 | Product | is included in many | Shipment | Which shipments contain this product? |
| 3 | Shipment | is delivered to exactly one | Store | Which store receives this shipment? |

**Business Meaning:** This path tracks the physical flow of inventory from supplier through shipments to retail locations. It enables the business to monitor which suppliers are delivering which products to which stores, supporting inventory planning, logistics coordination, and identifying supply chain bottlenecks.

**Illustrative example (not from the ontology):**
Supplier T provides Product Y, which is included in Shipment 123 weighing 500 kg. The shipment is delivered to Store B in Chicago. The logistics team monitors the dispatch date and arrival date to ensure the product reaches the store before anticipated customer demand peaks.

### 3.3 Supplier Product Catalog Management

**Purpose:** Establish and maintain supplier relationships for product sourcing.

**Trigger:** [Inferred] Business requires new product or needs to assign supplier to existing product.

**Participants:**
- Procurement Manager [Inferred]
- Supplier [Inferred]

**Steps:**
1. Procurement Manager [Inferred] identifies product requiring supplier assignment (Product)
2. Procurement Manager [Inferred] evaluates supplier based on country, certification, and rating (Supplier)
3. Procurement Manager [Inferred] assigns supplier to product (Product, Supplier)
4. Procurement Manager [Inferred] records product details including category, price, origin, and organic certification (Product)

**Outcome:** [Inferred] Product is linked to supplier and available for ordering and shipment.

**Rules:**
- A product must be provided by exactly one supplier
- A supplier may provide many products
- Product identifier and price are mandatory
- Supplier identifier and rating are mandatory

**Diagram 6: Supplier Product Catalog Management Process**

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Procurement Manager (inferred)"]
    A1["Identify product requiring supplier assignment"]:::inferred
    A2["Evaluate supplier based on country, certification, and rating"]:::inferred
    A3["Assign supplier to product"]:::inferred
    A4["Record product details including category, price, origin, and organic certification"]:::inferred
  end
  
  subgraph L2["Supplier (inferred)"]
    B1["Provide product information and credentials"]:::inferred
  end
  
  A1 --> A2
  A2 --> B1
  B1 --> A3
  A3 --> A4
  A4 --> Fin(((" ")))
```

**Diagram 7: Store Order Fulfillment to Customer Path**

```mermaid
flowchart LR
  Store[Store] -->|"1. has many"| Order[Order]
  Order -->|"2. is placed by exactly one"| Customer[Customer]
```

| Hop | From | Relationship | To | Business Question |
|-----|------|--------------|-----|-------------------|
| 1 | Store | has many | Order | Which orders were placed at this store? |
| 2 | Order | is placed by exactly one | Customer | Which customer placed this order? |

**Business Meaning:** This path identifies the customer base for each store location, enabling geographic market analysis and store performance evaluation. By understanding which customers shop at which stores, the business can tailor store inventory, staffing levels, and local marketing to match customer demographics and loyalty tiers in each location's catchment area.

**Illustrative example (not from the ontology):**
Store C in Miami has many orders. One order was placed by a Silver-tier customer who joined in 2022 and has total spend of $1,200. The store manager uses this information to plan inventory assortments that appeal to mid-tier customers in the Miami market.

**Diagram 8: Shipment Arrival to Customer Purchase Path**

```mermaid
flowchart LR
  Shipment[Shipment] -->|"1. is delivered to exactly one"| Store[Store]
  Store -->|"2. has many"| Order[Order]
  Order -->|"3. is placed by exactly one"| Customer[Customer]
```

| Hop | From | Relationship | To | Business Question |
|-----|------|--------------|-----|-------------------|
| 1 | Shipment | is delivered to exactly one | Store | Which store receives this shipment? |
| 2 | Store | has many | Order | Which orders were placed at this store? |
| 3 | Order | is placed by exactly one | Customer | Which customer placed this order? |

**Business Meaning:** This path links logistics operations to customer satisfaction by showing how shipment arrivals enable order fulfillment. By analyzing shipment timing and arrival dates against order timestamps, the business can optimize replenishment schedules to prevent stockouts and ensure products are available when customers want to purchase them.

**Illustrative example (not from the ontology):**
Shipment 456 arrives at Store D on Monday. On Tuesday, a Bronze-tier customer places an order for the product that was in that shipment. The timely arrival ensured product availability and prevented a lost sale.

## 4. Business Entities

### 4.1 Customer

**What it is:** A person registered in the retail system who makes purchases at store locations.

**Why it matters:** Customers generate revenue through orders. Their loyalty tier (Gold, Silver, Bronze) and total spend across all purchases determine marketing strategies, service levels, and customer segmentation for targeted campaigns.

**What it connects to:**
- A customer places many orders
- An order is placed by exactly one customer

**Which processes use it:**
- Customer Order Placement and Fulfillment (step 2, 4)

**Diagram 9: Customer Neighbourhood**

```mermaid
flowchart LR
  Customer[Customer] -->|"places many"| Order[Order]
  Order -->|"is placed by exactly one"| Customer
```

### 4.2 Order

**What it is:** A purchase transaction made by a customer at a store for a product, capturing the timestamp, total amount, payment method (Credit Card, Debit Card, Cash, Digital Wallet), and status (Completed, Pending, Cancelled).

**Why it matters:** Orders represent the core revenue-generating events in the retail business. They track sales performance, payment methods, and fulfillment status, enabling analysis of sales trends, revenue patterns, and operational efficiency.

**What it connects to:**
- An order is placed by exactly one customer
- A customer places many orders
- An order is placed at exactly one store
- A store has many orders
- An order references exactly one product
- A product is referenced by many orders

**Which processes use it:**
- Customer Order Placement and Fulfillment (steps 2, 3, 4, 5, 6)

**Diagram 10: Order Neighbourhood**

```mermaid
flowchart LR
  Order[Order] -->|"is placed by exactly one"| Customer[Customer]
  Customer -->|"places many"| Order
  Order -->|"is placed at exactly one"| Store[Store]
  Store -->|"has many"| Order
  Order -->|"references exactly one"| Product[Product]
  Product -->|"is referenced by many"| Order
```

### 4.3 Product

**What it is:** An item available for sale in the retail catalog, described by name, category (Beverages, Food, Household), unit price, country or region of origin, and organic certification status.

**Why it matters:** Products define what the business sells. Their pricing determines profitability, their categorization drives merchandising decisions, and attributes such as organic certification and origin influence customer choice and product positioning.

**What it connects to:**
- An order references exactly one product
- A product is referenced by many orders
- A product is provided by exactly one supplier
- A supplier provides many products
- A shipment contains exactly one product
- A product is included in many shipments

**Which processes use it:**
- Customer Order Placement and Fulfillment (steps 1, 2, 6)
- Supplier Product Shipment to Store (step 1)
- Supplier Product Catalog Management (steps 1, 3, 4)

**Diagram 11: Product Neighbourhood**

```mermaid
flowchart LR
  Product[Product] -->|"is referenced by many"| Order[Order]
  Order -->|"references exactly one"| Product
  Product -->|"is provided by exactly one"| Supplier[Supplier]
  Supplier -->|"provides many"| Product
  Product -->|"is included in many"| Shipment[Shipment]
  Shipment -->|"contains exactly one"| Product
```

### 4.4 Store

**What it is:** A physical retail location where customers place orders and receive shipments, identified by name, city, state, opening date, and operational capacity.

**Why it matters:** Stores are the operational points where sales occur and where inventory is held. Their capacity, location, and opening date affect performance metrics, regional strategy, and the ability to serve local customer populations.

**What it connects to:**
- An order is placed at exactly one store
- A store has many orders
- A shipment is delivered to exactly one store
- A store receives many shipments

**Which processes use it:**
- Customer Order Placement and Fulfillment (steps 1, 2)
- Supplier Product Shipment to Store (steps 1, 5, 6)

**Diagram 12: Store Neighbourhood**

```mermaid
flowchart LR
  Store[Store] -->|"has many"| Order[Order]
  Order -->|"is placed at exactly one"| Store
  Store -->|"receives many"| Shipment[Shipment]
  Shipment -->|"is delivered to exactly one"| Store
```

### 4.5 Supplier

**What it is:** An organization that provides products to the retail operation, described by registered name, country of operation, certification credentials (Fair Trade, ISO 9001, Organic Certified), and performance rating.

**Why it matters:** Suppliers determine product availability, quality, and the reliability of the supply chain. Their ratings and certifications reflect performance and compliance, influencing procurement decisions and supplier partnerships.

**What it connects to:**
- A product is provided by exactly one supplier
- A supplier provides many products
- A shipment originates from exactly one supplier
- A supplier is responsible for many shipments

**Which processes use it:**
- Supplier Product Shipment to Store (steps 1, 2)
- Supplier Product Catalog Management (steps 2, 3)

**Diagram 13: Supplier Neighbourhood**

```mermaid
flowchart LR
  Supplier[Supplier] -->|"provides many"| Product[Product]
  Product -->|"is provided by exactly one"| Supplier
  Supplier -->|"is responsible for many"| Shipment[Shipment]
  Shipment -->|"originates from exactly one"| Supplier
```

### 4.6 Shipment

**What it is:** A delivery of products from a supplier to a store, tracking dispatch date, arrival date, delivery status (In Transit, Delivered, Delayed), and weight.

**Why it matters:** Shipments ensure product availability at stores. Their timing and status directly affect inventory levels and the ability to fulfill customer demand, making logistics tracking essential for operational efficiency.

**What it connects to:**
- A shipment originates from exactly one supplier
- A supplier is responsible for many shipments
- A shipment is delivered to exactly one store
- A store receives many shipments
- A shipment contains exactly one product
- A product is included in many shipments

**Which processes use it:**
- Supplier Product Shipment to Store (all steps)

**Diagram 14: Shipment Neighbourhood**

```mermaid
flowchart LR
  Shipment[Shipment] -->|"originates from exactly one"| Supplier[Supplier]
  Supplier -->|"is responsible for many"| Shipment
  Shipment -->|"is delivered to exactly one"| Store[Store]
  Store -->|"receives many"| Shipment
  Shipment -->|"contains exactly one"| Product[Product]
  Product -->|"is included in many"| Shipment
```

## 5. How It All Fits Together

Start with a **Customer** who is registered with a loyalty tier and total spend. The customer places many **Orders**, each of which is placed at exactly one **Store** location. Each order references exactly one **Product** from the retail catalog.

That product is provided by exactly one **Supplier**, who is evaluated based on country, certification, and rating. The supplier is responsible for many **Shipments**, each of which contains exactly one product. Each shipment is delivered to exactly one store, where it arrives with a dispatch date, arrival date, and delivery status.

When a shipment arrives at a store, the product becomes available for customer orders. The store has many orders placed by customers, creating a cycle where supplier deliveries enable customer purchases. The order captures the timestamp, total amount, payment method, and status, completing the transaction.

Following the path from customer through order and product to supplier reveals which suppliers serve which customer segments. Following the path from supplier through product and shipment to store tracks the physical inventory flow. Following the path from store through order to customer identifies the customer base for each location. These paths enable the business to optimize supplier relationships, logistics operations, and store performance based on customer value and demand patterns.

## 6. Business Rules and Policies

**Customer and Order Relationships**
- An order must be placed by exactly one customer. *Why it matters:* Ensures every transaction is attributed to a specific customer for revenue tracking and customer behavior analysis.
- A customer may place many orders. *Why it matters:* Supports repeat purchases and lifetime customer value calculation.

**Store and Order Relationships**
- An order must be placed at exactly one store. *Why it matters:* Ensures every transaction is attributed to a specific location for store performance evaluation and regional analysis.
- A store may have many orders placed at it. *Why it matters:* Enables aggregation of sales performance by store location.

**Product and Order Relationships**
- An order must reference exactly one primary product. *Why it matters:* Simplifies order-level product tracking, though this may limit representation of multi-product purchases.
- A product may be referenced by many orders. *Why it matters:* Enables analysis of product popularity and sales volume.

**Product and Supplier Relationships**
- A product must be provided by exactly one supplier. *Why it matters:* Ensures clear accountability for product sourcing and quality, though this may limit multi-sourcing strategies.
- A supplier may provide many products. *Why it matters:* Supports portfolio management and supplier performance evaluation across multiple products.

**Shipment and Supplier Relationships**
- A shipment must originate from exactly one supplier. *Why it matters:* Ensures clear accountability for delivery performance and logistics coordination.
- A supplier may be responsible for many shipments. *Why it matters:* Enables tracking of supplier fulfillment frequency and reliability.

**Shipment and Store Relationships**
- A shipment must be delivered to exactly one store. *Why it matters:* Ensures clear destination for inventory replenishment and delivery confirmation.
- A store may receive many shipments. *Why it matters:* Supports aggregation of inbound logistics activity by store location.

**Shipment and Product Relationships**
- A shipment must contain exactly one product. *Why it matters:* Simplifies shipment tracking, though this may limit representation of mixed-product deliveries.
- A product may be included in many shipments. *Why it matters:* Enables tracking of replenishment frequency and logistics patterns for each product.

**Data Quality Requirements**
- Customer name and email contain personally identifiable information. *Why it matters:* Requires appropriate data protection controls and privacy compliance.

## 7. Business Glossary

**Customer:** A unique person registered in the retail system, identified by their profile, loyalty tier (Gold, Silver, Bronze), enrollment date, and cumulative spending across all purchases.

**Order:** A purchase transaction placed by a customer at a store, capturing the order identification, timestamp, total monetary amount, processing status (Completed, Pending, Cancelled), and payment method (Credit Card, Debit Card, Cash, Digital Wallet).

**Product:** A unique item available for sale in the retail catalog, described by its name, category (Beverages, Food, Household), unit price, country or region of origin, organic certification status, and supplier reference.

**Store:** A retail location where orders are placed and fulfilled, identified by its name, city, state, opening date, and operational capacity measured as maximum occupancy or storage units.

**Supplier:** An organization providing products to the retail operation, described by its registered name, country of operation, certification credentials (Fair Trade, ISO 9001, Organic Certified), and performance rating on a scale of 0.0 to 5.0.

**Shipment:** A logistics delivery of products from a supplier to a store, tracking the dispatch date, arrival date, delivery status (In Transit, Delivered, Delayed), and total weight for freight planning.

**Loyalty Tier:** A customer segmentation level (Gold, Silver, Bronze) used for targeted marketing and service differentiation based on customer value.

**Total Spend:** The cumulative monetary amount a customer has spent across all purchases, representing lifetime customer value.

**Order Status:** The current processing state of an order (Completed, Pending, Cancelled) used for order lifecycle tracking and operational reporting.

**Payment Method:** The form of payment used for an order (Credit Card, Debit Card, Cash, Digital Wallet) tracked for payment preference analysis.

**Category:** A product classification (Beverages, Food, Household) used for merchandising and category performance analysis.

**Organic Certification:** An indicator of whether a product is certified organic, used for product attribute filtering and customer preference matching.

**Origin:** The country or region where a product is sourced, used for provenance tracking and sourcing analysis.

**Certification:** Quality or sustainability credentials held by a supplier (Fair Trade, ISO 9001, Organic Certified) used for supplier qualification and compliance tracking.

**Supplier Rating:** A performance or quality score assigned to a supplier on a scale of 0.0 to 5.0, used for vendor management and supplier evaluation.

**Shipment Status:** The current delivery state of a shipment (In Transit, Delivered, Delayed) used for logistics tracking and operational monitoring.

**Capacity:** The operational capacity of a store, typically measured as maximum occupancy or storage units, used for capacity planning.

## 8. Open Questions for Business Review

**Process Triggers and Initiation (applies to all processes)**
1. **Question:** What specific event or condition triggers the start of Customer Order Placement and Fulfillment, Supplier Product Shipment to Store, and Supplier Product Catalog Management processes?  
   **Owner:** Operations Manager  
   **Priority:** HIGH

**Role Definitions and Responsibilities**
2. **Question:** Are Customer, Store Staff, Payment System, Supplier, Logistics Coordinator, Store Receiving Staff, and Procurement Manager the correct roles for these processes, or should different job titles or systems be named?  
   **Owner:** Operations Manager  
   **Priority:** HIGH

**Decision Criteria - Payment Success (Customer Order Placement and Fulfillment)**
3. **Question:** What specific criteria determine whether payment is successful or failed in step 4 of Customer Order Placement and Fulfillment?  
   **Owner:** Finance Manager  
   **Priority:** HIGH

**Decision Criteria - Shipment Schedule (Supplier Product Shipment to Store)**
4. **Question:** What specific criteria determine whether a shipment is on schedule or delayed in step 4 of Supplier Product Shipment to Store?  
   **Owner:** Logistics Manager  
   **Priority:** HIGH

**Process Outcomes**
5. **Question:** Are the stated outcomes for each process (order completed, products arrive at store, product linked to supplier) the actual business outcomes, or are there additional steps or confirmations required?  
   **Owner:** Operations Manager  
   **Priority:** MEDIUM

**Order Line Items and Multi-Product Purchases**
6. **Question:** The model shows an order references exactly one product. Do real orders contain multiple products, and if so, how should multi-product purchases be represented?  
   **Owner:** Retail Operations Director  
   **Priority:** HIGH

**Inventory Levels and Stock Management**
7. **Question:** How does the business track current inventory quantities at stores to determine product availability and trigger replenishment?  
   **Owner:** Inventory Manager  
   **Priority:** HIGH

**Shipment Quantities**
8. **Question:** Shipments contain exactly one product but do not specify how many units. How are shipment quantities tracked and reconciled with inventory needs?  
   **Owner:** Logistics Manager  
   **Priority:** HIGH

**Store-Product Assortment**
9. **Question:** Which products are available at which stores, and how are store-specific assortments managed?  
   **Owner:** Merchandising Manager  
   **Priority:** MEDIUM

**Supplier Contracts and Terms**
10. **Question:** What are the contract terms, pricing agreements, minimum order quantities, and lead times for each supplier?  
    **Owner:** Procurement Manager  
    **Priority:** MEDIUM

**Customer Loyalty Program Rules**
11. **Question:** What are the tier thresholds, benefits, and transition rules for the customer loyalty program (Gold, Silver, Bronze)?  
    **Owner:** Marketing Manager  
    **Priority:** MEDIUM

**Pricing History and Promotions**
12. **Question:** How are price changes over time and promotional pricing tracked and applied to orders?  
    **Owner:** Pricing Manager  
    **Priority:** MEDIUM

**Order Fulfillment Timing**
13. **Question:** How is order fulfillment date and time-to-complete measured to track service level performance?  
    **Owner:** Operations Manager  
    **Priority:** LOW

**Product Supplier History**
14. **Question:** How are supplier changes for a product tracked over time, and how is continuity maintained during supplier transitions?  
    **Owner:** Procurement Manager  
    **Priority:** LOW

**Customer Contact Information Updates**
15. **Question:** How are changes to customer email and name tracked and managed to maintain data quality and communication preferences?  
    **Owner:** Customer Service Manager  
    **Priority:** LOW

## 9. Review Checklist

**Customer Order Placement and Fulfillment Process**
- [ ] Confirm that Customer, Store Staff, and Payment System are the correct participants for order placement
- [ ] Verify that steps 1-6 accurately reflect the order placement workflow in the correct sequence
- [ ] Validate the decision criteria for payment success or failure after step 4
- [ ] Confirm that the trigger (customer selects product) accurately initiates this process
- [ ] Verify that the outcome (order completed with payment processed) is the actual business result

**Supplier Product Shipment to Store Process**
- [ ] Confirm that Supplier, Logistics Coordinator, and Store Receiving Staff are the correct participants for shipment delivery
- [ ] Verify that steps 1-6 accurately reflect the shipment workflow in the correct sequence
- [ ] Validate the decision criteria for determining whether a shipment is on schedule or delayed
- [ ] Confirm that the trigger (store requires replenishment or supplier initiates delivery) accurately initiates this process
- [ ] Verify that the outcome (products arrive at store and are available) is the actual business result

**Supplier Product Catalog Management Process**
- [ ] Confirm that Procurement Manager and Supplier are the correct participants for catalog management
- [ ] Verify that steps 1-4 accurately reflect the supplier assignment workflow in the correct sequence
- [ ] Confirm that the trigger (business requires new product or supplier assignment) accurately initiates this process
- [ ] Verify that the outcome (product linked to supplier and available) is the actual business result

**Customer Purchase to Supplier Source Path**
- [ ] Verify that the path Customer → Order → Product → Supplier accurately represents the supply chain connection
- [ ] Confirm that the relationship quantities (many, exactly one) match actual business cardinalities
- [ ] Validate that this path supports strategic supplier relationship decisions based on customer value

**Supplier Product Delivery to Store Path**
- [ ] Verify that the path Supplier → Product → Shipment → Store accurately represents the inventory flow
- [ ] Confirm that the relationship quantities match actual logistics operations
- [ ] Validate that this path supports inventory planning and logistics coordination

**Store Order Fulfillment to Customer Path**
- [ ] Verify that the path Store → Order → Customer accurately represents the customer base for each store
- [ ] Confirm that the relationship quantities match actual store operations
- [ ] Validate that this path supports geographic market analysis and store performance evaluation

**Shipment Arrival to Customer Purchase Path**
- [ ] Verify that the path Shipment → Store → Order → Customer accurately represents the link between logistics and customer satisfaction
- [ ] Confirm that the relationship quantities match actual replenishment and order patterns
- [ ] Validate that this path supports optimization of replenishment schedules

**Customer Entity**
- [ ] Verify that the description of what a customer is matches the actual business definition
- [ ] Confirm that the connections (places many orders) match actual customer behavior
- [ ] Validate that the importance statement (revenue generation, loyalty tier) reflects actual business priorities

**Order Entity**
- [ ] Verify that the description of what an order is matches the actual transaction structure
- [ ] Confirm that the connections (placed by customer, placed at store, references product) match actual order relationships
- [ ] Validate that the importance statement (revenue-generating events) reflects actual business priorities

**Product Entity**
- [ ] Verify that the description of what a product is matches the actual catalog structure
- [ ] Confirm that the connections (referenced by orders, provided by supplier, included in shipments) match actual product relationships
- [ ] Validate that the importance statement (defines what business sells) reflects actual business priorities

**Store Entity**
- [ ] Verify that the description of what a store is matches the actual location structure
- [ ] Confirm that the connections (has orders, receives shipments) match actual store operations
- [ ] Validate that the importance statement (operational points where sales occur) reflects actual business priorities

**Supplier Entity**
- [ ] Verify that the description of what a supplier is matches the actual supplier structure
- [ ] Confirm that the connections (provides products, responsible for shipments) match actual supplier relationships
- [ ] Validate that the importance statement (determines product availability and quality) reflects actual business priorities

**Shipment Entity**
- [ ] Verify that the description of what a shipment is matches the actual logistics structure
- [ ] Confirm that the connections (originates from supplier, delivered to store, contains product) match actual shipment relationships
- [ ] Validate that the importance statement (ensures product availability) reflects actual business priorities

**Business Rules - Customer and Order**
- [ ] Confirm that an order must be placed by exactly one customer in actual operations
- [ ] Confirm that a customer may place many orders in actual operations

**Business Rules - Store and Order**
- [ ] Confirm that an order must be placed at exactly one store in actual operations
- [ ] Confirm that a store may have many orders in actual operations

**Business Rules - Product and Order**
- [ ] Confirm that an order must reference exactly one primary product, or whether orders contain multiple products
- [ ] Confirm that a product may be referenced by many orders in actual operations

**Business Rules - Product and Supplier**
- [ ] Confirm that a product must be provided by exactly one supplier, or whether products may have multiple suppliers
- [ ] Confirm that a supplier may provide many products in actual operations

**Business Rules - Shipment and Supplier**
- [ ] Confirm that a shipment must originate from exactly one supplier in actual operations
- [ ] Confirm that a supplier may be responsible for many shipments in actual operations

**Business Rules - Shipment and Store**
- [ ] Confirm that a shipment must be delivered to exactly one store in actual operations
- [ ] Confirm that a store may receive many shipments in actual operations

**Business Rules - Shipment and Product**
- [ ] Confirm that a shipment must contain exactly one product, or whether shipments contain multiple products
- [ ] Confirm that a product may be included in many shipments in actual operations