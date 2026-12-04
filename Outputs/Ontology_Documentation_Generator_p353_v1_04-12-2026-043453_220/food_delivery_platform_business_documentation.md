# Food Delivery Platform Business Documentation

## 1. Purpose and Scope

This document describes the business operations of the food delivery platform. It explains how customers place orders, how restaurants fulfill them, how delivery agents complete deliveries, and how the platform tracks payments, promotions, reviews, and customer support. The documentation is intended for business analysts and domain experts who need to understand, validate, and improve these processes.

## 2. Business Overview

The food delivery platform connects customers with restaurants and coordinates delivery through independent agents. Customers discover restaurants, browse menus, place orders with optional promotions, and receive deliveries. Restaurants prepare and fulfill orders. Delivery agents transport orders from restaurants to customer addresses. The platform tracks the complete lifecycle from order placement through payment settlement, delivery completion, customer reviews, and support resolution. This operational model supports decisions about customer behavior, restaurant performance, delivery efficiency, revenue optimization, and service quality.

**Diagram 1: Food Delivery Platform Core Entities Overview**

```mermaid
flowchart TB
  Customer[Customer]
  Order[Order]
  Restaurant[Restaurant]
  MenuItem[Menu Item]
  OrderItem[Order Item]
  Delivery[Delivery]
  DeliveryAgent[Delivery Agent]
  Payment[Payment]
  Promotion[Promotion]
  Review[Review]
  SupportTicket[Support Ticket]
  AgentPayout[Agent Payout]
  
  Customer -->|"places many"| Order
  Order -->|"is placed by exactly one"| Customer
  Order -->|"is fulfilled by exactly one"| Restaurant
  Restaurant -->|"fulfills many"| Order
  Order -->|"contains many"| OrderItem
  OrderItem -->|"refers to exactly one"| MenuItem
  MenuItem -->|"is offered by exactly one"| Restaurant
  Order -->|"has delivery at most one"| Delivery
  Delivery -->|"is handled by exactly one"| DeliveryAgent
  Order -->|"is settled by at most one"| Payment
  Order -->|"has order promotion many"| Promotion
  Order -->|"has review at most one"| Review
  Review -->|"is submitted by exactly one"| Customer
  Review -->|"evaluates exactly one"| Restaurant
  Review -->|"evaluates exactly one"| DeliveryAgent
  Order -->|"has support ticket many"| SupportTicket
  Delivery -->|"has agent payout at most one"| AgentPayout
  AgentPayout -->|"is paid to exactly one"| DeliveryAgent
```

**Legend**

**Solid border** = Supported by the ontology  
**Dashed orange border** = [Inferred], needs confirmation

## 3. Business Processes

### 3.1 Order Placement and Fulfillment

**Purpose:** Enable a customer to select menu items from a restaurant, place an order with optional promotions, complete payment, and have the restaurant prepare the order for delivery.

**Trigger:** [Inferred] Customer decides to order food and opens the platform application.

**Participants:**
- Customer
- [Inferred] Platform System
- Restaurant

**Steps:**

1. **Customer** browses restaurants and menu items (*Uses: Restaurant, Restaurant Category, Menu Section, Menu Item*)
2. **Customer** selects menu items and adds to order (*Uses: Menu Item; Creates: Order Item*)
3. **Customer** applies promotion code if available (*Uses: Promotion; Creates: Order Promotion*)
4. **Customer** confirms delivery address and submits order (*Uses: Customer Address; Creates: Order*)
5. **[Inferred] Platform System** processes payment authorization (*Uses: Order; Creates: Payment*)
6. **Restaurant** receives order notification and accepts (*Uses: Order, Order Item*)
7. **Restaurant** prepares food items according to order specifications (*Uses: Order Item, Menu Item*)
8. **Restaurant** marks order ready for pickup (*Uses: Order*)

**Outcome:** A confirmed order is ready for pickup by a delivery agent.

**Rules:**
- An order is placed by exactly one customer
- An order is fulfilled by exactly one restaurant
- An order contains at least one order item
- Each order item refers to exactly one menu item
- An order is settled by at most one payment
- An order may have zero or more promotions applied

**Diagram 2: Order Placement and Fulfillment Process**

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Customer"]
    A1["Browse restaurants and menu items"]
    A2["Select menu items and add to order"]
    A3["Apply promotion code if available"]
    A4["Confirm delivery address and submit order"]
  end
  
  subgraph L2["Platform System [Inferred]"]
    B1["Process payment authorization"]:::inferred
  end
  
  subgraph L3["Restaurant"]
    C1["Receive order notification and accept"]
    C2["Prepare food items according to order specifications"]
    C3["Mark order ready for pickup"]
  end
  
  A1 --> A2 --> A3 --> A4 --> B1 --> C1 --> C2 --> C3 --> Fin(((" ")))
```

**Business paths covering this process:**

**Path: Menu Item Performance Through Orders**

This path tracks which menu items customers actually purchase and their frequency, enabling menu optimization and promotional strategies.

**Diagram 3: Path 2 - Menu Item Performance Through Orders**

```mermaid
flowchart LR
  MenuItem[Menu Item]
  OrderItem[Order Item]
  Order[Order]
  Customer[Customer]
  
  MenuItem -->|"1. appears in many"| OrderItem
  OrderItem -->|"2. belongs to exactly one"| Order
  Order -->|"3. is placed by exactly one"| Customer
```

| Path | Business question | Route | Basis |
|------|------------------|-------|-------|
| Menu Item → Order Item → Order → Customer | How do specific menu items perform in actual customer orders? | Menu Item → appears in → Order Item → belongs to → Order → is placed by → Customer | Supported |

**Path: Promotion Effectiveness on Customer Orders**

This path enables measurement of promotion redemption rates and analysis of how discounts influence customer ordering behavior and order values.

**Diagram 4: Path 4 - Promotion Effectiveness on Customer Orders**

```mermaid
flowchart LR
  Customer[Customer]
  Order[Order]
  OrderPromotion[Order Promotion]
  Promotion[Promotion]
  
  Customer -->|"1. places many"| Order
  Order -->|"2. has order promotion many"| OrderPromotion
  OrderPromotion -->|"3. references exactly one"| Promotion
