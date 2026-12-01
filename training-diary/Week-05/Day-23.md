# Day 23 – Order creation, stock update and order tracking

| Training detail | Information |
|---|---|
| Date | 22/07/2026 (Wednesday) |
| Project | FreshCart – E-Commerce Grocery Platform |
| Training organisation | Sensation Software Solutions Pvt. Ltd., Mohali |
| Training programme | MERN Stack Development |
| Trainee | Lovejot Singh |
| Session | Day 23 of the diary sequence (Week 05) |

## 1. Today's objective
Today I am tracing what happens after a customer submits checkout and how the order is saved and tracked.

## 2. Work carried out today

| S. No. | Activity | Today's progress / notes |
|---:|---|---|
| 1 | I reviewed server-side checks for an authenticated user, non-empty cart, valid products, quantities and available stock. | The server verifies order information before creating the record. |
| 2 | I examined the order total and delivery-fee calculation and the stock update after order creation. | The backend calculates the order values from verified product records. |
| 3 | I reviewed customer order history, tracking details, delivery-partner information and tracking status history. | The order record stores information needed for later review and tracking. |

## 3. Progress by the end of today's session

| S. No. | Work item | Progress recorded today |
|---:|---|---|
| 1 | **Order workflow** | Validation, order creation and stock-update sequence mapped. |
| 2 | **Tracking data notes** | Status, delivery and partner fields reviewed. |

## 4. What I learned / observed today
The backend should use verified product information and stock values rather than trusting totals sent by the browser.

## 5. Notes and next session plan

**Today's observation:** I am keeping the order status sequence clear: Placed, Confirmed, Packed, Out for delivery, Delivered or Cancelled.

**Next session:** Next session I plan to review the administrator dashboard and how product and order records are managed.

## 6. Related project files
- `backend/controllers/orderController.js`
- `backend/models/Order.js`
- `frontend/pages/MyOrders.jsx`
- `frontend/pages/TrackOrder.jsx`
- `frontend/components/OrderTracker.jsx`

## 7. Trainer review

| Trainer / Mentor | Remarks | Signature |
|---|---|---|
| ____________________ |  |  |

**Student:** Lovejot Singh  
**Student signature:** ____________________

---
*Daily session-log format. Add only genuine screenshots, test outputs, code changes or trainer comments for this session.*
