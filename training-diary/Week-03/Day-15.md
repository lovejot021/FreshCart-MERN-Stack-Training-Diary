# Day 15 – Shopping cart and browser storage

| Training detail | Information |
|---|---|
| Date | 10/07/2026 (Friday) |
| Project | FreshCart – E-Commerce Grocery Platform |
| Training organisation | Sensation Software Solutions Pvt. Ltd., Mohali |
| Training programme | MERN Stack Development |
| Trainee | Lovejot Singh |
| Session | Day 15 of the diary sequence (Week 03) |

## 1. Today's objective
Today I am concentrating on the shopping cart and the way cart changes are shared across FreshCart pages.

## 2. Work carried out today

| S. No. | Activity | Today's progress / notes |
|---:|---|---|
| 1 | I reviewed the add-to-cart action and how selected products are represented in cart state. | Each cart entry needs a product reference and selected quantity. |
| 2 | I examined quantity updates and item removal. | The item count and subtotal need to respond when cart contents change. |
| 3 | I reviewed the use of React Context and browser local storage for cart persistence. | Cart state can remain available when the customer navigates or refreshes the page. |

## 3. Progress by the end of today's session

| S. No. | Work item | Progress recorded today |
|---:|---|---|
| 1 | **Cart action map** | Add, update and remove operations identified. |
| 2 | **Cart persistence notes** | Shared cart state and local storage usage reviewed. |

## 4. What I learned / observed today
The cart is shared across customer pages, so its state and calculated totals need to remain consistent.

## 5. Notes and next session plan

**Today's observation:** I am keeping quantity limits and price recalculation in mind before moving into checkout.

**Next session:** Next session I plan to begin backend work with Node.js and Express.js.

## 6. Related project files
- `frontend/context/CartContext.jsx`
- `frontend/pages/Cart.jsx`
- `frontend/services/orderService.js`

## 7. Trainer review

| Trainer / Mentor | Remarks | Signature |
|---|---|---|
| ____________________ |  |  |

**Student:** Lovejot Singh  
**Student signature:** ____________________

---
*Daily session-log format. Add only genuine screenshots, test outputs, code changes or trainer comments for this session.*
