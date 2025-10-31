# 💳 JWT Authentication for Secure Banking API

## 🧩 Overview
This project demonstrates how to secure API endpoints in an Express.js application using **JSON Web Tokens (JWT)**. It simulates a basic banking system with login, balance check, deposit, and withdrawal features.

## 🚀 Features
- 🔐 JWT-based authentication using `jsonwebtoken`
- 🧾 `/login` route to generate tokens after verifying credentials
- 💰 Protected routes for:
  - `/balance` – view current account balance
  - `/deposit` – add money to account
  - `/withdraw` – withdraw money with balance check
- 🧱 In-memory data for simplicity
- ⚠️ Proper error handling for missing/invalid tokens and insufficient balance

## 🛠️ Setup Instructions
1. Clone the repository:
   git clone https://github.com/<your-username>/jwt-banking-api.git
Navigate to the project folder:

cd jwt-banking-api
Install dependencies:

npm install express jsonwebtoken
Start the server:

node app.js
🧪 Test Credentials

Username: user1
Password: password123
🧪 Testing with curl or Postman
1️⃣ Login to get JWT token

curl -X POST http://localhost:3000/login \
  -H "Content-Type: application/json" \
  -d '{"username":"user1","password":"password123"}'
2️⃣ View Balance (Protected)

curl -H "Authorization: Bearer <token>" http://localhost:3000/balance
3️⃣ Deposit Money

curl -X POST http://localhost:3000/deposit \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"amount":500}'
4️⃣ Withdraw Money

curl -X POST http://localhost:3000/withdraw \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"amount":200}'
🧠 Learning Outcomes
Understand JWT generation and verification

Implement authentication middleware in Express.js

Secure sensitive API routes

Handle invalid or expired tokens gracefully

⚙️ Future Enhancements
Connect with a database (MongoDB/MySQL)

Use environment variables for secrets

Hash passwords for secure storage