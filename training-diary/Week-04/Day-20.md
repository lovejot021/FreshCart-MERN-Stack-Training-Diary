# Day 20 – User authentication, bcryptjs and JWT

| Training detail | Information |
|---|---|
| Date | 17/07/2026 (Friday) |
| Project | FreshCart – E-Commerce Grocery Platform |
| Training organisation | Sensation Software Solutions Pvt. Ltd., Mohali |
| Training programme | MERN Stack Development |
| Trainee | Lovejot Singh |
| Session | Day 20 of the diary sequence (Week 04) |

## 1. Today's objective
Today I am reviewing how FreshCart creates user accounts and protects authenticated operations.

## 2. Work carried out today

| S. No. | Activity | Today's progress / notes |
|---:|---|---|
| 1 | I examined registration and login logic in the authentication controller. | The server looks up users by email and validates the supplied information. |
| 2 | I reviewed the User model password hook and bcryptjs password comparison method. | Passwords are hashed before storage and compared during login. |
| 3 | I studied JWT generation and the authentication middleware used for protected requests. | A valid bearer token identifies the signed-in user to the API. |

## 3. Progress by the end of today's session

| S. No. | Work item | Progress recorded today |
|---:|---|---|
| 1 | **Authentication flow** | Registration, login and token verification steps mapped. |
| 2 | **Password security notes** | bcryptjs hashing and comparison reviewed. |

## 4. What I learned / observed today
Password hashing and JWT verification are separate parts of authentication: one protects stored credentials and the other helps validate API requests.

## 5. Notes and next session plan

**Today's observation:** The source uses environment-based JWT configuration. Secrets and real user credentials must not be committed to GitHub.

**Next session:** Next session I plan to trace how the React service layer communicates with the protected API endpoints.

## 6. Related project files
- `backend/controllers/authController.js`
- `backend/models/User.js`
- `backend/utils/generateToken.js`
- `backend/middleware/authMiddleware.js`

## 7. Trainer review

| Trainer / Mentor | Remarks | Signature |
|---|---|---|
| ____________________ |  |  |

**Student:** Lovejot Singh  
**Student signature:** ____________________

---
*Daily session-log format. Add only genuine screenshots, test outputs, code changes or trainer comments for this session.*
