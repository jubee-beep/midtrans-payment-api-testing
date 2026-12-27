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
- Obtain Sandbox API credentials.
- Configure authentication in Postman.
- Send the first API request.
- Validate the API response.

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

Fix identified. Awaiting request verification.