```

| Path | Business question | Route | Basis |
|------|------------------|-------|-------|
| Customer → Order → Order Promotion → Promotion | Which promotions are customers using, and what is their impact on order value? | Customer → places → Order → has order promotion → Order Promotion → references → Promotion | Supported |

**Path: Restaurant Menu Structure and Ordering Patterns**

This path reveals how restaurant menu organization influences customer purchasing, enabling menu structure optimization and revenue analysis by section.

**Diagram 5: Path 5 - Restaurant Menu Structure and Ordering Patterns**

```mermaid
flowchart LR
  Restaurant[Restaurant]
  MenuSection[Menu Section]
  MenuItem[Menu Item]
  OrderItem[Order Item]
  
  Restaurant -->|"1. has menu section many"| MenuSection
  MenuSection -->|"2. has menu item many"| MenuItem
  MenuItem -->|"3. appears in many"| OrderItem
```

| Path | Business question | Route | Basis |
|------|------------------|-------|-------|
| Restaurant → Menu Section → Menu Item → Order Item | How are restaurant menus organized, and which sections drive the most orders? | Restaurant → has menu section → Menu Section → has menu item → Menu Item → appears in → Order Item | Supported |

**Illustrative example (not from the ontology):**

A customer opens the app and browses Italian restaurants in their area. They select "Mario's Pizza" and view the menu organized into sections: Appetizers, Pizza, Pasta, and Desserts. They add one Margherita Pizza and one Tiramisu to their order. At checkout, they apply promotion code "SAVE10" for 10% off. They confirm their home address and submit the order. The platform authorizes payment on their credit card. Mario's Pizza receives the order notification, accepts it, and begins preparing the pizza and dessert. After 15 minutes, the restaurant marks the order ready for pickup.

---

### 3.2 Delivery Assignment and Completion

**Purpose:** Assign a delivery agent to transport a prepared order from the restaurant to the customer's address and process agent compensation upon successful delivery.

**Trigger:** [Inferred] Restaurant marks order as ready for pickup.

**Participants:**
- [Inferred] Platform System
- Delivery Agent
- Customer

**Steps:**

1. **[Inferred] Platform System** identifies available delivery agents near restaurant (*Uses: Restaurant, Delivery Agent, Customer Address*)
2. **[Inferred] Platform System** assigns order to delivery agent (*Uses: Order; Creates: Delivery*)
3. **Delivery Agent** travels to restaurant location (*Uses: Restaurant, Delivery*)
4. **Delivery Agent** picks up order from restaurant (*Uses: Order, Delivery*)
5. **Delivery Agent** travels to customer delivery address (*Uses: Customer Address, Delivery*)
6. **Delivery Agent** delivers order to customer (*Uses: Order, Delivery*)
7. **Customer** receives and confirms delivery (*Uses: Order, Delivery*)
8. **[Inferred] Platform System** calculates and processes agent payout (*Uses: Delivery; Creates: Agent Payout*)

**Outcome:** Order is delivered to customer, and delivery agent receives compensation.

**Rules:**
- An order has at most one delivery record
- A delivery is associated with exactly one order
- A delivery is handled by exactly one delivery agent
- A delivery has at most one agent payout record
- An agent payout is associated with exactly one delivery and is paid to exactly one delivery agent

**Diagram 6: Delivery Assignment and Completion Process**

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Platform System [Inferred]"]
    A1["Identify available delivery agents near restaurant"]:::inferred
    A2["Assign order to delivery agent"]:::inferred
    A3["Calculate and process agent payout"]:::inferred
  end
  
  subgraph L2["Delivery Agent"]
    B1["Travel to restaurant location"]
    B2["Pick up order from restaurant"]
    B3["Travel to customer delivery address"]
    B4["Deliver order to customer"]
  end
  
  subgraph L3["Customer"]
    C1["Receive and confirm delivery"]
  end
  
  A1 --> A2 --> B1 --> B2 --> B3 --> B4 --> C1 --> A3 --> Fin(((" ")))
```

**Business paths covering this process:**

**Path: Delivery Agent Compensation and Performance**

This path connects agent earnings to their delivery activity and customer satisfaction ratings, enabling fair compensation analysis and performance tracking.

**Diagram 7: Path 3 - Delivery Agent Compensation and Performance**

```mermaid
flowchart LR
  DeliveryAgent[Delivery Agent]
  Delivery[Delivery]
  AgentPayout[Agent Payout]
  Order[Order]
  Review[Review]
  
  DeliveryAgent -->|"1. handles many"| Delivery
  Delivery -->|"2. has agent payout at most one"| AgentPayout
  Delivery -->|"3. is associated with exactly one"| Order
  Order -->|"4. has review at most one"| Review
```

| Path | Business question | Route | Basis |
|------|------------------|-------|-------|
| Delivery Agent → Delivery → Agent Payout | How much do delivery agents earn based on their delivery performance? | Delivery Agent → handles → Delivery → has agent payout → Agent Payout | Supported |
| Delivery Agent → Delivery → Order → Review | How does agent performance relate to customer satisfaction ratings? | Delivery Agent → handles → Delivery → is associated with → Order → has review → Review | Supported |

**Illustrative example (not from the ontology):**

When Mario's Pizza marks the order ready, the platform identifies three available delivery agents within 2 kilometers. It assigns the order to Agent Sarah, who is closest and has high ratings. Sarah travels 5 minutes to Mario's Pizza, confirms pickup, and begins traveling to the customer's home address 3 kilometers away. After 12 minutes, Sarah arrives and hands the order to the customer, who confirms receipt in the app. The platform calculates Sarah's payout: $4 base pay plus $2 distance bonus plus $3 customer tip, totaling $9.

---

### 3.3 Customer Review Submission

**Purpose:** Capture customer feedback on food quality, delivery experience, and overall satisfaction after order completion and update restaurant and delivery agent ratings.

