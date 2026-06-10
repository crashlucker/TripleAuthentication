# Triple Factor Authentication for Social Media

## Project Overview

This project implements a **Triple Factor Authentication (3FA) system** simulating a secure login flow for a social media platform. The goal is to demonstrate how combining multiple independent authentication factors significantly increases security compared to a simple password login.

The system is built as a web application using **Python** and **Flask**, with a clean browser-based interface that guides the user through three sequential authentication steps. A **JWT (JSON Web Token)** is issued only after all three factors are successfully verified.

## Authentication Factors

The three factors are completed in strict order — it is impossible to skip or bypass a step, as each one is enforced server-side using session state.

### Factor 1 — Password (Knowledge)
The user enters their username and password. The password is never stored or compared in plain text — it is hashed using **SHA-256** and compared against the stored hash. If the credentials are correct, a one-time code is immediately generated and sent to the user's email address.

### Factor 2 — Email OTP (Possession)
A random **6-digit One-Time Password** is generated server-side and delivered to the user's registered email via SMTP (Mailtrap sandbox). The code expires after **10 minutes** and is deleted from memory immediately after use, making it valid for a single login attempt only.

### Factor 3 — Security Question (Knowledge)
The user answers a personal security question ("What is your favourite colour?"). The answer is hashed with **SHA-256** before comparison, following the same principle as password storage — plain text answers are never kept.

### Session Token — JWT
Once all three factors pass, the server generates a signed **JWT (JSON Web Token)** using the **HS256** algorithm (HMAC + SHA-256). The token contains:
- `sub` — the authenticated username
- `iat` — timestamp of when the token was issued
- `exp` — expiry time (1 hour from login)
- `auth_factors` — list of the three factors that were verified

The JWT is stored in the server-side session and is required to access the protected dashboard. Any attempt to access the dashboard without a valid token redirects the user back to the login page.

## Technologies & Libraries

| Technology | Role |
|---|---|
| Python 3 | Core programming language |
| Flask | Web framework, routing, session management |
| smtplib | Built-in Python library for sending emails via SMTP |
| PyJWT | JWT generation and verification (HS256) |
| hashlib | SHA-256 hashing of passwords and security answers |
| Mailtrap | SMTP sandbox for email testing (no real emails sent) |
| HTML / CSS / JavaScript | Browser interface and API communication via Fetch |

## Cryptographic Concepts Used

| Concept | Implementation |
|---|---|
| Password hashing | `hashlib.sha256` — one-way hash, never store plain text |
| One-Time Password | Random 6-digit code, 10-minute expiry, single use |
| Digital signature | JWT signed with HS256 (HMAC-SHA256) |
| Secure session | Flask session encrypted with a random 32-byte secret key |

## How to Run

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Start the application
```bash
python app.py
```

### 3. Open the browser
```
http://localhost:5000
```

---

## Demo Credentials

| Field | Value |
|---|---|
| Username | `alice` |
| Password | `password123` |
| OTP | Check Mailtrap inbox after step 1 |
| Security answer | `blue` |

The OTP is delivered to the Mailtrap sandbox inbox at **mailtrap.io** — log in there to retrieve the code during the demo.

---

## Authentication Flow Diagram

```
User (Browser)                        Flask Server
     │                                     │
     │  POST /api/login/step1              │
     │  { username, password }  ──────────►│  hash(password) == stored hash?
     │                                     │  → generate random OTP
     │                                     │  → send OTP to email (Mailtrap)
     │◄── { success, message } ────────────│  session["step"] = 1
     │                                     │
     │  POST /api/login/step2              │
     │  { otp }  ──────────────────────── ►│  otp == stored otp? not expired?
     │                                     │  → delete OTP (one-time use)
     │◄── { success, message } ────────────│  session["step"] = 2
     │                                     │
     │  POST /api/login/step3              │
     │  { answer }  ───────────────────── ►│  hash(answer) == stored hash?
     │                                     │  → generate JWT (HS256, 1h expiry)
     │◄── { success, jwt_token } ──────────│  session["jwt_token"] = token
     │                                     │
     │  GET /dashboard  ───────────────── ►│  verify JWT from session
     │◄── dashboard.html ──────────────────│  render protected page
```

---

## Security Notes

- Passwords and security answers are stored exclusively as SHA-256 hashes — plain text is never persisted.
- The OTP is single-use and time-limited (10 minutes).
- Steps cannot be accessed out of order — the server checks `session["step"]` before processing each factor.
- The JWT is signed server-side; any modification to the token invalidates it.
- This project is a demonstration system. In a production environment, passwords would use a stronger algorithm such as **bcrypt** or **Argon2**, and OTPs would be stored in a database rather than in memory.
