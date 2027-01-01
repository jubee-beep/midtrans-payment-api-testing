# 📚 Midtrans API Testing - Learning Journal

## Day 1: Project Setup and Sandbox Exploration

### 🎯 Objective
Set up a Midtrans Sandbox account and prepare
a GitHub repository for documenting API testing.

### ✅ Activities Completed
- Created a Midtrans account.
- Accessed the Midtrans dashboard.
- Switched from Production to Sandbox.
- Created a public GitHub repository.
- Added the initial README.md.
- Located the Access Keys settings.
- Generated a Midtrans Sandbox Server Key.
- Configured API access permissions.
- Enabled Write permission for Snap Checkout.
- Enabled Read permission for Core API.
- Set Server Key expiration to 60 days.

### 💡 What I Learned
- Sandbox is used to simulate payment transactions
  without processing real payments.
- Production is intended for live transactions.
- API credentials are required to authenticate
  requests to Midtrans.
- Midtrans uses Basic Authentication for standard payment APIs.
- Server Keys must remain confidential.
- API permissions can restrict access to specific operations.
- Applying least-privilege access helps improve security.

### 🚧 Challenges
Still exploring the Midtrans dashboard and
learning which credentials are needed for API testing.

### 📌 Next Steps
- Troubleshoot HTTP 401 Unauthorized.
- Verify Basic Authentication configuration.
- Successfully create a Sandbox payment transaction.
- Validate the API response using Postman tests.

## Day 1: Troubleshooting Postman Environment Variables

### Issue Encountered

While attempting to create my first Midtrans
Sandbox payment transaction, Postman returned:

Error: getaddrinfo ENOTFOUND {{snap_base_url}}

### Initial Hypothesis

I initially suspected that the error occurred
because I had stored my variables in the Postman
environment instead of the collection.

### Root Cause

The Midtrans Sandbox environment had been created,
but it was not selected as the active environment.

As a result, Postman could not resolve the
{{snap_base_url}} variable into its actual URL.

### Troubleshooting Steps

1. Checked the existing Postman environment variables.
2. Confirmed that snap_base_url was configured.
3. Identified that Postman displayed "No Environment".
4. Selected "Midtrans Sandbox" as the active environment.
5. Prepared to resend the API request.

### Lesson Learned

Creating environment variables is not enough.
The correct Postman environment must also be
selected before sending requests that depend
on those variables.

### Status

Resolved.

After selecting the Midtrans Sandbox environment,
Postman successfully resolved the base URL and
sent the request.

The request then returned HTTP 401 Unauthorized,
indicating a separate authentication issue.
## Day 1: Troubleshooting HTTP 401 Unauthorized

### Issue Encountered

After activating the Midtrans Sandbox environment,
the POST request successfully reached the API
but returned:

HTTP Status: 401 Unauthorized

Response:
{
    "error": "Unauthorized"
}

### Initial Investigation

The request was configured using Basic Authentication.

Username: {{midtrans_server_key}}
Password: Empty

The Sandbox environment was selected.

### Possible Causes

- Incorrect or unresolved Server Key variable.
- Incorrect Server Key value.
- Conflicting Authorization headers.
- Authentication configuration issue.

### Troubleshooting Plan

1. Verify the Server Key environment variable.
2. Confirm the request uses Basic Authentication.
3. Check for duplicate Authorization headers.
4. Confirm Sandbox endpoint and credentials.
5. Resend the request.

### Status

Resolved.

The HTTP 401 Unauthorized error occurred because
I mistakenly used the Midtrans Signature Secret Key
instead of the Server Key for Basic Authentication.

After replacing the incorrect credential with the
correct Sandbox Server Key, the POST request
successfully returned HTTP 201 Created.

All three automated tests passed.
## Day 1: First Successful Payment API Request

### Objective

Create a test payment transaction using the
Midtrans Snap API and validate the response.

### Request Details

Method: POST

Endpoint:
https://app.sandbox.midtrans.com/snap/v1/transactions

Authentication:
Basic Auth using Sandbox Server Key.

### Request Body

{
  "transaction_details": {
    "order_id": "portfolio-order-001",
    "gross_amount": 10000
  }
}

### Actual Results