**Trigger:** [Inferred] Customer receives delivered order.

**Participants:**
- [Inferred] Platform System
- Customer

**Steps:**

1. **[Inferred] Platform System** prompts customer to submit review (*Uses: Order*)
2. **Customer** rates food quality (*Uses: Order*)
3. **Customer** rates delivery experience (*Uses: Delivery, Delivery Agent*)
4. **Customer** provides overall rating and optional comment (*Uses: Order, Restaurant*)
5. **Customer** submits review (*Creates: Review*)
6. **[Inferred] Platform System** updates restaurant average rating (*Uses: Restaurant, Review*)
7. **[Inferred] Platform System** updates delivery agent average rating (*Uses: Delivery Agent, Review*)

**Outcome:** Review is recorded and impacts restaurant and delivery agent ratings.

**Rules:**
- An order can have at most one review
- A review is associated with exactly one order
- A review is submitted by exactly one customer
- A review evaluates exactly one restaurant
- A review evaluates exactly one delivery agent

**Diagram 8: Customer Review Submission Process**

```mermaid
flowchart TB
  classDef inferred fill:#fff7e6,stroke:#d48806,stroke-dasharray: 5 5
  
  Start((" ")) --> A1
  
  subgraph L1["Platform System [Inferred]"]
    A1["Prompt customer to submit review"]:::inferred
    A2["Update restaurant average rating"]:::inferred
    A3["Update delivery agent average rating"]:::inferred
  end
  
  subgraph L2["Customer"]
    B1["Rate food quality"]
    B2["Rate delivery experience"]
    B3["Provide overall rating and optional comment"]
    B4["Submit review"]
  end
  
  A1 --> B1 --> B2 --> B3 --> B4 --> A2 --> A3 --> Fin(((" ")))
```

**Business paths covering this process:**

**Path: Customer Order History with Restaurant Performance**

This path connects a customer's order history to restaurant reviews, enabling personalized recommendations and quality correlation analysis.

**Diagram 9: Path 1 - Customer Order History with Restaurant Performance**

```mermaid
flowchart LR
  Customer[Customer]
  Order[Order]
  Restaurant[Restaurant]
  Review[Review]
  
  Customer -->|"1. places many"| Order
  Order -->|"2. is fulfilled by exactly one"| Restaurant
  Restaurant -->|"3. receives review from many"| Review
```

| Path | Business question | Route | Basis |
|------|------------------|-------|-------|
| Customer → Order → Restaurant → Review | What restaurants has a customer ordered from, and how were those restaurants rated? | Customer → places → Order → is fulfilled by → Restaurant → receives review from → Review | Supported |

**Path: Customer Support Issue Resolution**

This path connects customer complaints to the specific restaurants and delivery agents involved in problematic orders, enabling systematic quality issue identification.

**Diagram 10: Path 6 - Customer Support Issue Resolution**

```mermaid
flowchart LR
  Customer[Customer]
  SupportTicket[Support Ticket]
  Order[Order]
  Restaurant[Restaurant]
  Delivery[Delivery]
  DeliveryAgent[Delivery Agent]
  
  Customer -->|"1. raises many"| SupportTicket
  SupportTicket -->|"2. is associated with exactly one"| Order
  Order -->|"3. is fulfilled by exactly one"| Restaurant
  Order -->|"4. has delivery at most one"| Delivery
  Delivery -->|"5. is handled by exactly one"| DeliveryAgent
```

| Path | Business question | Route | Basis |
|------|------------------|-------|-------|
| Customer → Support Ticket → Order → Restaurant | What problems are customers experiencing with orders from specific restaurants? | Customer → raises → Support Ticket → is associated with → Order → is fulfilled by → Restaurant | Supported |
| Customer → Support Ticket → Order → Delivery → Delivery Agent | What problems are customers experiencing with deliveries from specific agents? | Customer → raises → Support Ticket → is associated with → Order → has delivery → Delivery → is handled by → Delivery Agent | Supported |

**Illustrative example (not from the ontology):**

One hour after delivery, the platform prompts the customer to review their order. The customer rates the food quality 5 stars, noting the pizza was hot and delicious. They rate the delivery experience 5 stars, commenting that Sarah was friendly and fast. They provide an overall rating of 5 stars. After submission, the platform recalculates Mario's Pizza average rating from 4.6 to 4.61, and Sarah's average rating from 4.8 to 4.82.

---

## 4. Business Entities

### 4.1 Customer

**What it is:** A registered user of the food delivery platform who places orders and receives deliveries.

**Why it matters:** Customers generate demand and provide revenue. Their satisfaction and retention drive platform growth. Understanding customer preferences, ordering patterns, and feedback enables personalized experiences and targeted marketing.

**What it connects to:**
- A customer places many orders
- A customer has many customer addresses
- A customer submits many reviews
- A customer raises many support tickets

**Which processes use it:**
- Order Placement and Fulfillment (places order)
- Delivery Assignment and Completion (receives delivery)
- Customer Review Submission (submits review)

**Diagram 11: Customer Entity Neighbourhood**

```mermaid
flowchart TB
  Customer[Customer]
  Order[Order]
  Review[Review]
  SupportTicket[Support Ticket]
  CustomerAddress[Customer Address]
  
  Customer -->|"places many"| Order
  Order -->|"is placed by exactly one"| Customer
  Customer -->|"submits many"| Review
  Review -->|"is submitted by exactly one"| Customer
  Customer -->|"raises many"| SupportTicket
  SupportTicket -->|"is raised by exactly one"| Customer
  Customer -->|"has customer address many"| CustomerAddress
  CustomerAddress -->|"belongs to exactly one"| Customer
```

---

### 4.2 Customer Address

**What it is:** A delivery address associated with a customer, capturing street, city, and geographic coordinates.

**Why it matters:** Accurate delivery locations enable successful order fulfillment and route optimization. Multiple addresses per customer support flexibility for home, work, and other delivery destinations.

**What it connects to:**
- A customer address belongs to exactly one customer
- A customer has many customer addresses

