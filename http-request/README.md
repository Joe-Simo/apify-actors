# HTTP Request: Bulk API Calls, curl Import, JSON Fields

Send GET, POST, PUT, PATCH, DELETE, HEAD or OPTIONS requests to any public API in bulk. Paste URLs or curl commands, or fill a URL template from rows. Each response becomes a dataset row with status, headers, parsed JSON or text, picked fields, optional one row per array element, and pagination by next URL, cursor or Link header.

- Store page: https://apify.com/joesimo/http-request
- Example input: [example-input.json](example-input.json)
- Example output (real rows from a test run): [example-output.json](example-output.json)
- Pricing: $0.002 per request that gets a response ($2.00 per 1,000). See [Pricing](#pricing).
- Safety: private, local and cloud metadata addresses are refused on every connection and redirect. Secret headers are never written to the output.

## Pricing

| Event | Price | When it is charged |
|---|---|---|
| Request | $0.002 ($2.00 per 1,000) | A request gets a response with any HTTP status, including 404, 500 and other non-2xx codes |

Each pagination page counts as one request. Timeouts, network errors, refused private addresses and invalid input do not incur the request charge.

Examples of request charges:

- 100 requests, 90 answered with 200 and 10 with 404: 100 x $0.002 = $0.20.
- 100 requests, 95 answered and 5 timed out: 95 x $0.002 = $0.19.
- One API list read across 10 pages: 10 x $0.002 = $0.02.

These examples cover the request event only. Before you run, review the exact inputs and check the current Pricing and any other fees, such as a run-start charge, on the [Store page](https://apify.com/joesimo/http-request).
