# Contact Details Scraper

Public business contact details for a list of company websites: emails ranked with the shared inbox first, validated phone numbers, 14 social platforms, contact page and form URLs, company name and address when published.

Run it on Apify: https://apify.com/joesimo/contact-details-finder

## Illustrative example

**An empty run is not free.** If you start a run without websites, pasted text or a dataset, for example with an empty API input `{}`, the Actor scans the three demo websites below at the normal price. If all three have contacts, that costs $0.00905 at 1 GB of memory or less: 3 x $0.003 plus the $0.00005 start fee. Company profile is off unless you turn it on.

The form in Apify Console works differently. It is prefilled with 20 example websites, with Company profile off. Replace them with your own list before you press **Start**, or you pay for the examples. To cap spending, limit your list and set a maximum cost per run.

```json
{
    "websites": ["allbirds.com", "katzsdelicatessen.com", "flourandwater.com"]
}
```

A past test run on Nov 1, 2026 found contacts on all 3 sites. Results and run time can differ. See the price example under [Pricing](#pricing). One of the 3 rows, unchanged except for the 14 per-platform social lists and timing fields being cut:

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

Full field list: https://apify.com/joesimo/contact-details-finder/input-schema

## Pricing

| Event | Price | When it is charged |
| --- | --- | --- |
| Website with contacts | $0.003 per website ($3 per 1,000) | The website loads and at least one contact is found |
| Company profile (optional) | $0.002 per website | The option is on and structured data gives a usable business profile |
| Run start | $0.00005 per GB of memory, minimum 1 GB | Every run |

Failed, invalid and empty websites are not charged the Website with contacts event, but the run-start charge still applies. The two website events are independent, so one website can incur both, each at most once.

Company profile is off by default and off in the prefilled Console form. Check the choice before you run.

Illustrative cost at the default 512 MB memory, assuming one run and 3 websites that all have contacts:

| Charge | Company profile off | Company profile on, usable for all 3 |
| --- | --- | --- |
| Website with contacts, 3 x $0.003 | $0.00900 | $0.00900 |
| Company profile, 3 x $0.002 | $0.00000 | $0.00600 |
| Run start | $0.00005 | $0.00005 |
| **Total** | **$0.00905** | **$0.01505** |

Set a maximum cost per run in Apify to cap spending. Before you run, check and limit the websites you intend to submit, the add-ons and the current price on the [Store page](https://apify.com/joesimo/contact-details-finder).

## Store page

https://apify.com/joesimo/contact-details-finder

Questions or bugs: open an issue on the Actor's Issues tab on Apify, or email joesimo@mail.grokbot.com.
