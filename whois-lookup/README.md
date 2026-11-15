# WHOIS Lookup: Bulk Domain RDAP Data

Look up WHOIS data for a list of domains in one run. For each domain you get the registrar, the creation, update and expiry dates, days until expiry, domain age, EPP status codes, nameservers and DNSSEC, read from the official registry RDAP servers.

RDAP is the modern, structured replacement for port 43 WHOIS. The Actor uses the IANA RDAP bootstrap file to pick the right registry server for each TLD, so there is no API key, no login, no proxy and no captcha. You only pay for domains that come back with a record.

## What you get for each domain

| Field | Example |
|---|---|
| `domain` | `apify.com` (punycode for internationalized names) |
| `status` | `ok`, `not_found`, `unsupported_tld`, `failed` or `invalid_input` |
| `registered` | `true`, `false` (registry has no record) or null |
| `registrar` | `Amazon Registrar, Inc.` |
| `registrarIanaId` | `468` |
| `registrarUrl` | `http://registrar.amazon.com` |
| `registrarAbuseEmail`, `registrarAbusePhone` | The registrar's abuse desk (a business role contact) |
| `createdAt`, `updatedAt`, `expiresAt` | ISO 8601 dates, for example `2009-06-02T17:14:10.000Z` |
| `daysUntilExpiry` | `3123` (negative when the date has passed) |
| `ageDays` | `6373` |
| `statusCodes` | EPP codes, for example `clientTransferProhibited`, `serverDeleteProhibited`, `pendingDelete` |
| `nameservers` | `ns-449.awsdns-56.com`, ... |
| `dnssec` | `true` when the delegation is signed |
| `unicodeDomain`, `tld` | `bücher.de`, `co.uk` |
| `rdapServer`, `sourceUrl`, `registrarSourceUrl` | Where the data came from, so you can check any row |
| `input`, `error`, `checkedAt` | Your original line, the reason a row is not `ok`, and the check time |

The `OUTPUT` record holds a run summary with counts per status.

## Common uses

- **Expiry monitoring**: schedule a daily run over your portfolio and sort by `daysUntilExpiry` to catch renewals before a domain lapses.
- **Domain investing and drop watching**: see the age, registrar and `pendingDelete` or `redemptionPeriod` status of names you want.
- **Security and brand protection**: check the registrar, creation date and abuse contact of lookalike domains, so you know where to send a takedown request.
- **Lead and data enrichment**: add domain age and registrar to a list of company websites. Paste URLs or email addresses straight from a CRM export.
- **Migrations and audits**: confirm nameservers and DNSSEC for every domain a company owns.

## Input

One domain per line. You can paste:

- bare domains: `example.com`
- full URLs: `https://www.example.com/pricing` becomes `example.com`
- email addresses: `sales@shop.example.co.uk` becomes `example.co.uk`
- internationalized names: `bücher.de` is looked up as `xn--bcher-kva.de`

Subdomains are reduced to the registrable domain, and duplicates are looked up once.

```json
{
  "domains": ["apify.com", "https://www.bbc.co.uk/news", "info@wikipedia.org"],
  "followRegistrarLink": true,
  "maxConcurrency": 5
}
```

With an empty input the Actor looks up 20 well-known domains as a demo.

Options:

- **Follow the registrar RDAP link** (on by default): for .com, .net and other gTLDs the registry points to the registrar's own RDAP server. The Actor reads it too, to fill in a registrar URL, abuse email or phone the registry left out. No extra charge.
- **Max looked-up domains**: stop after this many charged rows.
- **Parallel lookups**: domains looked up at the same time (default 5).
- **Max run time**: stop starting new lookups after this many seconds.

## Pricing

$0.001 per domain looked up with a registry record ($1 per 1,000). Rows with `not_found`, `unsupported_tld`, `failed` or `invalid_input` are free. Set a maximum cost per run and the Actor stops exactly there.

## Status values

| Status | Meaning | Charged |
|---|---|---|
| `ok` | The registry returned a record. | Yes |
| `not_found` | The registry says the domain is not registered. It may be available, or reserved by the registry. | No |
| `unsupported_tld` | The TLD has no public RDAP server in the IANA bootstrap, and rdap.org has none either. Some country codes (for example .de, .io, .co, .jp, .eu) only run port 43 WHOIS or web lookups. | No |
| `failed` | Timeout, rate limit or an error from the registry after retries. Run the domain again later. | No |
| `invalid_input` | The line is not a domain, URL or email with a known TLD (for example an IP address). | No |

## Privacy: no personal data

The Actor never saves registrant, administrative, technical or billing contacts, even when a registry publishes them. Those RDAP entities are dropped before a row is built. The only contact fields are the registrar's own abuse desk email and phone, which registrars publish as a business role contact for abuse reports. Most registries already redact personal data under GDPR, so this matches what you would see on a public WHOIS page.

## How it works and limits

- RDAP only, over https. No port 43 WHOIS scraping and no web page scraping.
- The IANA bootstrap file (`data.iana.org/rdap/dns.json`) is read once per run. TLDs not listed there go through `rdap.org`.
- Each RDAP server gets a short pause between requests, 429 and 5xx answers are retried with backoff (honoring `Retry-After`), and every request has a timeout. Only public https hosts are contacted.
- Registries differ: some leave out the registrar IANA ID (country codes) or the update date, and those fields are null. The dates are what the registry reports; registrar side expiry can be later after an auto renewal.
- `not_found` means the registry has no record. It does not guarantee you can register the name (premium and reserved names exist). For an availability verdict across many TLDs, use [Domain Availability Checker](https://apify.com/joesimo/domain-availability-checker).

## Related Actors

- [Domain Availability Checker](https://apify.com/joesimo/domain-availability-checker): check thousands of names across TLDs.
- [DNS Lookup](https://apify.com/joesimo/dns-lookup): A, AAAA, MX, TXT, NS and other records in bulk.

## Questions and issues

Open an issue on the Actor's Issues tab with the domain and run ID, and it will be looked at quickly.
