# Contact Details Scraper

Public business contact details for a list of company websites: emails ranked with the shared inbox first, validated phone numbers, 14 social platforms, contact page and form URLs, company name and address when published.

Run it on Apify: https://apify.com/joesimo/contact-details-finder

## Example input and real output

Copy this input into the **JSON** input tab on the Store page. It is also what runs when you call the API with an empty input:

```json
{
    "websites": ["allbirds.com", "katzsdelicatessen.com", "flourandwater.com"]
}
```

This run took 3.3 seconds in the Apify cloud on Nov 1, 2026 and found contacts on all 3 sites. See the price example under [Pricing](#pricing). One of the 3 rows, unchanged except for the 14 per-platform social lists and timing fields being cut:

```json
{
    "input": "flourandwater.com",
    "domain": "flourandwater.com",
    "url": "https://www.flourandwater.com/",
    "status": "ok",
    "title": "Flour + Water",
    "companyName": "Flour + Water",
    "primaryEmail": "info@flourandwater.com",
    "primaryPhone": "+1 415 826 7000",
    "emails": ["info@flourandwater.com"],
    "phones": ["+1 415 826 7000"],
    "facebook": "https://www.facebook.com/flourandwater",
    "instagram": "https://www.instagram.com/flourandwatersf",
    "linkedin": null,
    "emailDetails": [
        { "email": "info@flourandwater.com", "isRole": true, "isSameDomain": true, "isFreeProvider": false,
          "foundOn": ["https://www.flourandwater.com/", "https://www.flourandwater.com/contact/"], "foundVia": "mailto" }
    ],
    "phoneDetails": [
        { "e164": "+14158267000", "international": "+1 415 826 7000", "national": "(415) 826-7000",
          "country": "US", "type": "FIXED_LINE_OR_MOBILE", "foundVia": "tel_link" }
    ],
    "contactPageUrl": "https://www.flourandwater.com/contact/",
    "counts": { "emails": 1, "phones": 1, "socialProfiles": 2 },
    "contactsFound": true,
    "charged": true
}
```

**Price: $0.003 per website with contacts found, plus a run-start charge and an optional Company profile charge.** See [Pricing](#pricing).

## Call it from code

```bash
curl -X POST "https://api.apify.com/v2/acts/joesimo~contact-details-finder/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" -d '{}'
```

An empty input `{}` runs the demo shown above. Replace it with your own input. Full field list: https://apify.com/joesimo/contact-details-finder/input-schema

## Pricing

| Event | Price | When it is charged |
| --- | --- | --- |
| Website with contacts | $0.003 per website ($3 per 1,000) | The website loads and at least one contact is found |
| Company profile (optional) | $0.002 per website, from December 2 | The option is on and structured data gives a usable business profile |
| Run start | $0.00005 per GB of memory, minimum 1 GB | Every run |

Failed, invalid and empty websites are not charged the Website with contacts event, but the run-start charge still applies. The two website events are independent, so one website can incur both, each at most once.

Company profile is off by default. A prefilled form may differ, so check the choice before you run.

Example at the default 512 MB memory, with 3 websites that have contacts:

| Charge | Company profile off | Company profile on, usable for all 3 |
| --- | --- | --- |
| Website with contacts, 3 x $0.003 | $0.00900 | $0.00900 |
| Company profile, 3 x $0.002 | $0.00000 | $0.00600 |
| Run start | $0.00005 | $0.00005 |
| **Total** | **$0.00905** | **$0.01505** |

Set a maximum cost per run in Apify to cap spending. Confirm current prices on the [Store page](https://apify.com/joesimo/contact-details-finder) before you run.

## Store page

https://apify.com/joesimo/contact-details-finder

Questions or bugs: open an issue on the Actor's Issues tab on Apify, or email joesimo@mail.grokbot.com.
