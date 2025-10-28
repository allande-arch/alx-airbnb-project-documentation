# Airbnb Clone – Use Case Diagram  
**Task 1: Design the Use Case Diagram of the Features and Functionalities**  
**Directory:** `use-case-diagram/`  
**File:** `README.md`

---

## Objective

This document presents a **UML Use Case Diagram** that models the **key interactions** between **actors** and the **Airbnb Clone system**, based on the core functionalities defined in the project requirements.

The diagram captures **all major use cases** including user authentication, property management, booking, payment, reviews, and admin controls.

---

## Actors

| Actor | Description |
|-------|-----------|
| **Guest** | Unregistered or registered user who searches and books properties |
| **Host** | Registered user who lists and manages rental properties |
| **Admin** | System administrator with full oversight and control |
| **Payment Gateway** | External service (e.g., Stripe, PayPal) |
| **Notification Service** | External email/SMS provider (e.g., SendGrid) |

---

## Use Cases

| Use Case | Actor | Description |
|--------|-------|-----------|
| Register | Guest, Host | Create a new account (guest or host role) |
| Login | Guest, Host, Admin | Authenticate using email/password or OAuth |
| Search Properties | Guest | Find listings by location, dates, price, amenities |
| View Property Details | Guest, Host | View full listing with images, reviews, availability |
| Create Booking | Guest | Reserve a property for specific dates |
| Make Payment | Guest | Complete payment via secure gateway |
| Cancel Booking | Guest, Host | Cancel reservation per policy |
| Leave Review | Guest | Submit rating and feedback after stay |
| Add Property | Host | Create a new property listing with photos and details |
| Edit/Delete Property | Host | Update or remove own listings |
| Respond to Review | Host | Reply to guest reviews |
| Manage Users | Admin | View, ban, or promote users |
| Monitor Bookings & Payments | Admin | View system-wide analytics and transactions |

---

## Relationships

- `Create Booking` → **includes** → `Check Availability`  
- `Create Booking` → **includes** → `Make Payment`  
- `Leave Review` → **extends** → `Respond to Review` (optional)  
- `Make Payment` → interacts with **Payment Gateway**  
- `Create Booking`, `Cancel Booking` → trigger **Notification Service**

---

## Visual Diagram

![Airbnb Clone Use Case Diagram](./use-case-diagram.png)

> **Source File:** [`use-case-diagram.drawio`](./use-case-diagram.drawio)  
> **Tool Used:** Draw.io  
> **Export Format:** PNG (high resolution) + Editable `.drawio`

---

## Directory Contents