HTTP Status: 201 Created

Response Time: 218 ms

Automated Tests: 3/3 Passed

Response contained:
- Transaction token
- Redirect URL

### Lessons Learned

- Midtrans Server Key is required for API authentication.
- Signature Secret Key is used for verifying notifications.
- HTTP 201 indicates successful transaction creation.
- Automated tests help validate API responses.
- Creating a payment transaction does not mean
  the payment has been completed.

### Status

PASSED

## Day 2: GET Transaction Status API

### Objective
Retrieve the payment status of an existing
Midtrans Sandbox transaction.

### Request Details
Method: GET

Endpoint:
/v2/{{order_id}}/status

Authentication:
Basic Auth using Sandbox Server Key.

### Actual Result
HTTP Status: 200 OK

Response Body:
- status_code: 404
- status_message: Transaction doesn't exist.

Automated Tests: 1/3 Passed

### Initial Investigation
The GET request reached the Midtrans API,
but the requested transaction was not found.

Possible causes:
- Incorrect Order ID.
- Payment transaction not yet initiated.

### Next Steps
1. Verify the Order ID.
2. Open the Snap Sandbox checkout page.
3. Initiate a test payment.
4. Retry the GET Status API.

### Status
Investigation in progress.

## Day 2: Automating Transaction Variables

### Objective
Create a new Midtrans Sandbox transaction and
automatically save the transaction information
for subsequent API requests.

### Request
Method: POST

Order ID: portfolio-order-002

Amount: IDR 10,000

### Results
- HTTP Status: 201 Created
- Response Time: 190 ms
- Automated Tests: 3/3 Passed
- Transaction token returned successfully.
- Redirect URL returned successfully.

### Automation Implemented
Used a Postman After-response script to:
1. Save the redirect URL to an environment variable.
2. Update the order_id variable automatically.

### What I Learned
- Postman scripts can extract data from API responses.
- Environment variables can connect multiple API requests.
- Automating variable updates reduces manual input errors.
- Creating a transaction does not mean payment is completed.

### Status
PASSED
## Day 2: Successful GET Transaction Status Verification

### Objective
Retrieve and validate the payment status of
an existing Midtrans Sandbox transaction.

### Request Details
Method: GET

Endpoint:
/v2/{{order_id}}/status

Order ID: portfolio-order-002

### Actual Results
- HTTP Status: 200 OK
- Response Time: 157 ms
- Automated Tests: 3/3 Passed
- Transaction Status: pending
- Payment Method: BCA Virtual Account
- Amount: IDR 10,000

### Lessons Learned
- POST creates a payment session.
- Selecting a payment method initiates the transaction.
- GET retrieves the current transaction status.
- HTTP 200 does not mean the payment was completed.
- The transaction_status field identifies the payment state.
- Postman environment variables can connect API requests.

### Status
PASSED

## Day 2: Successful Sandbox Payment Simulation

### Objective
Simulate a successful BCA Virtual Account payment
and verify the transaction status using Postman.

### Test Scenario
Verify that a pending transaction changes to
settlement after a successful Sandbox payment.

### Test Steps
1. Created a transaction using the Snap API.
2. Opened the Snap checkout page.
3. Selected BCA Virtual Account.
4. Retrieved the transaction status using GET.
5. Confirmed the initial status was pending.
6. Opened the Midtrans Sandbox Payment Simulator.
7. Simulated payment using the BCA Virtual Account.
8. Sent another GET request to verify payment.
9. Validated the settlement status using Postman tests.

### Test Data
- Order ID: portfolio-order-002
- Amount: IDR 10,000
- Payment Method: BCA Virtual Account
- Environment: Sandbox

### Actual Results
- HTTP Status: 200 OK
- Transaction Status: settlement
- Fraud Status: accept
- Response Time: 190 ms
- Automated Tests: 4/4 Passed

### Lessons Learned
- A successful POST request creates a payment session.
- Payment status changes throughout the transaction lifecycle.
- Pending means the transaction is awaiting payment.
- Settlement indicates successful payment processing.
- Postman tests can validate business logic,
  not just HTTP status codes.
- Sandbox simulators allow payment testing
  without transferring real money.

### Status
PASSED
