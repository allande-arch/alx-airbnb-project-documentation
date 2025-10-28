# Airbnb Clone Backend – Features and Functionalities  
**Task 0: Documenting Project Features and Functionalities**  
**Directory:** `features-and-functionalities/`  
**File:** `README.md`

---

## Objective

This document outlines the **complete set of features and functionalities** required for the **Airbnb Clone backend**, as defined in the official project requirements.

It serves as a **functional specification** for developers, ensuring all core, technical, and non-functional requirements are clearly documented and visualized.

---

## Core Functionalities

| Feature | Description | Key Endpoints (REST) |
|--------|-------------|------------------------|
| **1. User Management** | Registration, login, profile updates | `POST /api/auth/register`, `POST /api/auth/login`, `PATCH /api/users/me` |
| | OAuth support (Google, Facebook) | `GET /api/auth/google` |
| | Role-based access (guest, host, admin) | Middleware: `requireRole('host')` |

| **2. Property Listings** | Hosts create, edit, delete listings | `POST /api/properties`, `PUT /api/properties/:id`, `DELETE /api/properties/:id` |
| | Upload images (via Cloudinary/S3) | `POST /api/properties/:id/images` |

| **3. Search & Filtering** | Location, price, guests, amenities | `GET /api/properties?location=NYC&price=100-500&guests=4` |
| | Pagination & sorting | `?page=2&limit=10&sort=price` |

| **4. Booking System** | Book dates, prevent overlaps | `POST /api/bookings` |
| | Cancel booking (policy-based) | `DELETE /api/bookings/:id` |
| | Status tracking | `status: pending → confirmed → completed` |

| **5. Payments** | Secure checkout via Stripe/PayPal | `POST /api/payments/checkout` |
| | Host payouts after stay | `POST /api/payments/payout` |
| | Multi-currency support | `currency: USD, EUR, GBP` |

| **6. Reviews & Ratings** | Post-stay reviews only | `POST /api/reviews` (after booking end) |
| | Host reply to reviews | `POST /api/reviews/:id/reply` |

| **7. Notifications** | Email + in-app alerts | Webhooks: `booking.confirmed`, `payment.success` |
| | Real-time (optional via WebSocket) | `ws://notifications` |

| **8. Admin Dashboard** | Monitor users, listings, revenue | `GET /api/admin/users`, `GET /api/admin/analytics` |

---

## Technical Requirements

| Component | Technology |
|---------|------------|
| **Database** | MySQL / PostgreSQL (Relational) |
| **API** | RESTful + Optional GraphQL |
| **Auth** | JWT + Refresh Tokens |
| **File Storage** | AWS S3 or Cloudinary |
| **Email** | SendGrid / Mailgun |
| **Caching** | Redis (search results, sessions) |
| **Testing** | PyTest (unit + integration) |

---

## Non-Functional Requirements

| Requirement | Implementation |
|-----------|----------------|
| **Security** | HTTPS, password hashing (bcrypt), rate limiting, CORS |
| **Scalability** | Microservices-ready, load balancer, horizontal scaling |
| **Performance** | Query indexing, Redis caching, lazy loading |
| **Reliability** | Input validation, error logging, automated tests |

---

## Database Schema Overview

```mermaid
graph TD
    U[User] -->|hosts| P[Property]
    U -->|books| B[Booking]
    P -->|has| B
    B -->|has| PAY[Payment]
    P -->|receives| R[Review]
    U -->|writes| R
 U -->|sends| M[Message]
    U -->|receives| M