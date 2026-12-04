# Food Delivery Platform: Business Documentation

## 1. Purpose and Scope

This document describes how the food delivery platform connects customers, restaurants, and delivery agents to fulfill meal orders. It covers order placement, restaurant fulfillment, delivery logistics, payment processing, promotional discounts, customer reviews, and support ticket resolution. The document is intended for business analysts and domain experts to validate processes, relationships, and rules.

## 2. Business Overview

The platform operates a food delivery marketplace connecting three core participants: customers who order meals, restaurants that prepare food, and delivery agents who transport orders. Customers browse restaurant menus organized by category and menu section, select items, apply optional promotions, and submit orders through mobile, web, or partner channels. Restaurants receive order notifications and prepare the items. Delivery agents pick up completed orders and deliver them to customer addresses. Payments settle the financial obligation. After delivery, customers can submit reviews rating food quality and delivery experience. Support tickets track and resolve order-related issues.

**Diagram 1: Overview Knowledge Graph**

```mermaid
flowchart LR
  Customer[Customer]
  Order[Order]
  Restaurant[Restaurant]
  MenuItem[Menu Item]
  Delivery[Delivery]
  DeliveryAgent[Delivery Agent]
  Payment[Payment]
  Promotion[Promotion]
  Review[Review]
  SupportTicket[Support Ticket]
  OrderItem[Order Item]
  AgentPayout[Agent Payout]
  OrderPromotion[Order Promotion]
  
  Customer -->|"places many"| Order
  Order -->|"is fulfilled by exactly one"| Restaurant
  Restaurant -->|"offers many"| MenuItem
  MenuItem -->|"appears in many"| OrderItem
  OrderItem -->|"belongs to exactly one"| Order
  Order -->|"has at most one"| Delivery
  Delivery -->|"is handled by exactly one"| DeliveryAgent
  Order -->|"is settled by at most one"| Payment
  Order -->|"has many"| OrderPromotion
  OrderPromotion -->|"references exactly one"| Promotion
  Order -->|"has at most one"| Review
  Review -->|"is submitted by exactly one"| Customer
  Customer -->|"raises many"| SupportTicket
  Delivery -->|"has at most one"| AgentPayout
```

**Legend**
- **Solid border / solid arrow** = Supported by the ontology  
- **Dashed orange border / dashed arrow** = [Inferred], needs confirmation

## 3. Business Processes

### 3.1 Order Placement and Fulfillment

**Purpose:** Enable a customer to browse menus, place an order, and receive delivery.

**Trigger:** [Inferred] Customer decides to order food.

**Participants:**
- Customer
- Restaurant
- Delivery Agent
- [Inferred] Payment Processor

**Steps:**

1. Customer – Browse restaurants by category and view menu sections and items.
2. Customer – Select menu items, specify quantities and special instructions, choose delivery address.
3. Customer – Apply promotion code if available and submit order.
4. [Inferred] Payment Processor – Process payment transaction.
5. Restaurant – Receive order notification and prepare food items.
6. Delivery Agent – Accept delivery assignment and travel to restaurant.
7. Delivery Agent – Pick up order from restaurant and deliver to customer address.
8. Customer – Receive order and confirm delivery.

**Outcome:** Customer receives ordered food and provides payment.

**Rules:**
- An order is placed by exactly one customer.
- An order is fulfilled by exactly one restaurant.
- An order contains many order items.
- Each order item refers to exactly one menu item.
- An order has at most one delivery.
- A delivery is handled by exactly one delivery agent.
- An order is settled by at most one payment.

**Diagram 2: Order Placement and Fulfillment Process**

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Customer"]
    A1["Browse restaurants by category and view menu sections and items"]
    A2["Select menu items, specify quantities and special instructions, choose delivery address"]
    A3["Apply promotion code if available and submit order"]
    A8["Receive order and confirm delivery"]
  end
  
  subgraph L2["Payment Processor [Inferred]"]
    B1["Process payment transaction"]:::inferred
  end
  
  subgraph L3["Restaurant"]
    C1["Receive order notification and prepare food items"]
  end
  
  subgraph L4["Delivery Agent"]
    D1["Accept delivery assignment and travel to restaurant"]
    D2["Pick up order from restaurant and deliver to customer address"]
  end
  
  A1 --> A2 --> A3 --> D1_Decision{"Is promotion code valid? [Inferred]"}:::inferred
  D1_Decision -->|"Yes"| B1
  D1_Decision -->|"No"| B1
  B1 --> C1 --> D2_Decision{"Is delivery agent available? [Inferred]"}:::inferred
  D2_Decision -->|"Yes"| D1
  D2_Decision -->|"No"| D3["Wait for available agent [Inferred]"]:::inferred
  D3 --> D1
  D1 --> D2 --> A8 --> Fin(((" ")))
```

**Path: Customer Order Journey**

Start with a Customer. The Customer places an Order, which is fulfilled by a Restaurant. The Restaurant offers Menu Items, which appear in Order Items that belong to the Order. The Order has a Delivery, which is handled by a Delivery Agent.

**Diagram 3: Path Graph – Customer Order Journey**

```mermaid
flowchart LR
  Customer[Customer]
  Order[Order]
  Restaurant[Restaurant]
  MenuItem[Menu Item]
  OrderItem[Order Item]
  Delivery[Delivery]
  DeliveryAgent[Delivery Agent]
  
  Customer -->|"1. places many"| Order
  Order -->|"2. is fulfilled by exactly one"| Restaurant
  Restaurant -->|"3. offers many"| MenuItem
  MenuItem -->|"4. appears in many"| OrderItem
  OrderItem -->|"5. belongs to exactly one"| Order
  Order -->|"6. has at most one"| Delivery
  Delivery -->|"7. is handled by exactly one"| DeliveryAgent