**Which processes use it:**
- Order Placement and Fulfillment (confirms delivery address)
- Delivery Assignment and Completion (destination for delivery)

---

### 4.3 Restaurant

**What it is:** A food establishment registered on the platform that prepares and fulfills customer orders.

**Why it matters:** Restaurants are critical suppliers whose menu offerings, quality, and operational performance directly impact customer satisfaction and platform revenue. Restaurant selection, ratings, and fulfillment speed drive customer choice.

**What it connects to:**
- A restaurant fulfills many orders
- A restaurant has many menu sections
- A restaurant has many menu items
- A restaurant has many operating hours
- A restaurant is assigned to many restaurant category mappings
- A restaurant receives many reviews

**Which processes use it:**
- Order Placement and Fulfillment (fulfills order, prepares food)
- Delivery Assignment and Completion (pickup location)
- Customer Review Submission (evaluated by review)

**Diagram 12: Restaurant Entity Neighbourhood**

```mermaid
flowchart TB
  Restaurant[Restaurant]
  Order[Order]
  MenuSection[Menu Section]
  MenuItem[Menu Item]
  OperatingHour[Operating Hour]
  RestaurantCategoryMap[Restaurant Category Map]
  Review[Review]
  
  Restaurant -->|"fulfills many"| Order
  Order -->|"is fulfilled by exactly one"| Restaurant
  Restaurant -->|"has menu section many"| MenuSection
  MenuSection -->|"belongs to exactly one"| Restaurant
  Restaurant -->|"has menu item many"| MenuItem
  MenuItem -->|"is offered by exactly one"| Restaurant
  Restaurant -->|"has operating hour many"| OperatingHour
  OperatingHour -->|"belongs to exactly one"| Restaurant
  Restaurant -->|"is assigned to many"| RestaurantCategoryMap
  RestaurantCategoryMap -->|"belongs to exactly one"| Restaurant
  Restaurant -->|"receives review from many"| Review
  Review -->|"evaluates exactly one"| Restaurant
```

---

### 4.4 Restaurant Category

**What it is:** A classification grouping restaurants by cuisine type or service style.

**Why it matters:** Categories enable customers to discover restaurants that match their preferences and dietary needs. Effective categorization improves search and browsing experiences.

**What it connects to:**
- A restaurant category is referenced by many restaurant category mappings

**Which processes use it:**
- Order Placement and Fulfillment (browse restaurants)

---

### 4.5 Restaurant Category Map

**What it is:** A many-to-many mapping linking a restaurant to one of its assigned categories.

**Why it matters:** Restaurants often serve multiple cuisine types. This mapping enables flexible categorization so a restaurant can appear in Italian, Pizza, and Vegetarian categories simultaneously.

**What it connects to:**
- A restaurant category map belongs to exactly one restaurant
- A restaurant category map references exactly one restaurant category
- A restaurant is assigned to many restaurant category mappings
- A restaurant category is referenced by many restaurant category mappings

**Which processes use it:**
- Order Placement and Fulfillment (browse restaurants)

---

### 4.6 Menu Section

**What it is:** A logical grouping of menu items within a restaurant, such as Appetizers or Desserts.

**Why it matters:** Sections organize the customer browsing experience and reflect how restaurants structure their menus. Well-organized sections improve navigation and ordering efficiency.

**What it connects to:**
- A menu section belongs to exactly one restaurant
- A menu section has many menu items
- A restaurant has many menu sections

**Which processes use it:**
- Order Placement and Fulfillment (browse menu)

---

### 4.7 Menu Item

**What it is:** A food or beverage item offered by a restaurant, with pricing, dietary attributes, and availability.

**Why it matters:** Menu items are the fundamental products customers purchase, directly driving order value and customer choice. Item pricing, descriptions, and dietary information influence purchasing decisions.

**What it connects to:**
- A menu item belongs to exactly one menu section
- A menu item is offered by exactly one restaurant
- A menu item appears in many order items

**Which processes use it:**
- Order Placement and Fulfillment (select items, prepare food)

**Diagram 13: Menu Item Entity Neighbourhood**

```mermaid
flowchart TB
  MenuItem[Menu Item]
  MenuSection[Menu Section]
  Restaurant[Restaurant]
  OrderItem[Order Item]
  
  MenuItem -->|"belongs to exactly one"| MenuSection
  MenuSection -->|"has menu item many"| MenuItem
  MenuItem -->|"is offered by exactly one"| Restaurant
  Restaurant -->|"has menu item many"| MenuItem
  MenuItem -->|"appears in many"| OrderItem
  OrderItem -->|"refers to exactly one"| MenuItem
```

---

### 4.8 Operating Hour

**What it is:** A schedule defining when a restaurant is open for business on specific days.

**Why it matters:** Operating hours determine when customers can place orders and impact delivery capacity planning. Accurate hours prevent failed orders and customer frustration.

**What it connects to:**
- An operating hour belongs to exactly one restaurant
- A restaurant has many operating hours

**Which processes use it:**
- Order Placement and Fulfillment (browse restaurants)

---

### 4.9 Order

**What it is:** A customer purchase request capturing items, fees, totals, and fulfillment status.

**Why it matters:** Orders are the core transaction that generates revenue and triggers all downstream fulfillment activities. Order management affects every aspect of platform operations.

**What it connects to:**
- An order is placed by exactly one customer
- An order is fulfilled by exactly one restaurant
- An order contains many order items
- An order has at most one delivery
- An order is settled by at most one payment
- An order has many order promotions
- An order has at most one review
- An order has many support tickets

**Which processes use it:**
- Order Placement and Fulfillment (created and fulfilled)
- Delivery Assignment and Completion (transported)
- Customer Review Submission (evaluated)

**Diagram 14: Order Entity Neighbourhood**

