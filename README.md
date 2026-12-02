# ATS sales and hiring alerts for n8n

An n8n workflow that checks the public job boards of a list of companies once a week and posts the new sales and go-to-market roles to Slack. It supports Greenhouse, Lever, Ashby and Workable. It needs no credentials and no paid service.

Typical uses: finding companies that are hiring SDRs or account executives (a buying signal for sales tools and agencies), and tracking competitors' go-to-market hiring.

## What it does

1. Runs every Monday at 08:00 (instance time zone).
2. Reads a company list from the `Config` node.
3. Calls the public job board endpoint of each company.
4. Normalizes the four response formats into one shape.
5. Keeps jobs whose title or department matches a keyword and that were published within the lookback window.
6. Groups the result by company (count plus up to 5 titles with links) and posts one message to a Slack Incoming Webhook.

An optional Google Sheets node (disabled by default) appends every matching job as a row.

## Setup (3 minutes)

1. In n8n choose Import from File and select `ats-sales-hiring-alerts.json`.
2. Open the `Config` node. Edit `companies` (entries of `{ ats, slug }`), and change `departmentKeywords` and `lookbackDays` if needed.
3. In the same node set `slackWebhookUrl` to your Slack Incoming Webhook URL (create one at api.slack.com/apps, Incoming Webhooks).
4. Click Execute Workflow to test, then activate the workflow.

If nothing matches in the lookback window, no Slack message is sent.

## The four public endpoints

| ATS | Endpoint | Slug comes from |
|---|---|---|
| Greenhouse | `https://boards-api.greenhouse.io/v1/boards/{slug}/jobs?content=true` | `boards.greenhouse.io/{slug}` or `job-boards.greenhouse.io/{slug}` |
| Lever | `https://api.lever.co/v0/postings/{slug}?mode=json` | `jobs.lever.co/{slug}` |
| Ashby | `https://api.ashbyhq.com/posting-api/job-board/{slug}` | `jobs.ashbyhq.com/{slug}` |
| Workable | `https://apply.workable.com/api/v1/widget/accounts/{slug}` | `apply.workable.com/{slug}` |

`content=true` is used for Greenhouse because the department is only returned with it. It makes the response larger.

### Finding a slug from a careers URL

Open the company's careers page and click a job. The URL usually points to the ATS and the slug is the first path segment:

- `https://boards.greenhouse.io/anthropic/jobs/123` -> `greenhouse:anthropic`
- `https://jobs.lever.co/spotify/abc-123` -> `lever:spotify`
- `https://jobs.ashbyhq.com/linear/abc-123` -> `ashby:linear`
- `https://apply.workable.com/huggingface/j/ABC123/` -> `workable:huggingface`

Some companies embed a board on their own domain. View the page source or the network tab and look for one of the hosts above.

## Field mapping

| Output field | Greenhouse | Lever | Ashby | Workable |
|---|---|---|---|---|
| title | `title` | `text` | `title` | `title` |
| department | `departments[0].name` | `categories.team` or `categories.department` | `department` | `department` |
| location | `location.name` | `categories.location` | `location` | `city`, `state`, `country` |
| url | `absolute_url` | `hostedUrl` | `jobUrl` | `url` |
| published_at | `first_published`, else `updated_at` | `createdAt` (ms) | `publishedAt` | `published_on`, else `created_at` |

Ashby jobs with `isListed: false` are dropped. Jobs without a usable date are treated as not recent. Keywords match whole words, so `sales` matches "Sales Engineer" but not "Salesforce Admin".

## Limitations

- Public boards only. Private or internal postings are not visible.
- Greenhouse `updated_at` can change on edits, so an old job may look recent if `first_published` is missing.
- Lever `createdAt` is the creation date of the posting, which can differ from when it went live.
- The Workable widget endpoint returns no job description.
- No official rate limits are documented for these endpoints, but they can throttle. Keep the company list reasonable (dozens, not thousands). A company that fails to load is skipped and the others still run.
- Slack message size is limited. The message shows at most 5 jobs per company.
- Results depend on how each company fills in department fields. Title matching covers most gaps.

## Optional: one-call version

The four fetch steps can be replaced by one call to the `ats-jobs-scraper` Apify Actor, which covers the same platforms and returns a single dataset.

Disclosure: I made this Actor. It is paid, at $0.02 per run plus $0.002 per job. The workflow in this repository is free and works fully without it.

HTTP call (replace the token):

```
POST https://api.apify.com/v2/acts/sequined_lacework~ats-jobs-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN
Content-Type: application/json

{
  "companySlugs": ["greenhouse:anthropic", "lever:spotify"],
  "departments": ["Sales"],
  "includeDescriptionMarkdown": false
}
```

For AI agents, the same Actor is available through the Apify MCP server: `https://mcp.apify.com/?actors=sequined_lacework/ats-jobs-scraper`

## License

MIT, see `LICENSE`. Copyright sequined_lacework contributors.
