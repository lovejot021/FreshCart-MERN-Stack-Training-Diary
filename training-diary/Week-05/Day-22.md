# Day 22 – Checkout, delivery details and payment selection

| Training detail | Information |
|---|---|
| Date | 21/07/2026 (Tuesday) |
| Project | FreshCart – E-Commerce Grocery Platform |
| Training organisation | Sensation Software Solutions Pvt. Ltd., Mohali |
| Training programme | MERN Stack Development |
| Trainee | Lovejot Singh |
| Session | Day 22 of the diary sequence (Week 05) |

## 1. Today's objective
Today I am reviewing the checkout process and the information FreshCart needs before an order can be placed.

## 2. Work carried out today

| S. No. | Activity | Today's progress / notes |
|---:|---|---|
| 1 | I examined the shipping fields for customer name, phone, address, city and postal code. | These details identify where the order should be delivered. |
| 2 | I reviewed the Cash on Delivery and demonstration Online Payment choices, including UPI, card and net-banking form fields. | The form records a selected payment method and validates the entered format. |
| 3 | I reviewed Standard Delivery and Express (Under 10 mins) selection and the related delivery-time information. | The selected delivery type affects the order details shown to the customer. |

## 3. Progress by the end of today's session

| S. No. | Work item | Progress recorded today |
|---:|---|---|
| 1 | **Checkout field list** | Required shipping information recorded. |
| 2 | **Payment and delivery review** | Available payment and delivery selections mapped. |

## 4. What I learned / observed today
Checkout should validate the delivery information before sending an order. The online payment flow in this project is simulated and is not connected to a real payment gateway.

## 5. Notes and next session plan

**Today's observation:** No real card details or CVV should be used in this demonstration project or stored in repository examples.

**Next session:** Next session I plan to follow the order creation logic, price calculation, stock validation and tracking records.

## 6. Related project files
- `frontend/pages/Checkout.jsx`
- `frontend/components/PaymentMethodForm.jsx`
- `backend/controllers/orderController.js`

## 7. Trainer review

| Trainer / Mentor | Remarks | Signature |
|---|---|---|
| ____________________ |  |  |

**Student:** Lovejot Singh  
**Student signature:** ____________________

---
*Daily session-log format. Add only genuine screenshots, test outputs, code changes or trainer comments for this session.*
