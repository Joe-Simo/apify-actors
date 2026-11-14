# BambooHR Jobs Scraper

Get every open job from any company that hires through **BambooHR** (careers sites at `<company>.bamboohr.com/careers`). Paste one or many careers URLs, or just the company subdomains, and get clean rows with the full description, compensation, city, state, country, postal code, department, employment status (full time, part time), workplace type (on site, remote, hybrid), minimum experience and posted date.

No login, no browser, no proxy. It reads the same public JSON the careers page loads, so runs are fast and cheap: a 99 job run across 14 careers sites took 27 seconds.

BambooHR is used by tens of thousands of small and mid-sized employers (staffing agencies, nonprofits, schools, city governments, clinics, startups), so these jobs rarely show up in the big ATS scrapers.

## What you get

| Field | Example |
| --- | --- |
| title | Automotive Service Tech - Hiring Now |
| department | Community Services |
| location, city, state, country, postalCode | Metro OKC, Oklahoma, United States, 73119 |
| workplaceType, isRemote | ON_SITE, false |
| employmentStatus | Full-Time |
| minimumExperience | Entry-level |
| compensation | $18.00-$19.00 (as the employer typed it) |
| salaryMin, salaryMax, salaryCurrency, salaryPeriod | 18, 19, USD, hour |
| postedAt, daysSincePosted | 2026-11-13T00:00:00.000Z, 1 |
| description, descriptionHtml | full job text, plus the original HTML |
| url | the job page on `<company>.bamboohr.com/careers/<id>` |

Pay comes from BambooHR's compensation field. In our test run of 99 jobs, 79 had it filled. When it is empty but the description states a range, the range is read from the text and `salarySource` says `description`. A floor such as `$17.00+` gives `salaryMin` 17 and an empty `salaryMax`.

## How to use it

1. Find the company's BambooHR careers site. It looks like `https://acme.bamboohr.com/careers` (the Apply links on a company's own careers page often point there).
2. Paste the URL, a job URL (`https://acme.bamboohr.com/careers/123`), or just `acme` into **BambooHR careers sites**. Add as many sites as you like.
3. Optional filters: keywords (title or department), locations (city, state, US state code, country, or `remote`), departments, workplace type, posted within N days.
4. Run. Download as JSON, CSV or Excel, or call it from the API.

Leave the site list empty for a 20 job demo from `hirego1.bamboohr.com`.

### Input example

```json
{
    "boardUrls": ["https://hirego1.bamboohr.com/careers", "cityofbowie", "stjoestreatment"],
    "keywords": ["technician", "cook"],
    "locations": ["OK", "New York"],
    "postedWithinDays": 30,
    "maxJobsPerBoard": 200
}
```

### Output example

```json
{
    "status": "ok",
    "jobId": "6432",
    "title": "Assembly Technician - Hiring Now!",
    "boardSlug": "hirego1",
    "employmentStatus": "Full-Time",
    "location": "Yukon, Oklahoma, United States",
    "workplaceType": "ON_SITE",
    "minimumExperience": "Entry-level",
    "compensation": "$18.00-$19.00",
    "salaryMin": 18,
    "salaryMax": 19,
    "salaryCurrency": "USD",
    "salaryPeriod": "hour",
    "postedAt": "2026-11-13T00:00:00.000Z",
    "url": "https://hirego1.bamboohr.com/careers/6432"
}
```

A run summary (jobs per site, filters, request counts) is saved in the `OUTPUT` record of the run's key-value store.

## Pricing

**$1.00 per 1,000 jobs** ($0.001 per job), with or without the description. You pay only for job rows. Rows for a bad URL, a site with no matching jobs, a company that is not on BambooHR, or an error are free. Set **Maximum cost per run** in the run options to cap spend; the Actor stops cleanly at the cap.

## Tips

- An unknown subdomain does not exist on BambooHR, and the Actor says so in a free `failed` row ("Company not found on BambooHR").
- Jobs come newest first, so **Max jobs per site** keeps the most recent postings.
- Turn **Include description** off for a fast list of titles, departments, cities and employment status (one request per site). The posted date, country, postal code and compensation need the description request.
- Keyword, location and department filters run on the job list before any job record is loaded, so filtered runs are faster.
- Use **Max jobs in total** and **Time limit** to keep scheduled runs short.

## Use cases

- Track hiring at small and mid-sized target accounts for sales prospecting (new roles, new locations).
- Build a local or niche job board from employers on BambooHR.
- Hourly pay benchmarking from the compensation field.
- Monitor employers with a daily schedule and `postedWithinDays: 1`.

## Data and compliance

The Actor reads only public job postings that companies publish on their BambooHR careers sites, and it checks each site's robots.txt first. It does not log in, does not read or copy application forms, EEO questions or hiring contacts, and does not collect candidate data. Requests are rate limited (4 in flight with a short gap) and retried with backoff on errors. Job descriptions are returned as the employer published them.

## Related Actors

- [Workday Jobs Scraper](https://apify.com/joesimo/workday-jobs)
- [Greenhouse, Lever, Ashby and more: Multi ATS Jobs](https://apify.com/joesimo/multi-ats-jobs)
- [Taleo Jobs Scraper](https://apify.com/joesimo/taleo-jobs)
- [Oracle HCM Jobs Scraper](https://apify.com/joesimo/oracle-hcm-jobs)
- [SuccessFactors Jobs Scraper](https://apify.com/joesimo/successfactors-jobs)

Questions or a site that does not work? Open an issue on the Actor's Issues tab and include the careers URL.
