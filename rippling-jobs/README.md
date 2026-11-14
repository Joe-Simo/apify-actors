# Rippling Jobs Scraper

Get every open job from any company that hires through **Rippling Recruiting** (job boards at `ats.rippling.com/<company>/jobs`). Paste one or many board URLs, or just the slugs, and get clean rows with the full description, posted pay ranges, locations, workplace type (remote, hybrid, on site), department, employment type and posted date.

No login, no browser, no proxy. It reads the same public JSON the job board page loads, so runs are fast and cheap: about 400 jobs a minute.

## What you get

| Field | Example |
| --- | --- |
| title | Senior Software Engineer, Security |
| companyName | Rippling |
| department, baseDepartment, departmentTree | Engineering |
| location, locations | San Francisco, CA; New York, NY (each with city, state, country, codes and workplace type) |
| workplaceTypes, isRemote | ["ON_SITE"], false |
| employmentType, employmentTypeCode | Salaried, full-time / SALARIED_FT |
| salaryMin, salaryMax, salaryCurrency, salaryPeriod | 168000, 280000, USD, year |
| payRanges | every posted range with its tier label (US Tier 1, US Tier 2...) |
| postedAt, daysSincePosted | 2026-10-12T20:15:18.839Z, 32 |
| description, descriptionHtml | full job text, plus the original HTML |
| url | the job page on ats.rippling.com |

Pay comes from Rippling's own pay range field. When a company leaves that empty but writes a range in the description, it is read from the text and `salarySource` says `description`.

## How to use it

1. Find the company's Rippling board. It looks like `https://ats.rippling.com/acme/jobs` (careers pages often link to it from the Apply button).
2. Paste the URL, a job URL, or just `acme` into **Rippling job boards**. Add as many boards as you like.
3. Optional filters: keywords (title or department), locations (city, state, country, or `remote`), departments, workplace type, posted within N days.
4. Run. Download as JSON, CSV or Excel, or call it from the API.

Leave the board list empty for a 20 job demo from Rippling's own board.

### Input example

```json
{
    "boardUrls": ["https://ats.rippling.com/rippling/jobs"],
    "keywords": ["engineer"],
    "locations": ["Seattle", "remote"],
    "postedWithinDays": 30,
    "maxJobsPerBoard": 200
}
```

### Output example

```json
{
    "status": "ok",
    "title": "Senior Software Engineer, RQL",
    "companyName": "Rippling",
    "department": "Engineering",
    "location": "Seattle, WA; San Francisco, CA",
    "workplaceTypes": ["ON_SITE"],
    "employmentType": "Salaried, full-time",
    "salaryMin": 168000,
    "salaryMax": 280000,
    "salaryCurrency": "USD",
    "salaryPeriod": "year",
    "postedAt": "2026-09-25T20:19:41.194Z",
    "url": "https://ats.rippling.com/rippling/jobs/d844ab08-14e9-4f6b-a4b2-8783d4301486"
}
```

A run summary (jobs per board, filters, request counts) is saved in the `OUTPUT` record of the run's key-value store.

## Pricing

**$1.00 per 1,000 jobs** ($0.001 per job), with or without the description. You pay only for job rows. Rows for a bad URL, a board with no matching jobs, or an error are free. Set **Maximum cost per run** in the run options to cap spend; the Actor stops cleanly at the cap.

## Tips

- Slugs are case sensitive: `rippling` works, `Rippling` does not.
- Turn **Include description** off for a fast list of titles, departments and locations (one request per 500 jobs).
- Keyword and location filters run on the job list before any job record is loaded, so filtered runs are faster.
- Use **Max jobs in total** and **Time limit** to keep scheduled runs short.

## Use cases

- Track hiring at target accounts for sales prospecting (new roles, new departments, new locations).
- Build a job board or a niche feed from companies on Rippling.
- Salary benchmarking from posted pay ranges.
- Monitor competitors' hiring with a daily schedule and `postedWithinDays: 1`.

## Data and compliance

The Actor reads only public job postings that companies publish on their Rippling job boards. It does not log in, does not read application forms or EEO settings, and does not collect candidate data. Requests are rate limited (4 in flight with a short gap) and retried with backoff on errors. Job descriptions are returned as the employer published them.

## Related Actors

- [Workday Jobs Scraper](https://apify.com/joesimo/workday-jobs)
- [Taleo Jobs Scraper](https://apify.com/joesimo/taleo-jobs)
- [Greenhouse, Lever, Ashby and more: Multi ATS Jobs](https://apify.com/joesimo/multi-ats-jobs)
- [Oracle HCM Jobs Scraper](https://apify.com/joesimo/oracle-hcm-jobs)
- [SuccessFactors Jobs Scraper](https://apify.com/joesimo/successfactors-jobs)

Questions or a board that does not work? Open an issue on the Actor's Issues tab and include the board URL.