```

| Hop | From | Relationship | To | Cardinality |
|-----|------|--------------|-----|-------------|
| 1 | Customer | places | Order | many |
| 2 | Order | is fulfilled by | Restaurant | exactly one |
| 3 | Restaurant | offers | Menu Item | many |
| 4 | Menu Item | appears in | Order Item | many |
| 5 | Order Item | belongs to | Order | exactly one |
| 6 | Order | has | Delivery | at most one |
| 7 | Delivery | is handled by | Delivery Agent | exactly one |

**Illustrative example (not from the ontology):**

A customer browses Italian restaurants, selects a pasta dish and a dessert from Restaurant A's menu, applies a 10% discount code, and submits the order. Payment is processed. Restaurant A receives the notification and prepares the items. Delivery Agent B accepts the assignment, travels to Restaurant A, picks up the order, and delivers it to the customer's home address. The customer confirms receipt.

---

### 3.2 Post-Order Review and Feedback

**Purpose:** Collect customer feedback on food quality and delivery experience.

**Trigger:** [Inferred] Order is marked as delivered.

**Participants:**
- Customer
- [Inferred] Platform System

**Steps:**

1. [Inferred] Platform System – Send review request notification to customer.
2. Customer – Rate food quality, delivery experience, and overall satisfaction.
3. Customer – Optionally provide written comment about the experience.
4. Customer – Submit review.
5. [Inferred] Platform System – Update restaurant average rating and total reviews.
6. [Inferred] Platform System – Update delivery agent average rating.

**Outcome:** Review is recorded and ratings are updated for restaurant and delivery agent.

**Rules:**
- An order has at most one review.
- A review is associated with exactly one order.
- A review is submitted by exactly one customer.
- A review evaluates exactly one restaurant.
- A review evaluates exactly one delivery agent.

**Diagram 4: Post-Order Review and Feedback Process**

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> B1
  
  subgraph L1["Platform System [Inferred]"]
    B1["Send review request notification to customer"]:::inferred
    B5["Update restaurant average rating and total reviews"]:::inferred
    B6["Update delivery agent average rating"]:::inferred
  end
  
  subgraph L2["Customer"]
    C1["Rate food quality, delivery experience, and overall satisfaction"]
    C2["Optionally provide written comment about the experience"]
    C3["Submit review"]
  end
  
  B1 --> D1{"Does customer choose to review? [Inferred]"}:::inferred
  D1 -->|"Yes"| C1
  D1 -->|"No"| Fin1(((" ")))
  C1 --> C2 --> D2{"Does customer want review to be anonymous? [Inferred]"}:::inferred
  D2 -->|"Yes"| C3A["Mark review as anonymous [Inferred]"]:::inferred
  D2 -->|"No"| C3B["Associate with customer identity [Inferred]"]:::inferred
  C3A --> C3
  C3B --> C3
  C3 --> B5 --> B6 --> Fin2(((" ")))
```

**Path: Restaurant Performance Analysis**

Start with a Restaurant. The Restaurant offers Menu Items, which appear in Order Items that belong to an Order. The Order has a Review, which evaluates the Restaurant.

**Diagram 5: Path Graph – Restaurant Performance Analysis**

```mermaid
flowchart LR
  Restaurant[Restaurant]
  MenuItem[Menu Item]
  OrderItem[Order Item]
  Order[Order]
  Review[Review]
  
  Restaurant -->|"1. offers many"| MenuItem
  MenuItem -->|"2. appears in many"| OrderItem
  OrderItem -->|"3. belongs to exactly one"| Order
  Order -->|"4. has at most one"| Review
  Review -->|"5. evaluates exactly one"| Restaurant
```

| Hop | From | Relationship | To | Cardinality |
|-----|------|--------------|-----|-------------|
| 1 | Restaurant | offers | Menu Item | many |
| 2 | Menu Item | appears in | Order Item | many |
| 3 | Order Item | belongs to | Order | exactly one |
| 4 | Order | has | Review | at most one |
| 5 | Review | evaluates | Restaurant | exactly one |

**Illustrative example (not from the ontology):**

Restaurant A offers a grilled chicken menu item. A customer orders it. After delivery, the customer submits a review rating the food quality as 5 stars and the delivery as 4 stars, with a comment praising the freshness. The platform updates Restaurant A's average rating and the delivery agent's rating.

---

### 3.3 Customer Support Issue Resolution

**Purpose:** Address customer problems and resolve order-related issues.

**Trigger:** [Inferred] Customer reports a problem with an order.

**Participants:**
- Customer
- [Inferred] Support Agent

**Steps:**

1. Customer – Report issue by selecting order and describing problem.
2. [Inferred] Support Agent – Review support ticket details and assess priority.
3. [Inferred] Support Agent – Investigate issue by reviewing order, delivery, and payment details.
4. [Inferred] Support Agent – Determine resolution action (refund, credit, redelivery).
5. [Inferred] Support Agent – Implement resolution and document notes.
6. [Inferred] Support Agent – Mark ticket as resolved.

**Outcome:** Issue is resolved and customer receives appropriate remedy.

**Rules:**
- A support ticket is associated with exactly one order.
- A support ticket is raised by exactly one customer.
- An order can have many support tickets.

**Diagram 6: Customer Support Issue Resolution Process**

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Customer"]
    A1["Report issue by selecting order and describing problem"]
  end
  
  subgraph L2["Support Agent [Inferred]"]
    B1["Review support ticket details and assess priority"]:::inferred
    B2["Investigate issue by reviewing order, delivery, and payment details"]:::inferred
    B3["Determine resolution action"]:::inferred
    B4["Implement resolution and document notes"]:::inferred
    B5["Mark ticket as resolved"]:::inferred
  end
  
  A1 --> B1 --> B2 --> D1{"Is issue related to delivery? [Inferred]"}:::inferred
  D1 -->|"Yes"| B2A["Review delivery agent performance [Inferred]"]:::inferred
  D1 -->|"No"| B2B["Review restaurant or payment issues [Inferred]"]:::inferred
  B2A --> B3
  B2B --> B3
  B3 --> D2{"Does resolution require refund? [Inferred]"}:::inferred
  D2 -->|"Yes"| B3A["Process payment reversal [Inferred]"]:::inferred
  D2 -->|"No"| B3B["Provide credit or other remedy [Inferred]"]:::inferred
  B3A --> B4
  B3B --> B4
  B4 --> B5 --> Fin(((" ")))