```mermaid
flowchart TB
  Order[Order]
  Customer[Customer]
  Restaurant[Restaurant]
  OrderItem[Order Item]
  Payment[Payment]
  Delivery[Delivery]
  OrderPromotion[Order Promotion]
  Review[Review]
  SupportTicket[Support Ticket]
  
  Order -->|"is placed by exactly one"| Customer
  Customer -->|"places many"| Order
  Order -->|"is fulfilled by exactly one"| Restaurant
  Restaurant -->|"fulfills many"| Order
  Order -->|"contains many"| OrderItem
  OrderItem -->|"belongs to exactly one"| Order
  Order -->|"is settled by at most one"| Payment
  Payment -->|"settles exactly one"| Order
  Order -->|"has delivery at most one"| Delivery
  Delivery -->|"is associated with exactly one"| Order
  Order -->|"has order promotion many"| OrderPromotion
  OrderPromotion -->|"is applied to exactly one"| Order
  Order -->|"has review at most one"| Review
  Review -->|"is associated with exactly one"| Order
  Order -->|"has support ticket many"| SupportTicket
  SupportTicket -->|"is associated with exactly one"| Order
```

---

### 4.10 Order Item

**What it is:** A line within an order representing a specific menu item, quantity, and price.

**Why it matters:** Order items capture exactly what the customer purchased and enable restaurant preparation and revenue analysis. Line-item detail supports inventory planning and menu performance tracking.

**What it connects to:**
- An order item belongs to exactly one order
- An order item refers to exactly one menu item
- An order contains many order items

**Which processes use it:**
- Order Placement and Fulfillment (added to order, prepared by restaurant)

---

### 4.11 Promotion

**What it is:** A discount offer with eligibility rules and validity periods available to customers.

**Why it matters:** Promotions drive customer acquisition, increase order frequency, and influence purchasing behavior. Effective promotion design and targeting improve marketing return on investment.

**What it connects to:**
- A promotion is referenced by many order promotions

**Which processes use it:**
- Order Placement and Fulfillment (applied at checkout)

---

### 4.12 Order Promotion

**What it is:** A record of a discount applied to a specific order.

**Why it matters:** This application record tracks actual promotion usage, discount amounts, and enables marketing effectiveness analysis. It connects promotion campaigns to revenue impact.

**What it connects to:**
- An order promotion is applied to exactly one order
- An order promotion references exactly one promotion
- An order has many order promotions
- A promotion is referenced by many order promotions

**Which processes use it:**
- Order Placement and Fulfillment (discount applied)

---

### 4.13 Delivery

**What it is:** A fulfillment record tracking agent assignment, timing, distance, and status for transporting an order.

**Why it matters:** Deliveries complete the customer promise and directly impact satisfaction and operational costs. Delivery performance affects customer retention and agent earnings.

**What it connects to:**
- A delivery is associated with exactly one order
- A delivery is handled by exactly one delivery agent
- A delivery has at most one agent payout
- An order has at most one delivery

**Which processes use it:**
- Delivery Assignment and Completion (created and executed)
- Customer Review Submission (evaluated)

---

### 4.14 Delivery Agent

**What it is:** A courier who picks up orders from restaurants and delivers them to customers.

**Why it matters:** Agents provide the logistics capability that differentiates food delivery platforms from traditional restaurant operations. Agent availability, performance, and satisfaction determine delivery capacity and quality.

**What it connects to:**
- A delivery agent handles many deliveries
- A delivery agent receives many agent payouts
- A delivery agent receives many reviews

**Which processes use it:**
- Delivery Assignment and Completion (assigned, transports order)
- Customer Review Submission (evaluated)

**Diagram 15: Delivery Agent Entity Neighbourhood**

```mermaid
flowchart TB
  DeliveryAgent[Delivery Agent]
  Delivery[Delivery]
  AgentPayout[Agent Payout]
  Review[Review]
  
  DeliveryAgent -->|"handles many"| Delivery
  Delivery -->|"is handled by exactly one"| DeliveryAgent
  DeliveryAgent -->|"receives many"| AgentPayout
  AgentPayout -->|"is paid to exactly one"| DeliveryAgent
  DeliveryAgent -->|"receives review from many"| Review
  Review -->|"evaluates exactly one"| DeliveryAgent
```

---

### 4.15 Agent Payout

**What it is:** A compensation record for a delivery agent covering base pay, distance bonuses, and tips.

**Why it matters:** Payouts determine agent earnings, influence agent retention, and represent a significant cost component. Fair and transparent compensation maintains agent supply and quality.

**What it connects to:**
- An agent payout is associated with exactly one delivery
- An agent payout is paid to exactly one delivery agent
- A delivery has at most one agent payout
- A delivery agent receives many agent payouts

**Which processes use it:**
- Delivery Assignment and Completion (calculated and processed)

---

### 4.16 Payment

**What it is:** A financial transaction settling an order through a specific payment method.

**Why it matters:** Payments convert orders into revenue. Successful payment processing is critical to business operations. Payment failures disrupt fulfillment and customer experience.

**What it connects to:**
- A payment settles exactly one order
- An order is settled by at most one payment

**Which processes use it:**
- Order Placement and Fulfillment (authorizes payment)

---

### 4.17 Review

**What it is:** A customer evaluation rating food quality, delivery experience, and overall satisfaction.

**Why it matters:** Reviews influence future customer decisions, provide feedback to restaurants and agents, and indicate service quality. Review ratings drive customer choice and partner performance improvement.

**What it connects to:**
- A review is associated with exactly one order
- A review is submitted by exactly one customer
- A review evaluates exactly one restaurant
- A review evaluates exactly one delivery agent
- An order has at most one review
- A customer submits many reviews
- A restaurant receives many reviews
- A delivery agent receives many reviews

**Which processes use it:**
- Customer Review Submission (created and recorded)

---

### 4.18 Support Ticket

**What it is:** A customer issue report tracking problems, priority, and resolution.

**Why it matters:** Support tickets capture service failures, enable problem resolution, and provide insights into operational weaknesses. Ticket patterns reveal systematic quality issues requiring intervention.

**What it connects to:**
- A support ticket is associated with exactly one order
- A support ticket is raised by exactly one customer
- An order has many support tickets
- A customer raises many support tickets

