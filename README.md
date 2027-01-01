# midtrans-payment-api-testing
A hands-on API testing project using Postman and Midtrans Sandbox to explore payment transactions, authentication, response validation, and automated API testing.
# Midtrans Payment API Testing with Postman

## Project Overview
A beginner-friendly, hands-on API testing portfolio project using **Postman** and **Midtrans Sandbox**. This repository documents each step as it is completed, including request setup, expected responses, assertions, and lessons learned.

> Status: In progress. This project uses **Sandbox only**; no real payments are processed.

## Learning Goals
- Understand payment API authentication and request/response flows.
- Create a test payment transaction with Midtrans Snap API.
- Check transaction status and validate API responses.
- Explore successful, pending, failed, and invalid-request scenarios.
- Practice Postman variables, tests, and safe automation.

## Prerequisites
- Midtrans account with Sandbox access
- Postman
- GitHub account

## Setup Log
### Step 1: Create a Midtrans account
1. Register at https://midtrans.com/ using a valid email and phone number.
2. Verify the registration email and log in at https://dashboard.midtrans.com/login.
3. Switch the dashboard environment to **Sandbox**.
4. Open **Settings > Access Keys**.
5. Generate a Sandbox Server Key with appropriate Snap Checkout permissions. Save it securely: the key is shown only once.

**Result:** [x] Sandbox account and access key ready
### Sandbox API Credentials Configuration

**Environment:** Sandbox

**Server Key Name:** Postman-Sandbox-Testing

**Authentication Method:** Basic Authentication

**Permissions:**
- Snap Checkout: Write
- Core API: Read
- Payment Link: None
- Invoicing: None
- Subscriptions: None
- Expire Transaction: None
- Cancel Transaction: None
- Refund Transaction: None
- Check Balance: None

**Key Expiration:** 60 days

**Security Measures:**
- Server Key stored securely.
- API credentials excluded from GitHub.
- Limited permissions based on testing requirements.

### Step 2: Configure Postman
1. Create a collection named `Midtrans Sandbox API Testing`.
2. Create collection variables:
   - `snap_base_url` = `https://app.sandbox.midtrans.com`
   - `core_base_url` = `https://api.sandbox.midtrans.com`
   - `order_id` = (leave blank initially)
3. Store the Sandbox Server Key as a **secret local Postman value**, not in exported/shared collection variables. Never commit it to GitHub.
4. For requests, select **Authorization > Basic Auth**. Set **Username** to your Server Key variable, and leave **Password** blank.
5. Add headers `Content-Type: application/json` and `Accept: application/json`.

**Result:** [x] Postman collection configured

### Step 3: POST - Create a Snap transaction
**Endpoint:** `POST {{snap_base_url}}/snap/v1/transactions`

**Example JSON body:**
```json
{
  "transaction_details": {
    "order_id": "portfolio-order-001",
    "gross_amount": 10000
  }
}
```

Use a **new unique order_id** for every new transaction attempt. A successful request returns a Snap transaction token and redirect URL; it does **not** mean the payment has been completed.

**Postman Tests (Scripts > Post-response):**
```javascript
pm.test("Transaction creation returns 201", function () {
  pm.response.to.have.status(201);
});
const data = pm.response.json();
pm.test("Snap token and redirect URL are returned", function () {
  pm.expect(data.token).to.be.a("string").and.not.empty;
  pm.expect(data.redirect_url).to.be.a("string").and.not.empty;
});
```

**Result:** [x] Transaction created; sanitized response captured
### Test Evidence: Successful POST Transaction

The screenshot below demonstrates successful
transaction creation using Midtrans Sandbox.

- HTTP Status: 201 Created
- Automated Tests: 3/3 Passed
- Authentication: Basic Auth
- Environment: Sandbox

![Successful POST Transaction](evidence/post-create-transaction-success.png)

### Step 4: GET - Check transaction status
After initiating a payment, check the order's status using:

`GET {{core_base_url}}/v2/{{order_id}}/status`

Use the same Basic Auth configuration. Check the response's `transaction_status` and other relevant fields. A newly created Snap token may not yet represent an initiated payment, so complete or simulate the payment flow first when appropriate.

### GET Transaction Status - Test Results

**Method:** GET

**Endpoint:**
`{{core_base_url}}/v2/{{order_id}}/status`

**Order ID:** portfolio-order-002

**HTTP Status:** 200 OK

**Transaction Status:** pending

**Payment Method:** BCA Virtual Account

**Response Time:** 157 ms

**Automated Tests:** 3/3 Passed

**Test Result:** PASS

**Result:** [x] Transaction status successfully retrieved.

### Test Evidence

midtrans-payment-api-testing/evidence/get-transaction-status-pending.png

### Successful Payment Simulation Evidence

The screenshot below demonstrates successful
payment settlement verification using Midtrans Sandbox.

- Order ID: portfolio-order-002
- Payment Method: BCA Virtual Account
- Previous Status: pending
- Final Status: settlement
- Automated Tests: 4/4 Passed

midtrans-payment-api-testing/evidence/get-transaction-status-settlement.png

### Step 5: Test scenarios (planned)
- [ ] Successful sandbox payment
- [ ] Pending payment
- [ ] Invalid or missing authentication
- [ ] Duplicate order ID
- [ ] Incorrect request payload
- [ ] Automated response assertions

## Test Case Log
| ID | Method | Scenario | Expected result | Actual result | Status |
|---|---|---|---|---|---|
| TC-01 | POST | Create valid Snap transaction | HTTP 201, token, and redirect URL | HTTP 201, snap back url created, 3/3 test passed | ✅ PASS |
| TC-02 | GET | Check transaction status | HTTP 200 and valid transaction details | HTTP 200, pending, 3/3 tests passed | ✅ PASS |
| TC-03 | POST | Invalid credentials | Authentication error | Not run | Pending |

## Repository Structure (planned)
```text
midtrans-payment-api-testing/
├── README.md
├── postman/
│   └── midtrans-sandbox.postman_collection.json
└── evidence/
    └── README.md
```

## Security
- **Never commit** Server Keys, Signature Secret Keys, passwords, access tokens, or authorization headers.
- Export only sanitized Postman collections and environment templates.
- Redact sensitive values from screenshots and API responses.
- Keep Sandbox and Production credentials separate; this project uses Sandbox only.

## Learning Journal
| Date | What I tried | What happened | What I learned |
|---|---|---|---|
| TBD | Register and configure Sandbox | Pending | Pending |

## Official References
- [Midtrans account and Sandbox](https://docs.midtrans.com/docs/dashboard-basics)
- [Access Keys](https://docs.midtrans.com/docs/access-keys)
- [API Authorization](https://docs.midtrans.com/docs/api-authorization-headers)
- [Snap Integration Guide](https://docs.midtrans.com/docs/snap-snap-integration-guide)
- [Midtrans Postman Collection](https://docs.midtrans.com/docs/midtrans-api-postman-collection)

## Portfolio Note
This project builds on previous practice with the YouTube Data API, including GET, POST, PUT, DELETE, OAuth 2.0, Postman variables, and response tests. The focus here is payment API workflows and testing, not implementing every CRUD method.

## 📚 Learning Progress

This project documents my hands-on learning journey
with Midtrans Payment API testing using Postman.

I record my progress, challenges, troubleshooting,
and lessons learned throughout the project.

📖 [Read My Learning Journal](LEARNING_JOURNAL.md)
