# Day 18 – MongoDB connection and Mongoose models

| Training detail | Information |
|---|---|
| Date | 15/07/2026 (Wednesday) |
| Project | FreshCart – E-Commerce Grocery Platform |
| Training organisation | Sensation Software Solutions Pvt. Ltd., Mohali |
| Training programme | MERN Stack Development |
| Trainee | Lovejot Singh |
| Session | Day 18 of the diary sequence (Week 04) |

## 1. Today's objective
Today I am working through how FreshCart stores application data in MongoDB and accesses it through Mongoose.

## 2. Work carried out today

| S. No. | Activity | Today's progress / notes |
|---:|---|---|
| 1 | I reviewed MongoDB collections and documents. | The users, products and orders collections hold the main application records. |
| 2 | I examined the database connection module and its use of the MONGO_URI environment variable. | The connection value stays outside the source code. |
| 3 | I reviewed the Mongoose model files and how schemas describe application data. | Schemas provide a consistent structure for records stored by the application. |

## 3. Progress by the end of today's session

| S. No. | Work item | Progress recorded today |
|---:|---|---|
| 1 | **Database collection map** | Users, products and orders collections identified. |
| 2 | **Connection configuration notes** | Environment-based database connection reviewed. |

## 4. What I learned / observed today
MongoDB stores records as documents, while Mongoose helps define schemas and perform database operations from Node.js.

## 5. Notes and next session plan

**Today's observation:** The supplied Atlas screenshots show the three main collections. Private connection details must remain out of the repository.

**Next session:** Next session I plan to look more closely at product queries and CRUD operations.

## 6. Related project files
- `backend/config/db.js`
- `backend/models/User.js`
- `backend/models/Product.js`
- `backend/models/Order.js`

## 7. Trainer review

| Trainer / Mentor | Remarks | Signature |
|---|---|---|
| ____________________ |  |  |

**Student:** Lovejot Singh  
**Student signature:** ____________________

---
*Daily session-log format. Add only genuine screenshots, test outputs, code changes or trainer comments for this session.*
