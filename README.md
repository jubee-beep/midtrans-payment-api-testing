# Midtrans Payment API Testing with Postman

A hands-on QA portfolio project testing a **Midtrans Sandbox** payment workflow with **Postman**, from Snap transaction creation through BCA Virtual Account payment simulation and settlement verification.

> **Status:** In progress. Positive end-to-end Sandbox scenario completed; negative test cases are planned. No real funds were transferred.

## Project Overview

This project builds on my earlier YouTube Data API practice. It focuses on API authentication, request/response validation, transaction state changes, Postman assertions, and documenting troubleshooting as I learn.

### Completed workflow

1. Create a Snap checkout session using POST.
2. Open the Sandbox checkout and select BCA Virtual Account.
3. Retrieve the transaction using GET and verify `pending`.
4. Simulate a Sandbox BCA VA payment.
5. Retrieve the transaction again and verify `settlement`.

## Tools and Environment

- **API platform:** Midtrans Sandbox (Snap and Core API status endpoint)
- **Testing tool:** Postman
- **Authentication:** Basic Auth, Sandbox Server Key as username and blank password
- **Documentation:** GitHub README, [Learning Journal](LEARNING_JOURNAL.md), and sanitized screenshots
- **Server Key:** `Postman-Sandbox-Testing`, configured for Snap Checkout Write and Core API Read, with a 60-day expiry at creation. The key itself is **not** included in this repository.

## Setup

1. Register for a Midtrans account and switch the dashboard to **Sandbox**.
2. Open **Settings > Access Keys** and generate a Sandbox Server Key with the required permissions. Store it securely.
3. Create a Postman collection named `Midtrans Sandbox API Testing`.
4. Create and select a Postman environment named `Midtrans Sandbox` with these variables:

   | Variable | Value |
   |---|---|
   | `snap_base_url` | `https://app.sandbox.midtrans.com` |
   | `core_base_url` | `https://api.sandbox.midtrans.com` |
   | `order_id` | Order ID of the current test transaction |
   | `midtrans_server_key` | Secret local value, never exported or committed |
   | `snap_redirect_url` | Secret local value captured from a successful POST response |

5. Configure collection **Authorization > Basic Auth**: username `{{midtrans_server_key}}`, password blank. Set each request to **Inherit auth from parent**.
6. Use JSON headers: `Content-Type: application/json` and `Accept: application/json`.

> Keep the Server Key and checkout redirect URL out of shared Postman exports and public GitHub files.

## Test Results

| ID | Scenario | Expected result | Actual result | Status |
|---|---|---|---|---|
| TC-01 | Create Snap checkout session (POST) | HTTP 201, token and redirect URL | HTTP 201; 3/3 assertions passed | PASS |
| TC-02 | Retrieve initiated BCA VA transaction (GET) | HTTP 200; matching order and `pending` | HTTP 200; `pending`; 3/3 assertions passed | PASS |
| TC-02B | Verify payment after Sandbox simulation (GET) | HTTP 200; `settlement` | HTTP 200; `settlement`; 4/4 assertions passed | PASS |
| TC-03 | Invalid Server Key | Authentication rejected | Not run as a deliberate test | PLANNED |
| TC-04 | Missing or invalid Order ID | Appropriate error response | Not run | PLANNED |
| TC-05 | Duplicate Order ID | Appropriate duplicate handling | Not run | PLANNED |
| TC-06 | Invalid request body or amount | Validation error | Not run | PLANNED |

### TC-01: POST Create Snap transaction

**Endpoint:** `POST {{snap_base_url}}/snap/v1/transactions`

Example request body (the first order used during practice):

```json
{
  "transaction_details": {
    "order_id": "portfolio-order-001",
    "gross_amount": 10000
  }
}
```

A later transaction, `portfolio-order-002`, was used for the complete BCA VA payment flow. Each new Snap transaction requires a unique order ID.

