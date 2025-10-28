# Airbnb Clone – User Stories  
**Derived from Use Case Diagram (Task 1)**

---

## US-01: Register Account  
**As a Guest or Host**, I want to **register with email and password** so that I can **access platform features**.  
**Acceptance Criteria:**  
- Valid email and password (8+ chars, 1 number, 1 letter)  
- Email must be unique  
- Password stored as hash  
- Role selected: guest or host  
- Confirmation email sent  
- Auto-login after registration  

---

## US-02: Create Property Listing  
**As a Host**, I want to **add a new property** with title, description, price, location, and photos so that **guests can find and book it**.  
**Acceptance Criteria:**  
- Must be logged in as host  
- All required fields filled  
- At least 1 photo uploaded  
- Price per night > 0  
- Location validated (autocomplete)  
- Listing appears in search results  

---

## US-03: Search Properties  
**As a Guest**, I want to **search for properties** by location, dates, number of guests, and price range so that I can **find suitable stays**.  
**Acceptance Criteria:**  
- Search by city or address  
- Date range picker with availability check  
- Filter by guest count, price, amenities  
- Results paginated and sortable  
- Real-time availability shown  

---

## US-04: Book a Property  
**As a Guest**, I want to **book a property for specific dates** so that I can **secure my accommodation**.  
**Acceptance Criteria:**  
- Select check-in and check-out dates  
- System prevents double-booking  
- Total price calculated (nights × price + fees)  
- Booking status set to "pending"  
- Confirmation email sent to guest and host  

---

## US-05: Make Payment  
**As a Guest**, I want to **pay securely** using credit card or PayPal so that my **booking is confirmed**.  
**Acceptance Criteria:**  
- Redirect to secure payment gateway  
- Payment processed server-side  
- On success: booking → "confirmed"  
- Receipt emailed  
- Host notified of payment  

---

## US-06: Cancel Booking  
**As a Guest**, I want to **cancel a booking** before check-in so that I can **get a refund if plans change**.  
**Acceptance Criteria:**  
- Cancellation allowed per policy (e.g., 48h before)  
- Refund amount calculated  
- Booking status → "canceled"  
- Payment refunded  
- Both parties notified  

---

## US-07: Leave Review  
**As a Guest**, I want to **leave a review and rating** after my stay so that I can **share my experience**.  
**Acceptance Criteria:**  
- Review form available only after checkout  
- Rating: 1–5 stars  
- Comment required (min 50 chars)  
- One review per booking  
- Review visible on property page  

---

## US-08: Edit Property  
**As a Host**, I want to **edit or delete my listing** so that I can **keep information accurate**.  
**Acceptance Criteria:**  
- Only owner can edit/delete  
- Changes reflected instantly  
- Deletion cancels future bookings with notice  
- Audit log of changes  

---

## US-09: Admin Manage Users  
**As an Admin**, I want to **view and manage users** so that I can **moderate the platform**.  
**Acceptance Criteria:**  
- View all users with role and status  
- Ban, suspend, or promote users  
- View user activity  
- Actions logged  

---

## US-10: Receive Notifications  
**As a Guest or Host**, I want to **receive email notifications** for booking events so that I **stay informed**.  
**Acceptance Criteria:**  
- Booking confirmed → email  
- Payment received → host  
- Cancellation → both  
- Review posted → host alert  