```

**Path: Customer Support Resolution**

Start with a Customer. The Customer raises a Support Ticket, which is associated with an Order. The Order has a Delivery, which is handled by a Delivery Agent.

**Diagram 7: Path Graph – Customer Support Resolution**

```mermaid
flowchart LR
  Customer[Customer]
  SupportTicket[Support Ticket]
  Order[Order]
  Delivery[Delivery]
  DeliveryAgent[Delivery Agent]
  
  Customer -->|"1. raises many"| SupportTicket
  SupportTicket -->|"2. is associated with exactly one"| Order
  Order -->|"3. has at most one"| Delivery
  Delivery -->|"4. is handled by exactly one"| DeliveryAgent
```

| Hop | From | Relationship | To | Cardinality |
|-----|------|--------------|-----|-------------|
| 1 | Customer | raises | Support Ticket | many |
| 2 | Support Ticket | is associated with | Order | exactly one |
| 3 | Order | has | Delivery | at most one |
| 4 | Delivery | is handled by | Delivery Agent | exactly one |

**Illustrative example (not from the ontology):**

A customer reports that an order arrived cold. The support agent reviews the ticket, investigates the delivery timing, and determines the restaurant delayed preparation. The agent issues a credit to the customer's account and documents the resolution in the ticket notes.

---

**Path: Delivery Agent Compensation Flow**

Start with a Delivery Agent. The Delivery Agent handles a Delivery, which is associated with an Order. The Order is settled by a Payment. The Delivery has an Agent Payout, which is paid to the Delivery Agent.

**Diagram 8: Path Graph – Delivery Agent Compensation Flow**

```mermaid
flowchart LR
  DeliveryAgent[Delivery Agent]
  Delivery[Delivery]
  Order[Order]
  Payment[Payment]
  AgentPayout[Agent Payout]
  
  DeliveryAgent -->|"1. handles many"| Delivery
  Delivery -->|"2. is associated with exactly one"| Order
  Order -->|"3. is settled by at most one"| Payment
  Delivery -->|"4. has at most one"| AgentPayout
  AgentPayout -->|"5. is paid to exactly one"| DeliveryAgent
```

| Hop | From | Relationship | To | Cardinality |
|-----|------|--------------|-----|-------------|
| 1 | Delivery Agent | handles | Delivery | many |
| 2 | Delivery | is associated with | Order | exactly one |
| 3 | Order | is settled by | Payment | at most one |
| 4 | Delivery | has | Agent Payout | at most one |
| 5 | Agent Payout | is paid to | Delivery Agent | exactly one |

---

**Path: Promotional Impact Tracking**

Start with a Promotion. The Promotion is referenced by an Order Promotion, which is applied to an Order. The Order is fulfilled by a Restaurant. The Restaurant receives Reviews.

**Diagram 9: Path Graph – Promotional Impact Tracking**

```mermaid
flowchart LR
  Promotion[Promotion]
  OrderPromotion[Order Promotion]
  Order[Order]
  Restaurant[Restaurant]
  Review[Review]
  
  Promotion -->|"1. is referenced by many"| OrderPromotion
  OrderPromotion -->|"2. is applied to exactly one"| Order
  Order -->|"3. is fulfilled by exactly one"| Restaurant
  Restaurant -->|"4. receives many"| Review
```

| Hop | From | Relationship | To | Cardinality |
|-----|------|--------------|-----|-------------|
| 1 | Promotion | is referenced by | Order Promotion | many |
| 2 | Order Promotion | is applied to | Order | exactly one |
| 3 | Order | is fulfilled by | Restaurant | exactly one |
| 4 | Restaurant | receives | Review | many |

---

**Path: Menu Discovery and Ordering**

Start with a Restaurant Category. The Restaurant Category is referenced by a Restaurant Category Map, which belongs to a Restaurant. The Restaurant has Menu Sections, which have Menu Items. Menu Items appear in Order Items.

**Diagram 10: Path Graph – Menu Discovery and Ordering**

```mermaid
flowchart LR
  RestaurantCategory[Restaurant Category]
  RestaurantCategoryMap[Restaurant Category Map]
  Restaurant[Restaurant]
  MenuSection[Menu Section]
  MenuItem[Menu Item]
  OrderItem[Order Item]
  
  RestaurantCategory -->|"1. is referenced by many"| RestaurantCategoryMap
  RestaurantCategoryMap -->|"2. belongs to exactly one"| Restaurant
  Restaurant -->|"3. has many"| MenuSection
  MenuSection -->|"4. has many"| MenuItem
  MenuItem -->|"5. appears in many"| OrderItem
```

| Hop | From | Relationship | To | Cardinality |
|-----|------|--------------|-----|-------------|
| 1 | Restaurant Category | is referenced by | Restaurant Category Map | many |
| 2 | Restaurant Category Map | belongs to | Restaurant | exactly one |
| 3 | Restaurant | has | Menu Section | many |
| 4 | Menu Section | has | Menu Item | many |
| 5 | Menu Item | appears in | Order Item | many |

---

## 4. Business Entities

### 4.1 Customer

**What it is:** A registered user of the food delivery platform who places orders and receives deliveries.

**Why it matters:** Customers are the primary revenue source. Their ordering behavior, preferences, and satisfaction drive platform growth.

**What it connects to:**
- A Customer places many Orders.
- A Customer has many Customer Addresses.
- A Customer submits many Reviews.
- A Customer raises many Support Tickets.

**Which processes use it:**
- Order Placement and Fulfillment (step 1, 2, 3, 8)
- Post-Order Review and Feedback (step 2, 3, 4)
- Customer Support Issue Resolution (step 1)

**Diagram 11: Neighbourhood Graph – Customer**

```mermaid
flowchart LR
  Customer[Customer]
  Order[Order]
  Review[Review]
  SupportTicket[Support Ticket]
  CustomerAddress[Customer Address]
  
  Customer -->|"places many"| Order
  Customer -->|"submits many"| Review
  Customer -->|"raises many"| SupportTicket
  Customer -->|"has many"| CustomerAddress