**Which processes use it:**
- None of the documented processes create or resolve support tickets [Inferred]

---

## 5. How It All Fits Together

Start with a **Customer**. The customer places many **Orders**. Each order is placed by exactly one customer and is fulfilled by exactly one **Restaurant**. The restaurant has many **Menu Sections**, each containing many **Menu Items**. When a customer places an order, they select menu items, creating **Order Items**. Each order item refers to exactly one menu item and belongs to exactly one order. An order contains many order items.

Before finalizing the order, the customer may apply a **Promotion**. The promotion is referenced by an **Order Promotion**, which is applied to exactly one order. An order may have many order promotions applied.

Once submitted, the order is settled by at most one **Payment**. The payment settles exactly one order.

After the restaurant prepares the order, a **Delivery** is created. The delivery is associated with exactly one order, and an order has at most one delivery. The delivery is handled by exactly one **Delivery Agent**, who handles many deliveries. The delivery agent travels to the restaurant, picks up the order, and delivers it to a **Customer Address** that belongs to exactly one customer. A customer has many customer addresses.

Upon delivery completion, the delivery has at most one **Agent Payout**. The agent payout is associated with exactly one delivery and is paid to exactly one delivery agent. A delivery agent receives many agent payouts.

After receiving the order, the customer may submit a **Review**. The review is associated with exactly one order, and an order has at most one review. The review is submitted by exactly one customer, evaluates exactly one restaurant, and evaluates exactly one delivery agent. A customer submits many reviews, a restaurant receives many reviews, and a delivery agent receives many reviews.

If problems arise, the customer raises a **Support Ticket**. The support ticket is associated with exactly one order and is raised by exactly one customer. An order may have many support tickets, and a customer raises many support tickets.

Restaurants are organized by **Restaurant Categories** through **Restaurant Category Maps**. Each restaurant category map belongs to exactly one restaurant and references exactly one restaurant category. A restaurant is assigned to many category mappings, and a restaurant category is referenced by many category mappings. Restaurants also define **Operating Hours**, where each operating hour belongs to exactly one restaurant, and a restaurant has many operating hours.

---

## 6. Business Rules and Policies

**Order Management**

- An order is placed by exactly one customer. A customer may place multiple orders.
- An order is fulfilled by exactly one restaurant. A restaurant may fulfill multiple orders.
- An order contains at least one order item. Each order item belongs to exactly one order.
- An order item refers to exactly one menu item. A menu item may appear in multiple order items.

*Why it matters:* These rules ensure every order has clear ownership and content, enabling accurate fulfillment and revenue tracking.

**Menu Structure**

- A menu item belongs to exactly one menu section. A menu section belongs to exactly one restaurant. A menu item is offered by exactly one restaurant.
- A menu section has many menu items. A restaurant has many menu sections and many menu items.

*Why it matters:* This structure maintains menu organization and ensures items are correctly associated with their offering restaurant.

**Delivery and Fulfillment**

- An order has at most one delivery record. A delivery is associated with exactly one order.
- A delivery is handled by exactly one delivery agent. A delivery agent may handle multiple deliveries.

*Why it matters:* These rules ensure clear responsibility for each delivery and prevent duplicate or conflicting assignments.

**Agent Compensation**

- A delivery has at most one agent payout record. An agent payout is associated with exactly one delivery and is paid to exactly one delivery agent.
- A delivery agent receives multiple agent payouts over time.

*Why it matters:* This ensures each delivery generates exactly one payout and agents receive proper compensation for their work.

**Payment Processing**

- An order is settled by at most one payment. A payment settles exactly one order.

*Why it matters:* This prevents duplicate charges and ensures each order has clear payment status.

**Promotions**

- An order may have zero or more promotions applied. Each order promotion is applied to exactly one order and references exactly one promotion definition.
- A promotion may be referenced by multiple order promotions.

*Why it matters:* This allows flexible discount application while tracking which specific promotion offers drive usage.

**Reviews and Feedback**

- An order can have at most one review. A review is associated with exactly one order, submitted by exactly one customer, evaluates exactly one restaurant, and evaluates exactly one delivery agent.
- A customer submits many reviews. A restaurant receives many reviews. A delivery agent receives many reviews.

*Why it matters:* This ensures each order receives one consolidated review while enabling performance tracking across multiple orders for restaurants and agents.

**Customer Support**

- An order may have zero or more support tickets. A support ticket is associated with exactly one order and is raised by exactly one customer.
- A customer may raise many support tickets.

*Why it matters:* This allows multiple issues to be reported for a single order while maintaining clear linkage between problems and their source orders.

**Restaurant Categorization**

- A restaurant is assigned to one or more category mappings. Each restaurant category map belongs to exactly one restaurant and references exactly one restaurant category.
- A restaurant category may be referenced by multiple category mappings.

*Why it matters:* This enables flexible multi-category classification so restaurants appear in all relevant search and browse results.

**Operating Hours**

- A restaurant has operating hours defined for each day of the week. Each operating hour record belongs to exactly one restaurant.

*Why it matters:* This ensures customers can only order when restaurants are open and supports capacity planning.

**Customer Addresses**

- A customer can have one or more delivery addresses. Each customer address belongs to exactly one customer.

*Why it matters:* This supports delivery flexibility while maintaining clear ownership of address information.

---

## 7. Business Glossary

**Address Type:** Classification of a customer address, such as Home or Work.

**Agent Payout:** A payout record for a delivery agent covering base pay, distance bonus, tip, and total amount for a delivery.

**Channel:** Order placement channel, such as Mobile App, Web, or Partner Platform.

**Customer:** A registered user of the food delivery platform who places orders and receives deliveries.

**Customer Address:** A delivery address associated with a customer, capturing street, city, and geographic coordinates.

**Delivery:** A delivery record tracking the agent assignment, status, timing, and distance for fulfilling an order.

**Delivery Agent:** A courier registered on the platform who picks up and delivers orders to customers.

**Delivery Status:** Indicates the current state of a delivery, such as In Transit or Delivered.

