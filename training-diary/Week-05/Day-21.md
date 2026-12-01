# Day 21 – Frontend and backend API integration

| Training detail | Information |
|---|---|
| Date | 20/07/2026 (Monday) |
| Project | FreshCart – E-Commerce Grocery Platform |
| Training organisation | Sensation Software Solutions Pvt. Ltd., Mohali |
| Training programme | MERN Stack Development |
| Trainee | Lovejot Singh |
| Session | Day 21 of the diary sequence (Week 05) |

## 1. Today's objective
Today I am tracing the connection between React pages, Axios service modules and Express API routes.

## 2. Work carried out today

| S. No. | Activity | Today's progress / notes |
|---:|---|---|
| 1 | I reviewed the Axios client and the configurable API base URL. | The frontend can use a configured backend address. |
| 2 | I examined the product, authentication and order service modules. | Service functions keep HTTP requests separate from the page components. |
| 3 | I reviewed the request interceptor that attaches the stored bearer token to protected requests. | Authenticated requests carry the token in the Authorization header. |

## 3. Progress by the end of today's session

| S. No. | Work item | Progress recorded today |
|---:|---|---|
| 1 | **API service map** | Axios client and service modules linked to their backend route groups. |
| 2 | **Request flow notes** | Frontend request, authentication header and API response path outlined. |

## 4. What I learned / observed today
The service layer keeps network communication organised and allows the page components to focus on displaying and updating interface data.

## 5. Notes and next session plan

**Today's observation:** I am checking that the frontend API URL matches the backend server address used in the local development environment.

**Next session:** Next session I plan to review the checkout form and the information required to submit an order.

## 6. Related project files
- `frontend/services/api.js`
- `frontend/services/authService.js`
- `frontend/services/productService.js`
- `frontend/services/orderService.js`

## 7. Trainer review

| Trainer / Mentor | Remarks | Signature |
|---|---|---|
| ____________________ |  |  |

**Student:** Lovejot Singh  
**Student signature:** ____________________

---
*Daily session-log format. Add only genuine screenshots, test outputs, code changes or trainer comments for this session.*