```

---

### 4.2 Order

**What it is:** A customer order placed on the platform, capturing totals, fees, and status.

**Why it matters:** Orders are the core transaction unit driving revenue and connecting all platform participants.

**What it connects to:**
- An Order is placed by exactly one Customer.
- An Order is fulfilled by exactly one Restaurant.
- An Order contains many Order Items.
- An Order has at most one Delivery.
- An Order is settled by at most one Payment.
- An Order has many Order Promotions.
- An Order has at most one Review.
- An Order has many Support Tickets.

**Which processes use it:**
- Order Placement and Fulfillment (step 3, 4, 5, 6, 7, 8)
- Post-Order Review and Feedback (step 1, 2, 3, 4, 5, 6)
- Customer Support Issue Resolution (step 1, 2, 3, 4, 5, 6)

**Diagram 12: Neighbourhood Graph – Order**

```mermaid
flowchart LR
  Order[Order]
  Customer[Customer]
  Restaurant[Restaurant]
  OrderItem[Order Item]
  Delivery[Delivery]
  Payment[Payment]
  OrderPromotion[Order Promotion]
  Review[Review]
  SupportTicket[Support Ticket]
  
  Order -->|"is placed by exactly one"| Customer
  Order -->|"is fulfilled by exactly one"| Restaurant
  Order -->|"contains many"| OrderItem
  Order -->|"has at most one"| Delivery
  Order -->|"is settled by at most one"| Payment
  Order -->|"has many"| OrderPromotion
  Order -->|"has at most one"| Review
  Order -->|"has many"| SupportTicket
```

---

### 4.3 Restaurant

**What it is:** A food establishment registered on the platform that prepares and fulfills customer orders.

**Why it matters:** Restaurants provide the inventory of available meals and are evaluated on food quality, delivery time, and customer ratings.

**What it connects to:**
- A Restaurant fulfills many Orders.
- A Restaurant offers many Menu Items.
- A Restaurant has many Menu Sections.
- A Restaurant has many Operating Hours.
- A Restaurant is assigned to many Restaurant Category Maps.
- A Restaurant receives many Reviews.

**Which processes use it:**
- Order Placement and Fulfillment (step 1, 5)
- Post-Order Review and Feedback (step 5)

**Diagram 13: Neighbourhood Graph – Restaurant**

```mermaid
flowchart LR
  Restaurant[Restaurant]
  MenuSection[Menu Section]
  MenuItem[Menu Item]
  Order[Order]
  Review[Review]
  OperatingHour[Operating Hour]
  RestaurantCategoryMap[Restaurant Category Map]
  
  Restaurant -->|"has many"| MenuSection
  Restaurant -->|"offers many"| MenuItem
  Restaurant -->|"fulfills many"| Order
  Restaurant -->|"receives many"| Review
  Restaurant -->|"has many"| OperatingHour
  Restaurant -->|"is assigned to many"| RestaurantCategoryMap
```

---

### 4.4 Menu Item

**What it is:** A food or beverage item offered by a restaurant, with pricing and dietary attributes.

**Why it matters:** Menu items are the actual products customers purchase. Their attributes support dietary filtering and search.

**What it connects to:**
- A Menu Item belongs to exactly one Menu Section.
- A Menu Item is offered by exactly one Restaurant.
- A Menu Item appears in many Order Items.

**Which processes use it:**
- Order Placement and Fulfillment (step 1, 2, 5)

**Diagram 14: Neighbourhood Graph – Menu Item**

```mermaid
flowchart LR
  MenuItem[Menu Item]
  MenuSection[Menu Section]
  Restaurant[Restaurant]
  OrderItem[Order Item]
  
  MenuItem -->|"belongs to exactly one"| MenuSection
  MenuItem -->|"is offered by exactly one"| Restaurant
  MenuItem -->|"appears in many"| OrderItem
```

---

### 4.5 Order Item

**What it is:** A line item within a customer order representing a specific menu item, quantity, and price.

**Why it matters:** Order items detail what the customer purchased and enable restaurant preparation and revenue analysis.

**What it connects to:**
- An Order Item belongs to exactly one Order.
- An Order Item refers to exactly one Menu Item.

**Which processes use it:**
- Order Placement and Fulfillment (step 2, 3, 5)

**Diagram 15: Neighbourhood Graph – Order Item**

```mermaid
flowchart LR
  OrderItem[Order Item]
  Order[Order]
  MenuItem[Menu Item]
  
  OrderItem -->|"belongs to exactly one"| Order
  OrderItem -->|"refers to exactly one"| MenuItem
```

---

### 4.6 Delivery

**What it is:** A delivery record tracking the agent assignment, status, timing, and distance for fulfilling an order.

**Why it matters:** Deliveries connect orders to couriers and measure delivery performance and logistics efficiency.

**What it connects to:**
- A Delivery is associated with exactly one Order.
- A Delivery is handled by exactly one Delivery Agent.
- A Delivery has at most one Agent Payout.

**Which processes use it:**
- Order Placement and Fulfillment (step 6, 7, 8)
- Customer Support Issue Resolution (step 3, 4)

**Diagram 16: Neighbourhood Graph – Delivery**

```mermaid
flowchart LR
  Delivery[Delivery]
  Order[Order]
  DeliveryAgent[Delivery Agent]
  AgentPayout[Agent Payout]
  
  Delivery -->|"is associated with exactly one"| Order
  Delivery -->|"is handled by exactly one"| DeliveryAgent
  Delivery -->|"has at most one"| AgentPayout
```

---

### 4.7 Delivery Agent

**What it is:** A courier registered on the platform who picks up and delivers orders to customers.

**Why it matters:** Agents are the workforce enabling order fulfillment. Their availability and performance directly impact delivery times.

**What it connects to:**
- A Delivery Agent handles many Deliveries.
- A Delivery Agent receives many Agent Payouts.
- A Delivery Agent receives many Reviews.

**Which processes use it:**
- Order Placement and Fulfillment (step 6, 7)
- Post-Order Review and Feedback (step 6)

**Diagram 17: Neighbourhood Graph – Delivery Agent**

```mermaid
flowchart LR
  DeliveryAgent[Delivery Agent]
  Delivery[Delivery]
  AgentPayout[Agent Payout]
  Review[Review]
  
  DeliveryAgent -->|"handles many"| Delivery
  DeliveryAgent -->|"receives many"| AgentPayout
  DeliveryAgent -->|"receives many"| Review
