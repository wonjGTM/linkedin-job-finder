# ConnectionExplorer

A Claude skill that finds open jobs connected to your professional network, ranks them by fit and access, and drafts evidence-backed outreach — all tracked in a career workbook you own.

Most job searches start with job boards. ConnectionExplorer starts with the people you already know: it reads your LinkedIn connections export and your resume, maps the companies in your network, confirms open roles on each company's live job board, and recommends who to reach out to and how.

## What it does

- **Imports your network** from a LinkedIn `Connections.csv` export (or the data-archive ZIP), deduplicates contacts and normalizes company names.
- **Builds your profile** from your resume — skills, seniority, role families and adjacent roles — and confirms targets and hard constraints with you in one turn.
- **Sweeps every connected company, not a shortlist.** By default it searches every company in your export, in batches, saving progress after each one. Preferred companies affect scoring and queue order only, never which companies get searched. Until every company is searched or marked as having no public board, results are reported as "X of Y companies searched." An optional 25-company quick look is available and is clearly labeled as partial.
- **Verifies roles on live job boards** (Greenhouse, Ashby, Lever, Workday and company careers pages). It reads each board in full and checks every listing for relevant and adjacent titles. Aggregators are treated as leads only; every role is marked *Verified open*, *Closed* or *Could not verify*.
- **Scores each job 0–100** on role fit, network access, company fit and freshness, with a one-line rationale.
- **Recommends a networking play** per role (direct referral, insider conversation, warm intro, reconnect, validate first) and drafts short, personalized outreach messages under 80 words.
- **Delivers a workbook** — a native Google Sheet if Google Drive/Sheets is connected, otherwise a formatted XLSX — with Dashboard, Job Opportunities, Network Intelligence, Outreach, Emerging Opportunities, Search Coverage and Settings tabs.
- **Supports repeat modes**: refresh, expand to the next batch of companies, network update from a new export, and outreach updates — preserving your notes and statuses.

## Guardrails

- Uses only your own export, files you supply and public sources. No LinkedIn scraping, login automation or private feed monitoring.
- Never sends messages, connection requests or applications. It drafts; you send.
- Never invents jobs, people, links or relationships.
- States which capability tier it is running at (Full, Standard, Search-only, Lite, Chat only) and what coverage it could not reach.

## Quick start (no install)

New to skills? Open [PROMPT.md](PROMPT.md), copy everything below the line, and paste it into a new chat with an AI assistant that can read files, run code and browse the web. The assistant walks you through exporting your LinkedIn connections, uploading your resume and confirming your preferences, then runs the full search. It follows the same workflow as the skill.

## Installation (as a skill)

1. Download or clone this repository.
2. Zip the `ConnectionExplorer` folder (with `SKILL.md` at its top level).
3. In Claude, go to **Settings → Capabilities → Skills** and upload the ZIP.

For best results, enable code execution and web access, and connect Google Drive/Sheets if you want a native Google Sheet.

## Usage

Start with:

> Use ConnectionExplorer to find jobs in my network. Here's my LinkedIn Connections.csv and my resume.

To get your connections: LinkedIn → Settings & Privacy → Data privacy → [Download your data](https://www.linkedin.com/mypreferences/d/download-my-data) → "Download larger data archive."

Follow-up prompts:

- *Refresh:* "Use ConnectionExplorer to refresh this workbook, preserve my notes and statuses, and report changes."
- *Continue the sweep:* "Continue ConnectionExplorer from the next pending company in Search Coverage."
- *Network update:* "Here's a new Connections.csv — update my ConnectionExplorer network."

## Files

```
ConnectionExplorer/
├── SKILL.md                 # Skill entry point
├── references/
│   └── workflow.md          # Full workflow and output contract
├── PROMPT.md                # Copy-and-paste version, no install needed
├── README.md
└── LICENSE
```

## About

Built and maintained by [Wonji Choi](https://www.linkedin.com/in/wonjichoi/) — PMM/GTM leader with experience at Glean, Meta, BCG Digital Ventures, and CellarTracker.

## License

This work is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE](LICENSE) for details.