**Observed:** HTTP `201 Created`, a Snap token, and a redirect URL; **3/3** Postman tests passed. Creating a checkout session does not itself mean payment is complete.

![Sanitized Postman POST response showing HTTP 201 and 3 passing tests](evidence/post-create-transaction-success.png)

### TC-02: GET Check pending transaction

**Endpoint:** `GET {{core_base_url}}/v2/{{order_id}}/status`

**Order ID:** `portfolio-order-002`  
**Payment method:** BCA Virtual Account  
**Amount:** IDR 10,000  
**Observed:** HTTP `200 OK`, `transaction_status: pending`, **3/3** tests passed; response time **157 ms**.

![Sanitized GET status response showing pending and 3 passing tests](evidence/get-transaction-status-pending.png)

### TC-02B: GET Verify settlement after simulation

Using the **Midtrans Sandbox BCA VA simulator**, I simulated payment of the pending test transaction and sent the same GET status request again.

**Observed:** HTTP `200 OK`, `transaction_status: settlement`, `fraud_status: accept`, **4/4** tests passed; response time **190 ms**. The fourth assertion specifically checked for `settlement`.

```javascript
pm.test("Payment status is settlement", function () {
    const response = pm.response.json();
    pm.expect(response.transaction_status).to.eql("settlement");
});
```

![Sanitized GET status response showing settlement and 4 passing tests](evidence/get-transaction-status-settlement.png)

> **Interpretation:** HTTP `200 OK` confirms a successful API response, not necessarily a successful payment. The business outcome is checked using `transaction_status`.

## Troubleshooting Highlights

- **Unresolved base URL:** `ENOTFOUND {{snap_base_url}}` occurred because the Postman environment had not been selected. Selecting `Midtrans Sandbox` resolved the variable.
- **HTTP 401 Unauthorized:** I mistakenly used the Signature Secret Key instead of the Sandbox Server Key for Basic Auth. Correcting the credential resolved the issue.
- **Transaction not found:** An initial GET returned HTTP 200 with a response-body `status_code` of `404`. Creating a new checkout session and initiating the BCA VA payment produced a retrievable transaction.
- **Response not stored:** The first Snap redirect URL was unavailable from Postman history, so I created a new order and saved its redirect URL into a local environment variable using an After-response script.

For the detailed learning process, see the [Learning Journal](LEARNING_JOURNAL.md).

## Repository Files

```text
midtrans-payment-api-testing/
├── README.md
├── LEARNING_JOURNAL.md
└── evidence/
    ├── README.md
    ├── post-create-transaction-success.png
    ├── get-transaction-status-pending.png
    └── get-transaction-status-settlement.png
```

Screenshot filenames above are expected paths; verify that they exactly match the files in the repository. A sanitized Postman collection may be added later.

## Security

- Never publish Server Keys, Signature Secret Keys, passwords, authorization headers, or payment-session tokens.
- Keep secret Postman variables local and out of exported environments or collections.
- Redact sensitive values from screenshots, including transaction signatures and virtual account numbers.
- Use Sandbox credentials and endpoints only for this project.

## Next Steps

- [x] Create a Snap transaction and validate its response.
- [x] Initiate a BCA Virtual Account transaction and verify `pending`.
- [x] Simulate a Sandbox payment and verify `settlement`.
- [ ] Run deliberate negative tests for authentication and invalid inputs.
- [ ] Export and sanitize the Postman collection for the repository.

## Official References

- [Midtrans account and Sandbox](https://docs.midtrans.com/docs/dashboard-basics)
- [Access Keys](https://docs.midtrans.com/docs/access-keys)
- [API Authorization](https://docs.midtrans.com/docs/api-authorization-headers)
- [Snap Integration Guide](https://docs.midtrans.com/docs/snap-snap-integration-guide)
- [Midtrans Postman Collection](https://docs.midtrans.com/docs/midtrans-api-postman-collection)