```

---

### 4.8 Payment

**What it is:** A payment transaction record for an order, capturing method, amount, and status.

**Why it matters:** Payments settle the financial obligation and enable revenue recognition and reconciliation.

**What it connects to:**
- A Payment settles exactly one Order.

**Which processes use it:**
- Order Placement and Fulfillment (step 4)
- Customer Support Issue Resolution (step 3)

**Diagram 18: Neighbourhood Graph – Payment**

```mermaid
flowchart LR
  Payment[Payment]
  Order[Order]
  
  Payment -->|"settles exactly one"| Order
```

---

### 4.9 Promotion

**What it is:** A discount offer with eligibility rules, validity dates, and usage limits available to customers.

**Why it matters:** Promotions drive customer acquisition, retention, and order frequency by reducing order costs.

**What it connects to:**
- A Promotion is referenced by many Order Promotions.

**Which processes use it:**
- Order Placement and Fulfillment (step 3)

**Diagram 19: Neighbourhood Graph – Promotion**

```mermaid
flowchart LR
  Promotion[Promotion]
  OrderPromotion[Order Promotion]
  
  Promotion -->|"is referenced by many"| OrderPromotion
```

---

### 4.10 Order Promotion

**What it is:** A record of a promotion applied to a specific order, capturing the discount amount and application time.

**Why it matters:** This tracks which orders received discounts and measures promotional campaign effectiveness.

**What it connects to:**
- An Order Promotion is applied to exactly one Order.
- An Order Promotion references exactly one Promotion.

**Which processes use it:**
- Order Placement and Fulfillment (step 3)

**Diagram 20: Neighbourhood Graph – Order Promotion**

```mermaid
flowchart LR
  OrderPromotion[Order Promotion]
  Order[Order]
  Promotion[Promotion]
  
  OrderPromotion -->|"is applied to exactly one"| Order
  OrderPromotion -->|"references exactly one"| Promotion
```

---

### 4.11 Review

**What it is:** A customer review rating food quality, delivery experience, and overall satisfaction for an order.

**Why it matters:** Reviews provide feedback to restaurants and agents, influence future customer decisions, and measure service quality.

**What it connects to:**
- A Review is associated with exactly one Order.
- A Review is submitted by exactly one Customer.
- A Review evaluates exactly one Restaurant.
- A Review evaluates exactly one Delivery Agent.

**Which processes use it:**
- Post-Order Review and Feedback (step 4, 5, 6)

**Diagram 21: Neighbourhood Graph – Review**

```mermaid
flowchart LR
  Review[Review]
  Order[Order]
  Customer[Customer]
  Restaurant[Restaurant]
  DeliveryAgent[Delivery Agent]
  
  Review -->|"is associated with exactly one"| Order
  Review -->|"is submitted by exactly one"| Customer
  Review -->|"evaluates exactly one"| Restaurant
  Review -->|"evaluates exactly one"| DeliveryAgent
```

---

### 4.12 Support Ticket

**What it is:** A customer support ticket tracking an issue, its priority, resolution status, and resolution notes.

**Why it matters:** Support tickets identify service problems, enable issue resolution, and measure customer service effectiveness.

**What it connects to:**
- A Support Ticket is associated with exactly one Order.
- A Support Ticket is raised by exactly one Customer.

**Which processes use it:**
- Customer Support Issue Resolution (step 1, 2, 3, 4, 5, 6)

**Diagram 22: Neighbourhood Graph – Support Ticket**

```mermaid
flowchart LR
  SupportTicket[Support Ticket]
  Order[Order]
  Customer[Customer]
  
  SupportTicket -->|"is associated with exactly one"| Order
  SupportTicket -->|"is raised by exactly one"| Customer
```

---

### 4.13 Agent Payout

**What it is:** A payout record for a delivery agent covering base pay, distance bonus, tip, and total amount for a delivery.

**Why it matters:** Payouts compensate agents for their work and incentivize fast, quality service.

**What it connects to:**
- An Agent Payout is associated with exactly one Delivery.
- An Agent Payout is paid to exactly one Delivery Agent.

**Which processes use it:**
- (Referenced in Delivery Agent Compensation Flow path)

**Diagram 23: Neighbourhood Graph – Agent Payout**

```mermaid
flowchart LR
  AgentPayout[Agent Payout]
  Delivery[Delivery]
  DeliveryAgent[Delivery Agent]
  
  AgentPayout -->|"is associated with exactly one"| Delivery
  AgentPayout -->|"is paid to exactly one"| DeliveryAgent
```

---

### 4.14 Menu Section

**What it is:** A logical grouping of menu items within a restaurant, such as Appetizers or Desserts.

**Why it matters:** Sections organize the menu for easier customer browsing and ordering.

**What it connects to:**
- A Menu Section belongs to exactly one Restaurant.
- A Menu Section has many Menu Items.

**Which processes use it:**
- Order Placement and Fulfillment (step 1)

**Diagram 24: Neighbourhood Graph – Menu Section**

```mermaid
flowchart LR
  MenuSection[Menu Section]
  Restaurant[Restaurant]
  MenuItem[Menu Item]
  
  MenuSection -->|"belongs to exactly one"| Restaurant
  MenuSection -->|"has many"| MenuItem
```

---

### 4.15 Restaurant Category

**What it is:** A classification grouping restaurants by cuisine type or service style.

**Why it matters:** Categories help customers discover restaurants matching their preferences (Italian, Fast Food, etc.).

**What it connects to:**
- A Restaurant Category is referenced by many Restaurant Category Maps.

**Which processes use it:**
- Order Placement and Fulfillment (step 1)

**Diagram 25: Neighbourhood Graph – Restaurant Category**

```mermaid
flowchart LR
  RestaurantCategory[Restaurant Category]
  RestaurantCategoryMap[Restaurant Category Map]
  
  RestaurantCategory -->|"is referenced by many"| RestaurantCategoryMap
