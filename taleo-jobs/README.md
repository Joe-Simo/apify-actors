# Taleo Jobs Scraper: jobs from Oracle Taleo career sections

**Paste a company's Taleo career section URL and get its open jobs** as clean rows: title, job number, locations, posted date, job field, schedule, employee status, the full description and the job link. Thousands of employers (engineering firms, hotel groups, hospitals, universities, banks) run their job search on Oracle Taleo Enterprise, the pages at `company.taleo.net/careersection/...`. This Actor reads public sections that use one of the two layouts below. `maxJobsPerSite` limits each section (100 jobs by default, 10 in the prefilled form). Filter by keywords, location, job field and days since posting. No login.

- **$0.001 per job row with status `ok` ($1.00 per 1,000), with or without a description.** This is the job charge only. See [Pricing](#pricing).
- **Both Taleo layouts:** the newer faceted job search (read through the same JSON the page loads, 25 jobs per request) and the older basic search list (first list page only).
- **Small and fast:** plain HTTP, no browser, 256 MB. 201 jobs from 3 sections with descriptions took 51 seconds in the Apify cloud on Nov 13, 2026.

## Illustrative example

This input is for illustration only and is not a default. Before you run, review the exact inputs, any add-ons and fees, and the current price on the Store page. The Store page may list other charges, such as a run-start charge.

```json
{
    "careerSectionUrls": ["https://hdr.taleo.net/careersection/ex/jobsearch.ftl"],
    "maxJobsPerSite": 20
}
```

A past test run on Nov 13, 2026 saved 20 jobs with descriptions, which is 20 x $0.001 = $0.02 in job charges. One row from HDR (only the two description fields are shortened here):

```json
{
    "input": "https://hdr.taleo.net/careersection/ex/jobsearch.ftl?lang=en",
    "company": "hdr",
    "careerSection": "ex",
    "careerSectionUrl": "https://hdr.taleo.net/careersection/ex/jobsearch.ftl?lang=en",
    "sectionTitle": "Job Search",
    "status": "ok",
    "jobId": "791672",
    "jobNumber": "196489",
    "title": "Mechanical Co-op (Winter 2027)",
    "location": "Canada-Ontario-Toronto",
    "locations": [
        "Canada-Ontario-Toronto"
    ],
    "postedDate": "2026-11-13",
    "postedDateText": "Nov 13, 2026",
    "postedDaysAgo": 0,
    "url": "https://hdr.taleo.net/careersection/ex/jobdetail.ftl?job=196489&lang=en",
    "applyUrl": "https://hdr.taleo.net/careersection/ex/jobapply.ftl?job=196489&lang=en",
    "workLocation": null,
    "jobField": "Building Engineering",
    "organization": null,
    "schedule": "Full-time",
    "employeeStatus": "Temporary",
    "jobType": null,
    "jobLevel": null,
    "shift": null,
    "travel": null,
    "unpostingDate": null,
    "salary": {
        "text": "$21.00 - $31.00",
        "min": 21,
        "max": 31,
        "currency": "USD",
        "period": "hour"
    },
    "description": "At HDR, our employee-owners are fully engaged in creating a welcoming environment where each of us is valued and respected, a place where ev ...",
    "descriptionHtml": "<p><span>At HDR, our employee-owners are fully engaged in cr ...",
    "detailFields": {
        "Primary Location": "Canada-Ontario-Toronto",
        "Industry": "Building Engineering",
        "Schedule": "Full-time",
        "Employee Status": "Temporary",
        "Job Posting": "Nov 13, 2026"
    },
    "scrapedAt": "2026-11-13T18:49:33.793Z"
}
```

## How to find a company's Taleo URL

Open the company's careers page and click through to the job search. If the address bar shows `taleo.net/careersection/`, copy it. Examples that worked on Nov 13, 2026:

- `https://hdr.taleo.net/careersection/ex/jobsearch.ftl` (HDR, about 2,290 jobs)
- `https://hyatt.taleo.net/careersection/400/jobsearch.ftl` (Hyatt, one of its regional sections)
- `https://otago.taleo.net/careersection/2/jobsearch.ftl` (University of Otago, older basic search layout)

A `keyword=` in the URL is kept. A job URL (`.../jobdetail.ftl?job=196489`) returns that one job. Career sections on a company's own domain work too when the path has `/careersection/`.

## Pricing

Before you run, review the exact inputs, any add-ons and fees, and the current price on the Store page. The Store page may list other charges, such as a run-start charge.

| Event | Price | When |
|---|---|---|
| Job | $0.001 ($1.00 per 1,000) | One job row saved with status `ok`, with or without a description |

Examples of job charges: 300 job rows x $0.001 = $0.30. A daily feed of 20 companies at 50 new jobs each is 1,000 job rows, or $1.00 a day. These examples cover the job event only, not any other fees.

If a job page cannot be loaded, the job is still saved with its search details and charged. It has no description, and `detailsError` gives the reason. Each run charges for every job it saves, including jobs an earlier run saved.

A run can also save status rows such as `no_jobs`, `failed`, `invalid_url` or `blocked_by_robots`. Check the current Pricing on the [Store page](https://apify.com/joesimo/taleo-jobs) for how they and any other fees are handled. The run stops cleanly at the maximum cost per run you set.

## Use cases

- **Job boards and aggregators:** a steady feed from employers that hire through Taleo.
- **Recruiting and sales intelligence:** see which teams a company is hiring for, where, and how fast.
- **Salary research:** pay ranges found in the description text (many US and Canadian postings state one) as numbers.
- **Job alerts:** schedule a daily run with `postedWithinDays` and compare `jobNumber` with your earlier results to find new jobs. On newer sections `1` means posted today, so a daily run can miss jobs posted after it.

## Example inputs

**1. Engineering jobs at HDR in Texas or Colorado, Water job field, last 28 days.**

```json
{
    "careerSectionUrls": ["https://hdr.taleo.net/careersection/ex/jobsearch.ftl"],
    "searchText": "engineer",
    "locations": ["TX", "Colorado"],
    "jobCategories": ["Water"],
    "postedWithinDays": 28,
    "maxJobsPerSite": 15
}
```

On Nov 13, 2026 this saved 15 jobs in 5 seconds, which is 15 x $0.001 = $0.015 in job charges.

**2. A list of every open job (no descriptions, same job charge, faster).**

```json
{
    "careerSectionUrls": ["https://hdr.taleo.net/careersection/ex/jobsearch.ftl"],
    "includeDetails": false,
    "maxJobsPerSite": 3000
}
```

## Input

| Field | Description |
|---|---|
| `careerSectionUrls` | Taleo career section URLs (job search, advanced search or job detail pages). |
| `searchText` | Keywords searched on every section. Overrides the `keyword=` in a pasted URL. |
| `locations` | Countries, states or cities, matched to each section's own location filter by name (`USA`, `UK`, US state names and codes such as `TX` work). Values the filter does not list are checked as text on each job's locations. |
| `jobCategories` | Job field names from the section's own filter. This Actor cannot apply it on older basic search sections: the setting is ignored there, and jobs from every field are saved and charged. For those, use `searchText` to match words in the job title. |
| `postedWithinDays` | Only jobs posted in the last N days (0 = any date). |
| `includeDetails` | Full description, pay range from text and every labeled job field (default on). |
| `maxJobsPerSite` | Jobs per section (default 100). |
| `maxItems` | Stop after this many jobs in total (0 = no limit). |
| `maxConcurrency` | Requests in flight (default 4, with a short gap between requests). |
| `proxyConfiguration` | Optional Apify Proxy. Off by default and not needed in our tests. |

## Output

One dataset row per job, plus one status row for each section with no matching jobs or an error. The **Jobs** view in the Console shows title, location, posted date, job field, schedule and link. Fields:

- `jobNumber`, `jobId`, `title`, `url`, `applyUrl`.
- `location`, `locations`, `workLocation`.
- `postedDate`, `postedDateText`, `postedDaysAgo`, `unpostingDate`.
- `jobField`, `organization`, `schedule`, `employeeStatus`, `jobType`, `jobLevel`, `shift`, `travel`.
- `salary` (text, min, max, currency, period) when the description states a pay range.
- `detailFields`: every labeled field on the job page as the employer named it. Recruiter, contact and hiring manager fields are left out.
- `description`, `descriptionHtml`, `extraColumns`, `input`, `company`, `careerSection`, `careerSectionUrl`, `status`, `error`, `detailsError`, `scrapedAt`.

The `OUTPUT` record of each run has a summary: jobs saved, jobs on each section, layout, filters matched, requests and retries.

## Use with the API, Make, Zapier or n8n

```bash
curl -X POST "https://api.apify.com/v2/acts/joesimo~taleo-jobs/run-sync-get-dataset-items?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"careerSectionUrls": ["https://hdr.taleo.net/careersection/ex/jobsearch.ftl"], "searchText": "engineer", "maxJobsPerSite": 50}'
```

The response is the list of jobs. The Actor also works from Make, Zapier and n8n through their Apify integrations, and as a tool through the Apify MCP server.

## FAQ

**Which companies are supported?**
Companies whose public job search runs on Oracle Taleo Enterprise (the address contains `/careersection/`) and uses one of the two layouts above. A section that the site's robots.txt disallows is skipped with a `blocked_by_robots` row. Taleo Business Edition sites (`*.tbe.taleo.net`) are a different product and get an `invalid_url` row.

**What happens when a section fails?**
A wrong URL, a host that does not exist, a section with no matching jobs or a section that stops answering gives one status row with the reason. Jobs saved before a section stopped stay in the dataset and are charged. The $0.001 job charge is for job rows with status `ok`. Check the current Pricing on the Store page for any other fees.

**How many jobs can I get from one section?**
`maxJobsPerSite` accepts up to 20,000 on the faceted layout. The default is 100. HDR listed about 2,290 open jobs on Nov 13, 2026.

**Does it need a proxy?**
Not in our tests (0 retries in 214 requests on Nov 13, 2026). The Actor backs off when a host answers HTTP 429 or 5xx.

## Honest limits

- **Older basic search sections return the first list page only** (the employer sets 25 to 100 jobs per page). Otago showed all 31 of its jobs on one page.
- **Job field labels differ by employer.** The common ones are mapped to fixed fields; `detailFields` keeps every label as written.
- **Pay ranges come from the description text,** and the currency is read from the symbol, so `$` reads as USD even on a Canadian posting.
- **Only Taleo.** Workday sites are in our [Workday Jobs Scraper](https://apify.com/joesimo/workday-jobs), Oracle Cloud HCM sites in our [Oracle Cloud HCM Jobs Scraper](https://apify.com/joesimo/oracle-hcm-jobs), SAP SuccessFactors in our [SuccessFactors Jobs Scraper](https://apify.com/joesimo/successfactors-jobs), and Greenhouse, Lever, Ashby and others in our [Multi ATS Jobs Scraper](https://apify.com/joesimo/multi-ats-jobs).
- **No company name search.** You paste the career section URL.
- **No login, no captcha solving.** The Actor reads each host's robots.txt, sends a User-Agent that names this Actor, and only calls `*.taleo.net` or the hosts you give (https only, private addresses refused).

## Responsible use

Taleo career sections are public job boards that employers publish so people can find and apply for jobs. The Actor collects job postings only: recruiter and hiring manager fields are never saved. Respect each employer's terms when you republish their postings, and link to the original job page.

## Support

Missing a field or a filter? Open an issue on the Actor's Issues tab. Contact: joesimo@mail.grokbot.com

Docs and examples for selected Actors: [github.com/Joe-Simo/apify-actors](https://github.com/Joe-Simo/apify-actors/tree/main/taleo-jobs). Not affiliated with Oracle Corporation. Store page: https://apify.com/joesimo/taleo-jobs
