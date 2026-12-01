# FreshCart – MERN Stack Training Daily Diary

A GitHub-ready training diary for the **FreshCart: Full-Stack E-Commerce Grocery Platform** project.

## Training information

| Field | Details |
|---|---|
| Trainee | Lovejot Singh |
| Training organisation | Sensation Software Solutions Pvt. Ltd., Mohali, Punjab |
| Training period recorded on certificate | 22/06/2026 to 24/07/2026 |
| Programme description on certificate/report | Four Weeks Training / MERN Stack Development |
| Project title | E-Commerce Grocery Platform – FreshCart |
| Institute | Guru Nanak Dev Engineering College, Ludhiana |
| Technology stack | MongoDB, Express.js, React.js, Node.js, HTML, CSS and JavaScript |
| Grade recorded on certificate | A+ |
| Training mentor | Not identified in the supplied certificate/report; enter the correct name if required |

## Project overview

FreshCart is a browser-based grocery e-commerce application. The customer-facing workflow includes product browsing, category filtering, keyword search, product details, cart management, account registration and login, checkout, order history and order tracking. The administrator area includes a dashboard, product creation and maintenance, and order-status management.

The frontend uses React.js and communicates with a Node.js / Express.js REST API. MongoDB stores users, products and orders, with Mongoose used for schemas and database operations. The project source also includes JWT authentication, bcryptjs password hashing, role-based administrator checks, an Express portal for eligible under-10-minute items, and delivery/tracking metadata.

**Payment scope:** The source contains Cash on Delivery and a demonstration Online Payment flow. The report states that online payment is simulated and is not connected to a real payment gateway; no real money is transferred.

## Diary contents

| Folder | Period | Focus | Entries |
|---|---|---|---:|
| Week-01 | 22–26 June 2026 | Web development foundations | 5 |
| Week-02 | 29 June–03 July 2026 | JavaScript and React foundations | 5 |
| Week-03 | 06–10 July 2026 | FreshCart frontend development | 5 |
| Week-04 | 13–17 July 2026 | Backend and database development | 5 |
| Week-05 | 20–24 July 2026 | Integration, ordering and project review | 5 |

## Folder structure

```text
FreshCart-Training-Daily-Diary/
├── README.md
├── Submission-Checklist.md
├── LICENSE-NOTE.md
├── Week-01/
│   ├── Day-01.md ... Day-05.md
│   └── Weekly-Summary.md
├── Week-02/
│   ├── Day-06.md ... Day-10.md
│   └── Weekly-Summary.md
├── Week-03/
│   ├── Day-11.md ... Day-15.md
│   └── Weekly-Summary.md
├── Week-04/
│   ├── Day-16.md ... Day-20.md
│   └── Weekly-Summary.md
└── Week-05/
    ├── Day-21.md ... Day-25.md
    └── Weekly-Summary.md
```

## How to use this diary

1. Open the relevant day file and verify the activity against your actual training notes.
2. Confirm the exact working dates, holidays, leave days and attendance with your own record or training coordinator.
3. Add genuine screenshots, source-code links, Git commits and test outputs where available.
4. Fill in the mentor name and feedback only after confirming them.
5. Complete `Submission-Checklist.md` before sharing or submitting the diary.

## Date and record-keeping note

The certificate supplied for this project records the date range **22 June 2026 to 24 July 2026** and describes the programme as **Four Weeks Training**. The calendar range contains 25 Monday–Friday dates. To cover the complete certified date range, this diary is arranged into five Monday–Friday date blocks (25 weekday entries). These are date slots, not proof of attendance or confirmation that training activity occurred on every date. Verify any holidays, non-working days or schedule changes before treating the entries as a final attendance record.

The supplied project report contains a 28-item activity sequence but does not provide verified calendar dates for each item. The daily topics in this repository are a structured mapping of the supplied report and source code to the certified date range. Adjust the daily mapping to match the actual sessions attended.

## Evidence and accuracy

- Do not invent model metrics, test pass rates, deployment URLs, mentor comments, attendance or signatures.
- Do not upload `.env` files, database connection strings, JWT secrets, passwords, tokens, card details, CVVs or private customer data.
- Add screenshots only when they are genuine and safe to publish.
- Preserve third-party library, image and dataset attribution.

## Main project references

- `frontend/src/App.jsx` – React route structure.
- `frontend/context/AuthContext.jsx` and `frontend/context/CartContext.jsx` – shared authentication and cart state.
- `frontend/services/api.js` – Axios API configuration.
- `backend/server.js` – Express server setup.
- `backend/models/User.js`, `Product.js` and `Order.js` – main data models.
- `backend/controllers/authController.js`, `productController.js` and `orderController.js` – application logic.
- `backend/middleware/authMiddleware.js` and `adminMiddleware.js` – authentication and administrator access checks.

---

**Prepared by:** Lovejot Singh  
**Project:** FreshCart – E-Commerce Grocery Platform  
**Organisation:** Sensation Software Solutions Pvt. Ltd.