**Discount Type:** Type of promotion discount, such as Percentage or Fixed Amount.

**Menu Item:** A food or beverage item offered by a restaurant, with pricing, dietary attributes, and availability.

**Menu Section:** A logical grouping of menu items within a restaurant, such as Appetizers or Desserts.

**Operating Hour:** A record defining the opening and closing times of a restaurant for a specific day of the week.

**Order:** A customer order placed on the platform, capturing totals, fees, status, and timestamps.

**Order Item:** A line item within a customer order representing a specific menu item, quantity, and price.

**Order Promotion:** A record of a promotion applied to a specific order, capturing the discount amount and application time.

**Order Status:** Indicates the current state of an order, such as Placed, Delivered, or Cancelled.

**Payment:** A payment transaction record for an order, capturing method, amount, status, and processing details.

**Payment Method:** Method used for payment transactions, such as Credit Card or Digital Wallet.

**Payment Status:** Indicates the current state of a payment transaction, such as Authorized or Settled.

**Payout Status:** Indicates the current state of an agent payout, such as Pending or Completed.

**Priority:** Urgency level of a support ticket, such as Low, Medium, or High.

**Promotion:** A discount offer with eligibility rules, validity dates, and usage limits available to customers.

**Restaurant:** A food establishment registered on the platform that prepares and fulfills customer orders.

**Restaurant Category:** A classification grouping restaurants by cuisine type or service style.

**Restaurant Category Map:** A many-to-many mapping record linking a restaurant to one of its assigned categories.

**Review:** A customer review rating food quality, delivery experience, and overall satisfaction for an order.

**Support Ticket:** A customer support ticket tracking an issue, its priority, resolution status, and resolution notes.

**Support Ticket Category:** Classification of support issues, such as Delivery Problem or Payment Issue.

**Support Ticket Status:** Current state of a support ticket, such as Open, In Progress, or Resolved.

**Vehicle Type:** Type of vehicle used by a delivery agent, such as Bike or Car.

---

## 8. Open Questions for Business Review

1. **Order Placement Trigger (applies to: Order Placement and Fulfillment):** What specific event or action triggers the order placement process? Is it when the customer opens the app, when they view a restaurant, or when they begin adding items to cart? *Owner: Product Manager*

2. **Payment Authorization Role (applies to: Order Placement and Fulfillment):** Which system or role processes payment authorization? Is this handled by an internal platform system, a third-party payment processor, or a combination? *Owner: Payments Lead*

3. **Delivery Trigger (applies to: Delivery Assignment and Completion):** What specific event triggers delivery assignment? Is it automatic when the restaurant marks the order ready, or does it require additional confirmation or delay? *Owner: Operations Manager*

4. **Delivery Agent Assignment Logic (applies to: Delivery Assignment and Completion):** How are delivery agents identified and assigned? What criteria determine which agent receives an order (proximity, ratings, availability, workload)? Can agents decline assignments? *Owner: Logistics Manager*

5. **Agent Payout Calculation Rules (applies to: Delivery Assignment and Completion):** How are base pay, distance bonuses, and tips calculated? What are the specific formulas and thresholds? *Owner: Finance Manager*

6. **Review Trigger (applies to: Customer Review Submission):** When and how is the customer prompted to submit a review? Is it immediate upon delivery, after a delay, or when they next open the app? *Owner: Customer Experience Manager*

7. **Rating Update Mechanism (applies to: Customer Review Submission):** How are restaurant and delivery agent average ratings updated? Is it a simple average, weighted by recency, or calculated differently? *Owner: Analytics Lead*

8. **Order Cancellation Process:** Who can cancel orders (customer, restaurant, agent, platform), under what conditions, and how are refunds and agent compensation handled? *Owner: Operations Manager*

9. **Restaurant Onboarding and Approval:** How do restaurants join the platform, what verification process do they undergo, and who manages restaurant partnerships? *Owner: Restaurant Partnerships Manager*

10. **Payment Failure Handling:** What happens when payments fail? How are retry attempts managed, are orders cancelled or held, and how are customers notified? *Owner: Payments Lead*

11. **Promotion Eligibility Validation:** Who creates promotions, how is eligibility validated at order time, what happens when usage limits are reached, and how are conflicting promotions handled? *Owner: Marketing Manager*

12. **Menu Item Availability Management:** Who updates menu item availability (restaurant or platform), how is real-time inventory managed, and how are substitutions handled when items become unavailable after ordering? *Owner: Restaurant Operations Manager*

13. **Support Ticket Assignment and Escalation:** Who handles support tickets, how are tickets assigned to support staff, what escalation procedures exist for high-priority issues, and what service level agreements govern resolution times? *Owner: Customer Support Manager*

14. **Review Moderation:** Are reviews moderated before publication, how can restaurants or agents dispute unfair reviews, and how are fraudulent reviews detected? *Owner: Trust and Safety Manager*

15. **Agent Payout Timing:** Are agents paid per delivery or in batches, what is the payout frequency (daily, weekly), and what payment methods are used for agent compensation? *Owner: Finance Manager*

---

## 9. Review Checklist

**Order Placement and Fulfillment Process**
- [ ] Verify that the trigger for order placement is correct and complete
- [ ] Confirm that the Platform System role and its responsibilities are accurate
- [ ] Validate that payment authorization occurs at the correct step in the process
- [ ] Review whether any steps are missing between order submission and restaurant acceptance
- [ ] Confirm that the entities used and created at each step are correct
- [ ] Verify that the outcome accurately describes the end state

**Delivery Assignment and Completion Process**
- [ ] Verify that the trigger for delivery assignment is correct
- [ ] Confirm that the Platform System role and agent assignment logic are accurate
- [ ] Validate that all steps in the delivery journey are captured
- [ ] Review whether customer confirmation is required or automatic
- [ ] Confirm that agent payout calculation occurs at the correct point
- [ ] Verify that the entities used and created at each step are correct

