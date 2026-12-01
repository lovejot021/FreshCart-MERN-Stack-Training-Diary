# Day 19 – Product database operations and CRUD

| Training detail | Information |
|---|---|
| Date | 16/07/2026 (Thursday) |
| Project | FreshCart – E-Commerce Grocery Platform |
| Training organisation | Sensation Software Solutions Pvt. Ltd., Mohali |
| Training programme | MERN Stack Development |
| Trainee | Lovejot Singh |
| Session | Day 19 of the diary sequence (Week 04) |

## 1. Today's objective
Today I am concentrating on the product controller and the database operations used by the catalogue and administrator screens.

## 2. Work carried out today

| S. No. | Activity | Today's progress / notes |
|---:|---|---|
| 1 | I reviewed product listing and product-by-ID queries. | These operations support the shop page and product detail page. |
| 2 | I examined search and category filters passed through query parameters. | The backend prepares a filter based on the customer selection. |
| 3 | I reviewed create, update and delete product operations used by administrator functions. | Product records can be maintained through protected API endpoints. |

## 3. Progress by the end of today's session

| S. No. | Work item | Progress recorded today |
|---:|---|---|
| 1 | **Product operation map** | Read and CRUD operations identified in the product controller. |
| 2 | **Filter notes** | Keyword, category and featured filters reviewed. |

## 4. What I learned / observed today
CRUD operations cover creating, reading, updating and deleting records; the server should validate the request before changing database data.

## 5. Notes and next session plan

**Today's observation:** I am checking how administrator-only product changes are separated from public product browsing.

**Next session:** Next session I plan to review account registration, password hashing and the login process.

## 6. Related project files
- `backend/controllers/productController.js`
- `backend/routes/productRoutes.js`
- `backend/models/Product.js`

## 7. Trainer review

| Trainer / Mentor | Remarks | Signature |
|---|---|---|
| ____________________ |  |  |

**Student:** Lovejot Singh  
**Student signature:** ____________________

---
*Daily session-log format. Add only genuine screenshots, test outputs, code changes or trainer comments for this session.*
