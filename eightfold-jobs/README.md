# Eightfold Jobs Scraper

Scrape open jobs from any career site that runs on **Eightfold AI** (Talent Intelligence Platform). Paste the careers page URL and get every job with title, full description, locations, department, workplace type, employment type and posted date. One price per job: **$0.001** (about $1 per 1,000 jobs), description included.

Works with Eightfold sites such as Microsoft (apply.careers.microsoft.com), Qualcomm (careers.qualcomm.com) and the many employers on `<company>.eightfold.ai`. No login, no browser, no proxy needed.

## What you get

| Field | Example |
|---|---|
| title | Senior Director, Emerging Accessories - XBOX Devices |
| company | microsoft.com |
| department | Hardware Engineering |
| locations | United States, Washington, Redmond |
| standardizedLocations | Redmond, WA, US |
| workplaceType | ON_SITE, HYBRID or REMOTE |
| employmentType | Full-Time |
| postedAt | 2026-11-13T23:06:00.000Z |
| displayJobId / atsJobId | 200067289 |
| description, descriptionHtml | full job description |
| salaryMin, salaryMax, salaryCurrency, salaryPeriod | when the description states a pay range |
| customFields | site fields such as workSite ("4 days / week in-office"), requiredTravel, roletype |
| url | link to the job page |

## How to use

1. Add one or more career site URLs, for example `https://apply.careers.microsoft.com/careers?domain=microsoft.com` or `https://careers.qualcomm.com/careers`. If the URL has no `domain=` parameter, the Actor reads it from the page.
2. Optional: a keyword and a location (both go to the site's own search), departments, workplace type and "Posted within (days)".
3. Set **Max jobs per site** (the form starts at 20 for a cheap first run) and click Start.

Results come newest first. Turn off **Include description** for a faster run with search fields only, at the same price.

### Input example

```json
{
    "careerSiteUrls": ["https://apply.careers.microsoft.com/careers?domain=microsoft.com"],
    "keyword": "data scientist",
    "location": "United States",
    "postedWithinDays": 7,
    "maxJobsPerSite": 200
}
```

### Output example

```json
{
    "input": "https://apply.careers.microsoft.com/careers?domain=microsoft.com",
    "status": "ok",
    "jobId": "1970393557073246",
    "displayJobId": "200067289",
    "title": "Senior Director, Emerging Accessories - XBOX Devices",
    "url": "https://apply.careers.microsoft.com/careers/job/1970393557073246",
    "company": "microsoft.com",
    "department": "Hardware Engineering",
    "locations": ["United States, Washington, Redmond"],
    "standardizedLocations": ["Redmond, WA, US"],
    "workplaceType": "ON_SITE",
    "postedAt": "2026-11-13T23:06:00.000Z",
    "employmentType": "Full-Time",
    "customFields": { "workSite": "4 days / week in-office", "requiredTravel": "Less than 25%", "roletype": "Individual Contributor" },
    "description": "Overview The XBOX Devices team is shaping the future of gaming hardware..."
}
```

## Pricing

Pay per event: **$0.001 per job saved** (status `ok`). Rows that explain a problem (`invalid_url`, `no_jobs`, `failed`) are free. Platform usage is included in the price. Set "Maximum cost per run" on the run to cap spend; the Actor stops cleanly at the cap.

## Good to know

- The Actor reads the same public JSON the career site's own job search loads (`/api/pcsx`), which the sites' robots.txt files allow. A site whose robots.txt disallows it is skipped.
- Requests run 4 at a time with a short gap and back off on rate limits.
- A run ends cleanly before its timeout (or your **Time limit**), keeping every job already saved. The run summary is in the `OUTPUT` record.
- Sites on the older Eightfold search (no `/api/pcsx`) answer "Not authorized for PCSX" and get a free `failed` row that says so.

## Other job scrapers by joesimo

[Workday Jobs](https://apify.com/joesimo/workday-jobs), [Oracle HCM Jobs](https://apify.com/joesimo/oracle-hcm-jobs), [SuccessFactors Jobs](https://apify.com/joesimo/successfactors-jobs), [Multi ATS Jobs](https://apify.com/joesimo/multi-ats-jobs) (Greenhouse, Lever, Ashby and more).

Independent tool, not affiliated with Eightfold AI or any employer. Job postings are public; you are responsible for how you use the data.