```

---

### 4.16 Restaurant Category Map

**What it is:** A many-to-many mapping record linking a restaurant to one of its assigned categories.

**Why it matters:** This allows restaurants to appear in multiple category searches and improves discoverability.

**What it connects to:**
- A Restaurant Category Map belongs to exactly one Restaurant.
- A Restaurant Category Map references exactly one Restaurant Category.

**Which processes use it:**
- Order Placement and Fulfillment (step 1)

**Diagram 26: Neighbourhood Graph – Restaurant Category Map**

```mermaid
flowchart LR
  RestaurantCategoryMap[Restaurant Category Map]
  Restaurant[Restaurant]
  RestaurantCategory[Restaurant Category]
  
  RestaurantCategoryMap -->|"belongs to exactly one"| Restaurant
  RestaurantCategoryMap -->|"references exactly one"| RestaurantCategory
```

---

### 4.17 Operating Hour

**What it is:** A record defining the opening and closing times of a restaurant for a specific day of the week.

**Why it matters:** Operating hours determine when customers can place orders and when the restaurant accepts deliveries.

**What it connects to:**
- An Operating Hour belongs to exactly one Restaurant.

**Which processes use it:**
- Order Placement and Fulfillment (step 1)

**Diagram 27: Neighbourhood Graph – Operating Hour**

```mermaid
flowchart LR
  OperatingHour[Operating Hour]
  Restaurant[Restaurant]
  
  OperatingHour -->|"belongs to exactly one"| Restaurant
```

---

### 4.18 Customer Address

**What it is:** A delivery address associated with a customer, capturing street, city, and geographic coordinates.

**Why it matters:** Multiple addresses enable customers to order to different locations (home, work, etc.) and support accurate delivery routing.

**What it connects to:**
- A Customer Address belongs to exactly one Customer.

**Which processes use it:**
- Order Placement and Fulfillment (step 2, 7)

**Diagram 28: Neighbourhood Graph – Customer Address**

```mermaid
flowchart LR
  CustomerAddress[Customer Address]
  Customer[Customer]
  
  CustomerAddress -->|"belongs to exactly one"| Customer
