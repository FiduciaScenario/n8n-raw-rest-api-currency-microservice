# Raw REST API Currency Conversion Microservice (n8n + NBP Central Bank API)

A lightweight, custom REST API endpoint built without pre-built app connectors—demonstrating raw HTTP integration (`GET`/`POST`), custom request headers, dynamic URL routing, and structured HTTP error handling.

## How It Works
1. **Webhook Endpoint (`POST`):** Accepts a JSON payload containing `amount` and target `currency` code (e.g., `{"amount": 250, "currency": "USD"}`).
2. **Raw HTTP Integration (`GET`):** Dynamically queries the official National Bank of Poland (NBP) REST API (`api.nbp.pl`) enforcing `Accept: application/json` headers.
3. **Deterministic Calculation (JS):** Parses the live exchange rate and effective date, computing the exact PLN equivalent rounded to 2 decimal places.
4. **Dual HTTP Response Handling:**
   * **`200 OK`:** Returns a clean JSON breakdown with original amount, official bank rate, rate date, and converted total.
   * **`400 Bad Request`:** Catches `404 Not Found` errors from the upstream bank API (e.g., invalid currency codes) via error-branch routing without crashing the workflow.

## Tech Stack
`n8n (Webhook & HTTP Request)` • `REST API` • `JavaScript (ES6)` • `NBP Public API`