**Customer Review Submission Process**
- [ ] Verify that the trigger for review prompts is correct
- [ ] Confirm that the Platform System role in rating updates is accurate
- [ ] Validate that the review submission steps match actual customer experience
- [ ] Review whether rating calculations are correctly described
- [ ] Confirm that the entities used and created at each step are correct
- [ ] Verify that the outcome accurately describes the impact on ratings

**Customer Order History with Restaurant Performance Path**
- [ ] Verify that the path correctly connects customers to restaurant reviews through orders
- [ ] Confirm that the relationship quantities (exactly one, many) are accurate
- [ ] Validate that this path supports the stated business question
- [ ] Review whether any intermediate entities are missing from the path

**Menu Item Performance Through Orders Path**
- [ ] Verify that the path correctly connects menu items to customers through order items and orders
- [ ] Confirm that the relationship quantities are accurate
- [ ] Validate that this path supports menu performance analysis
- [ ] Review whether any intermediate entities are missing from the path

**Delivery Agent Compensation and Performance Path**
- [ ] Verify that the path correctly connects delivery agents to payouts and reviews
- [ ] Confirm that the relationship quantities are accurate
- [ ] Validate that this path supports agent performance and compensation analysis
- [ ] Review whether any intermediate entities are missing from the path

**Promotion Effectiveness Path**
- [ ] Verify that the path correctly connects customers to promotions through orders and order promotions
- [ ] Confirm that the relationship quantities are accurate
- [ ] Validate that this path supports promotion effectiveness measurement
- [ ] Review whether any intermediate entities are missing from the path

**Restaurant Menu Structure Path**
- [ ] Verify that the path correctly connects restaurants to order items through menu sections and menu items
- [ ] Confirm that the relationship quantities are accurate
- [ ] Validate that this path supports menu structure analysis
- [ ] Review whether any intermediate entities are missing from the path

**Customer Support Issue Resolution Path**
- [ ] Verify that the path correctly connects customers to restaurants and delivery agents through support tickets, orders, and deliveries
- [ ] Confirm that the relationship quantities are accurate
- [ ] Validate that this path supports quality issue identification
- [ ] Review whether any intermediate entities are missing from the path

**Customer Entity**
- [ ] Verify that the description accurately captures what a customer is and why they matter
- [ ] Confirm that all relationships involving customers are listed
- [ ] Validate that the processes using customers are correctly identified
- [ ] Review whether any important connections are missing

**Customer Address Entity**
- [ ] Verify that the description accurately captures what a customer address is and why it matters
- [ ] Confirm that all relationships involving customer addresses are listed
- [ ] Validate that the processes using customer addresses are correctly identified

**Restaurant Entity**
- [ ] Verify that the description accurately captures what a restaurant is and why it matters
- [ ] Confirm that all relationships involving restaurants are listed
- [ ] Validate that the processes using restaurants are correctly identified
- [ ] Review whether any important connections are missing

**Restaurant Category and Restaurant Category Map Entities**
- [ ] Verify that the descriptions accurately capture the purpose of categories and mappings
- [ ] Confirm that the many-to-many relationship through mappings is correctly described
- [ ] Validate that the processes using these entities are correctly identified

**Menu Section and Menu Item Entities**
- [ ] Verify that the descriptions accurately capture the menu structure
- [ ] Confirm that all relationships involving menu sections and items are listed
- [ ] Validate that the processes using these entities are correctly identified
- [ ] Review whether the menu hierarchy is correctly represented

**Operating Hour Entity**
- [ ] Verify that the description accurately captures what operating hours are and why they matter
- [ ] Confirm that all relationships involving operating hours are listed
- [ ] Validate that the processes using operating hours are correctly identified

**Order Entity**
- [ ] Verify that the description accurately captures what an order is and why it matters
- [ ] Confirm that all relationships involving orders are listed (should be many)
- [ ] Validate that the processes using orders are correctly identified
- [ ] Review whether any important connections are missing

**Order Item Entity**
- [ ] Verify that the description accurately captures what an order item is and why it matters
- [ ] Confirm that all relationships involving order items are listed
- [ ] Validate that the processes using order items are correctly identified

**Promotion and Order Promotion Entities**
- [ ] Verify that the descriptions accurately capture the difference between promotion definitions and applications
- [ ] Confirm that all relationships involving promotions are listed
- [ ] Validate that the processes using promotions are correctly identified

**Delivery Entity**
- [ ] Verify that the description accurately captures what a delivery is and why it matters
- [ ] Confirm that all relationships involving deliveries are listed
- [ ] Validate that the processes using deliveries are correctly identified
- [ ] Review whether the at-most-one relationship with orders is correctly explained

**Delivery Agent Entity**
- [ ] Verify that the description accurately captures what a delivery agent is and why they matter
- [ ] Confirm that all relationships involving delivery agents are listed
- [ ] Validate that the processes using delivery agents are correctly identified

**Agent Payout Entity**
- [ ] Verify that the description accurately captures what an agent payout is and why it matters
- [ ] Confirm that all relationships involving agent payouts are listed
- [ ] Validate that the processes using agent payouts are correctly identified

**Payment Entity**
- [ ] Verify that the description accurately captures what a payment is and why it matters
- [ ] Confirm that all relationships involving payments are listed
- [ ] Validate that the processes using payments are correctly identified
- [ ] Review whether the at-most-one relationship with orders is correctly explained

**Review Entity**
- [ ] Verify that the description accurately captures what a review is and why it matters
- [ ] Confirm that all relationships involving reviews are listed (should include customer, order, restaurant, delivery agent)
- [ ] Validate that the processes using reviews are correctly identified

**Support Ticket Entity**
- [ ] Verify that the description accurately captures what a support ticket is and why it matters
- [ ] Confirm that all relationships involving support tickets are listed
- [ ] Validate whether any process should create or resolve support tickets
- [ ] Review whether support ticket handling is missing from the documented processes

**Business Rules**
- [ ] Verify that all cardinality rules match the ontology relationships
- [ ] Confirm that the "why it matters" explanations are clear and business-focused
- [ ] Validate that rules are grouped logically by theme
- [ ] Review whether any important business constraints are missing