```

---

## 5. How It All Fits Together

Start with a Customer. The Customer places an Order, which is fulfilled by a Restaurant. The Restaurant offers Menu Items organized into Menu Sections. Menu Items appear in Order Items that belong to the Order. The Order is settled by a Payment.

The Order has a Delivery, which is handled by a Delivery Agent. The Delivery Agent receives an Agent Payout for the completed Delivery.

After delivery, the Customer submits a Review, which evaluates both the Restaurant and the Delivery Agent. The Review is associated with the Order.

If the Customer experiences a problem, the Customer raises a Support Ticket, which is associated with the Order. The Support Ticket is investigated and resolved.

Promotions drive order volume. A Promotion is referenced by an Order Promotion, which is applied to an Order to reduce its cost.

Customers discover restaurants through Restaurant Categories. A Restaurant Category is referenced by a Restaurant Category Map, which belongs to a Restaurant. The Customer browses the Restaurant's Menu Sections and Menu Items, selects items, and places an Order.

The Customer has many Customer Addresses, allowing delivery to different locations. Operating Hours define when the Restaurant accepts orders.

---

## 6. Business Rules and Policies

**Order Integrity Rules**

- An order is placed by exactly one customer.  
  *Why it matters:* Ensures clear ownership and accountability for every order transaction.

- An order is fulfilled by exactly one restaurant.  
  *Why it matters:* Prevents confusion about which restaurant is responsible for preparing the food.

- An order contains many order items.  
  *Why it matters:* Allows customers to purchase multiple items in a single transaction.

- An order item belongs to exactly one order.  
  *Why it matters:* Maintains clear lineage between purchased items and their parent order.

- An order item refers to exactly one menu item.  
  *Why it matters:* Links the order to the specific product the customer selected.

**Delivery Rules**

- An order has at most one delivery.  
  *Why it matters:* Prevents duplicate delivery assignments and ensures a single fulfillment path.

- A delivery is associated with exactly one order.  
  *Why it matters:* Maintains clear traceability between delivery actions and the order being fulfilled.

- A delivery is handled by exactly one delivery agent.  
  *Why it matters:* Establishes accountability for delivery performance and customer experience.

**Financial Rules**

- An order is settled by at most one payment.  
  *Why it matters:* Prevents duplicate charges and ensures clean financial reconciliation.

- A payment settles exactly one order.  
  *Why it matters:* Maintains clear linkage between financial transactions and order fulfillment.

- A delivery has at most one agent payout.  
  *Why it matters:* Prevents duplicate compensation for the same delivery work.

- An agent payout is associated with exactly one delivery.  
  *Why it matters:* Ensures payouts are correctly attributed to specific delivery work.

- An agent payout is paid to exactly one delivery agent.  
  *Why it matters:* Ensures compensation reaches the correct agent.

**Feedback Rules**

- An order has at most one review.  
  *Why it matters:* Prevents duplicate feedback that could skew ratings.

- A review is associated with exactly one order.  
  *Why it matters:* Ensures feedback is tied to a specific transaction for accountability.

- A review is submitted by exactly one customer.  
  *Why it matters:* Maintains clear authorship and prevents fraudulent reviews.

- A review evaluates exactly one restaurant.  
  *Why it matters:* Ensures restaurant ratings reflect the correct establishment.

- A review evaluates exactly one delivery agent.  
  *Why it matters:* Ensures agent ratings reflect the correct courier's performance.

**Promotion Rules**

- An order can have many order promotions applied.  
  *Why it matters:* Allows customers to benefit from multiple discounts when eligible.

- An order promotion is applied to exactly one order.  
  *Why it matters:* Prevents discount misapplication across multiple transactions.

- An order promotion references exactly one promotion.  
  *Why it matters:* Maintains clear linkage between discount campaigns and their usage.

**Menu Structure Rules**

- A menu item belongs to exactly one menu section.  
  *Why it matters:* Maintains clear menu organization and prevents duplicate listings.

- A menu item is offered by exactly one restaurant.  
  *Why it matters:* Ensures menu items are correctly attributed to their source restaurant.

- A menu section belongs to exactly one restaurant.  
  *Why it matters:* Prevents menu sections from appearing under incorrect restaurants.

**Restaurant Discovery Rules**

- A restaurant category map belongs to exactly one restaurant.  
  *Why it matters:* Ensures category assignments are correctly attributed.

- A restaurant category map references exactly one restaurant category.  
  *Why it matters:* Maintains clear category classification for search and discovery.

- A restaurant can be assigned to many category mappings.  
  *Why it matters:* Allows restaurants to appear in multiple relevant categories (e.g., Italian and Pizza).

- A restaurant category can be referenced by many category mappings.  
  *Why it matters:* Allows multiple restaurants to share the same category classification.

**Customer Data Rules**

- A customer address belongs to exactly one customer.  
  *Why it matters:* Ensures delivery addresses are correctly attributed to their owner.

- A customer can have many delivery addresses.  
  *Why it matters:* Allows customers to order to multiple locations (home, work, etc.).

**Support Rules**

- A support ticket is associated with exactly one order.  
  *Why it matters:* Ensures support issues are tied to the specific transaction being disputed.

- A support ticket is raised by exactly one customer.  
  *Why it matters:* Maintains clear accountability for support requests.

- An order can have many support tickets.  
  *Why it matters:* Allows multiple issues to be tracked separately for the same order.

**Operating Hours Rules**

- An operating hours record belongs to exactly one restaurant.  
  *Why it matters:* Ensures operating schedules are correctly attributed to the right restaurant.

- A restaurant has operating hours defined for each day of the week.  
  *Why it matters:* Allows customers to know when the restaurant is available for orders.

---

## 7. Business Glossary

**Customer:** A registered user of the food delivery platform who places orders and receives deliveries.

**Customer Address:** A delivery address associated with a customer, capturing street, city, and geographic coordinates.

**Restaurant:** A food establishment registered on the platform that prepares and fulfills customer orders.

**Restaurant Category:** A classification grouping restaurants by cuisine type or service style, such as Italian or Fast Food.

**Restaurant Category Map:** A mapping record linking a restaurant to one of its assigned categories, allowing restaurants to appear in multiple category searches.

**Menu Section:** A logical grouping of menu items within a restaurant, such as Appetizers or Desserts, organizing the menu for easier browsing.

**Menu Item:** A food or beverage item offered by a restaurant, with pricing and dietary attributes.

**Operating Hour:** A record defining the opening and closing times of a restaurant for a specific day of the week.

**Order:** A customer order placed on the platform, capturing totals, fees, and status.

**Order Item:** A line item within a customer order representing a specific menu item, quantity, and price.

**Promotion:** A discount offer with eligibility rules, validity dates, and usage limits available to customers.

**Order Promotion:** A record of a promotion applied to a specific order, capturing the discount amount and application time.

**Delivery:** A delivery record tracking the agent assignment, status, timing, and distance for fulfilling an order.

**Delivery Agent:** A courier registered on the platform who picks up and delivers orders to customers.

**Agent Payout:** A payout record for a delivery agent covering base pay, distance bonus, tip, and total amount for a delivery.

**Payment:** A payment transaction record for an order, capturing method, amount, and status.

**Review:** A customer review rating food quality, delivery experience, and overall satisfaction for an order.

**Support Ticket:** A customer support ticket tracking an issue, its priority, resolution status, and resolution notes.

---

## 8. Open Questions for Business Review

1. **Order Placement Trigger (applies to Order Placement and Fulfillment):** What specific event or customer action triggers the order placement process? Is it when the customer clicks "Submit Order" or when payment authorization succeeds?  
   *Owner:* Product Manager

2. **Payment Processor Role (applies to Order Placement and Fulfillment):** Is there a dedicated payment processor role or system component, or is payment processing handled by the platform system itself?  
   *Owner:* Platform Architect

3. **Promotion Code Validation Criteria (applies to Order Placement and Fulfillment):** What criteria determine whether a promotion code is valid? Does validation check expiration dates, usage limits, minimum order amounts, and customer eligibility?  
   *Owner:* Promotions Manager

4. **Delivery Agent Assignment Logic (applies to Order Placement and Fulfillment):** How are delivery agents selected and assigned to orders? Is assignment based on proximity, availability, rating, or a queue system?  
   *Owner:* Logistics Manager

5. **Review Request Trigger (applies to Post-Order Review and Feedback):** What specific event triggers the review request notification? Is it immediate upon delivery confirmation or after a delay?  
   *Owner:* Customer Experience Manager

6. **Platform System Role (applies to Post-Order Review and Feedback):** Is the "Platform System" a specific software component, or does it represent automated backend processes?  
   *Owner:* Platform Architect

7. **Anonymous Review Decision Criteria (applies to Post-Order Review and Feedback):** At what point does the customer decide whether to make a review anonymous? Is this choice presented during review submission?  
   *Owner:* Customer Experience Manager

8. **Support Ticket Trigger (applies to Customer Support Issue Resolution):** What specific customer action or event triggers support ticket creation? Is it a button click, email, or phone call?  
   *Owner:* Customer Support Manager

9. **Support Agent Role (applies to Customer Support Issue Resolution):** Are support agents human staff, automated systems, or a combination? What are their responsibilities beyond ticket resolution?  
   *Owner:* Customer Support Manager

10. **Issue Investigation Criteria (applies to Customer Support Issue Resolution):** What specific criteria determine whether an issue is delivery-related versus restaurant or payment-related?  
    *Owner:* Customer Support Manager

11. **Refund Decision Criteria (applies to Customer Support Issue Resolution):** What criteria determine whether a resolution requires a refund versus a credit or other remedy?  
    *Owner:* Customer Support Manager

12. **Order Cancellation Process:** Who can cancel orders (customer, restaurant, agent), under what conditions, and how are refunds and agent assignments handled?  
    *Owner:* Operations Manager

13. **Restaurant Onboarding Process:** How do restaurants join the platform, and what approval or verification processes exist?  
    *Owner:* Restaurant Partnerships Manager

14. **Payment Failure Handling:** What happens when payments fail? Are retry attempts automatic, and are orders cancelled after payment failure?  
    *Owner:* Finance Manager

15. **Agent Payout Timing:** Are agents paid per delivery or in batches (daily, weekly), and how is payout timing determined?  
    *Owner:* Finance Manager

---

## 9. Review Checklist

**Order Placement and Fulfillment Process**
- Are all eight steps in the correct sequence and assigned to the right participants?
- Is the promotion code validation decision criteria clearly defined?
- Is the delivery agent availability decision criteria clearly defined?
- Does the Payment Processor role need confirmation as an actual system component?
- Are the relationships between Customer, Order, Restaurant, Menu Item, Order Item, Delivery, Delivery Agent, and Payment correctly represented?

**Post-Order Review and Feedback Process**
- Are all six steps in the correct sequence and assigned to the right participants?
- Is the review request trigger clearly defined?
- Is the customer review decision criteria clearly defined?
- Is the anonymous review decision criteria clearly defined?
- Does the Platform System role need confirmation as an actual system component?
- Are the relationships between Order, Customer, Review, Restaurant, and Delivery Agent correctly represented?

**Customer Support Issue Resolution Process**
- Are all six steps in the correct sequence and assigned to the right participants?
- Is the support ticket trigger clearly defined?
- Is the issue type decision criteria (delivery vs. restaurant/payment) clearly defined?
- Is the refund decision criteria clearly defined?
- Does the Support Agent role need confirmation as human staff or automated system?
- Are the relationships between Customer, Support Ticket, Order, Delivery, and Delivery Agent correctly represented?

**Customer Order Journey Path**
- Does the path from Customer through Order, Restaurant, Menu Item, Order Item, Delivery, to Delivery Agent accurately reflect the business flow?
- Are all cardinalities (exactly one, many, at most one) correct for each relationship in the path?

**Restaurant Performance Analysis Path**
- Does the path from Restaurant through Menu Item, Order Item, Order, to Review accurately reflect the feedback loop?
- Are all cardinalities correct for each relationship in the path?

**Customer Support Resolution Path**
- Does the path from Customer through Support Ticket, Order, Delivery, to Delivery Agent accurately reflect the issue investigation flow?
- Are all cardinalities correct for each relationship in the path?

**Delivery Agent Compensation Flow Path**
- Does the path from Delivery Agent through Delivery, Order, Payment, to Agent Payout accurately reflect the compensation flow?
- Are all cardinalities correct for each relationship in the path?

**Promotional Impact Tracking Path**
- Does the path from Promotion through Order Promotion, Order, Restaurant, to Review accurately reflect promotional effectiveness measurement?
- Are all cardinalities correct for each relationship in the path?

**Menu Discovery and Ordering Path**
- Does the path from Restaurant Category through Restaurant Category Map, Restaurant, Menu Section, Menu Item, to Order Item accurately reflect the discovery-to-purchase flow?
- Are all cardinalities correct for each relationship in the path?

**Customer Entity**
- Are the relationships to Order, Customer Address, Review, and Support Ticket correctly represented?
- Is the business importance of customers as the primary revenue source clearly articulated?

**Order Entity**
- Are the relationships to Customer, Restaurant, Order Item, Delivery, Payment, Order Promotion, Review, and Support Ticket correctly represented?
- Is the role of orders as the core transaction unit clearly articulated?

**Restaurant Entity**
- Are the relationships to Order, Menu Item, Menu Section, Operating Hour, Restaurant Category Map, and Review correctly represented?
- Is the role of restaurants in providing meal inventory and quality clearly articulated?

**Menu Item Entity**
- Are the relationships to Menu Section, Restaurant, and Order Item correctly represented?
- Is the role of menu items as the actual products customers purchase clearly articulated?

**Order Item Entity**
- Are the relationships to Order and Menu Item correctly represented?
- Is the role of order items in detailing purchases and enabling restaurant preparation clearly articulated?

**Delivery Entity**
- Are the relationships to Order, Delivery Agent, and Agent Payout correctly represented?
- Is the role of deliveries in connecting orders to couriers and measuring performance clearly articulated?

**Delivery Agent Entity**
- Are the relationships to Delivery, Agent Payout, and Review correctly represented?
- Is the role of agents as the workforce enabling fulfillment clearly articulated?

**Payment Entity**
- Is the relationship to Order correctly represented?
- Is the role of payments in settling financial obligations clearly articulated?

**Promotion Entity**
- Is the relationship to Order Promotion correctly represented?
- Is the role of promotions in driving customer acquisition and retention clearly articulated?

**Order Promotion Entity**
- Are the relationships to Order and Promotion correctly represented?
- Is the role of order promotions in tracking discount usage clearly articulated?

**Review Entity**
- Are the relationships to Order, Customer, Restaurant, and Delivery Agent correctly represented?
- Is the role of reviews in providing feedback and influencing decisions clearly articulated?

**Support Ticket Entity**
- Are the relationships to Order and Customer correctly represented?
- Is the role of support tickets in identifying problems and enabling resolution clearly articulated?

**Agent Payout Entity**
- Are the relationships to Delivery and Delivery Agent correctly represented?
- Is the role of payouts in compensating agents and incentivizing service clearly articulated?

**Menu Section Entity**
- Are the relationships to Restaurant and Menu Item correctly represented?
- Is the role of menu sections in organizing menus for browsing clearly articulated?

**Restaurant Category Entity**
- Is the relationship to Restaurant Category Map correctly represented?
- Is the role of categories in helping customers discover restaurants clearly articulated?

**Restaurant Category Map Entity**
- Are the relationships to Restaurant and Restaurant Category correctly represented?
- Is the role of category mappings in improving discoverability clearly articulated?

**Operating Hour Entity**
- Is the relationship to Restaurant correctly represented?
- Is the role of operating hours in determining order availability clearly articulated?

**Customer Address Entity**
- Is the relationship to Customer correctly represented?
- Is the role of addresses in enabling delivery to multiple locations clearly articulated?