
# Job Search – Multi-Source Fetch (n8n Workflow)

An n8n sub-workflow that searches **8 job sources** for entry-level / junior roles in Germany (and EU-friendly remote roles), filters out unsuitable postings, removes duplicates and jobs already seen, and returns a clean shortlist of fresh candidates grouped by job category.

It is designed to be called as a **tool by an AI agent** (e.g. a Telegram job-search assistant), or by any other n8n workflow via the *Execute Workflow* node.

---

## Table of Contents

1. [Features](#features)
2. [Architecture](#architecture)
3. [Job Sources](#job-sources)
4. [Requirements](#requirements)
5. [Installation](#installation)
6. [Configuration](#configuration)
7. [Input](#input)
8. [Output](#output)
9. [Node-by-Node Explanation](#node-by-node-explanation)
10. [Filtering Logic](#filtering-logic)
11. [Error Handling](#error-handling)
12. [Customisation](#customisation)
13. [Security Notes](#security-notes)
14. [Limitations](#limitations)
15. [License](#license)

---

## Features

- Searches 8 sources in one run: Bundesagentur für Arbeit, Remotive, Jobicy, Arbeitnow, RemoteOK, StepStone, XING, Kununu/Glassdoor, plus company career pages found through web search.
- Supports multiple job titles at once (comma, semicolon or newline separated).
- Comes with 7 default job categories when no titles are given.
- Drops senior, lead, director, intern, working-student and trainee roles.
- Drops remote roles limited to the US, UK, Canada or LATAM.
- Flags postings that need fluent / C1 / native German.
- Skips jobs that were already sent before, using an n8n Data Table.
- Removes duplicates by job key **and** by title + company.
- Returns up to **20 newest jobs per category**.
- Keeps going if a source fails: every external call uses *continue on error*.

---

## Architecture

```
Receive Search Request  (Execute Workflow Trigger)
        │
        ▼
Prepare Search Titles   (Code)            ─┐
        │                                  │
        ▼                                  │
Search Arbeitsagentur   (HTTP Request)     │
        ▼                                  │
Search Remotive         (HTTP Request)     │  Group: "Query job platforms"
        ▼                                  │
Search Jobicy           (HTTP Request)     │
        ▼                                  │
Search Company Career Sites (Firecrawl)    │
        ▼                                  │
Search Kununu and Glassdoor (Firecrawl)    │
        ▼                                  │
Search StepStone and XING   (Firecrawl)    │
        ▼                                  │
Fetch Arbeitnow Feed    (HTTP Request)     │
        ▼                                  │
Fetch RemoteOK Feed     (HTTP Request)    ─┘
        │
        ▼
Get Seen Jobs           (Data Table)      ─┐  Group: "Shortlist new
        ▼                                  │   candidates"
Build Candidate List    (Code)            ─┘
        │
        ▼
   JSON result returned to the caller
```

The nodes run **one after another** (not in parallel). Each search node runs once per job title, because n8n runs a node once for every incoming item. The final Code node reads every node's output by name with `$('Node Name').all()`.

---

## Job Sources

| # | Source | Method | Auth | Scope |
|---|--------|--------|------|-------|
| 1 | Bundesagentur für Arbeit (Jobbörse) | REST API | Public client ID header | German jobs, last 7 days |
| 2 | Remotive | REST API | None | Remote jobs |
| 3 | Jobicy | REST API | None | Remote jobs |
| 4 | Company career pages | Firecrawl web search | Firecrawl API key | Last week |
| 5 | Kununu / Glassdoor | Firecrawl web search | Firecrawl API key | Last week |
| 6 | StepStone / XING | Firecrawl web search | Firecrawl API key | Last week |
| 7 | Arbeitnow | Public JSON feed | None | Germany + remote |
| 8 | RemoteOK | Public JSON feed | None | Remote jobs |

> LinkedIn and Indeed are excluded on purpose, because they block automated access.

---

## Requirements

- **n8n**: a recent version (self-hosted or n8n Cloud) with support for:
  - `Execute Workflow Trigger` v1.3
  - `HTTP Request` v4.5
  - `Code` v2
  - `Data Table` v1.1
- **Firecrawl community node**: `@mendable/n8n-nodes-firecrawl` (already available on n8n Cloud).
- **Firecrawl API key**: from https://firecrawl.dev
- **An n8n Data Table** named `job_postings`. It must have at least a `job_key` column (see [Configuration](#configuration)).

---

## Installation

1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   ```
2. **Import the workflow into n8n**
   - Open n8n → **Workflows** → **Add workflow** → `...` menu → **Import from File**.
   - Select `Job_Search_Multi_Source_Fetch.json` from this repo.
3. **Install the Firecrawl node** (self-hosted only)
   - **Settings** → **Community Nodes** → **Install** → `@mendable/n8n-nodes-firecrawl`.
4. **Create the credentials and the data table** as described below.
5. **Save** the workflow. If another workflow or agent calls it, also **Publish** it.

---

## Configuration

### 1. Firecrawl credential

Used by 3 nodes: *Search Company Career Sites*, *Search Kununu and Glassdoor*, *Search StepStone and XING*.

- In n8n: **Credentials** → **Add credential** → **Firecrawl API**.
- Paste your key: `YOUR_FIRECRAWL_API_KEY`
- Select this credential in each of the 3 Firecrawl nodes.

### 2. Bundesagentur für Arbeit API key

The *Search Arbeitsagentur* node sends a header:

```
X-API-Key: YOUR_ARBEITSAGENTUR_API_KEY
```

The Bundesagentur für Arbeit publishes this client ID for its public Jobbörse API. See the community docs: https://jobsuche.api.bund.dev/
Replace the placeholder with that value in **Search Arbeitsagentur → Headers → X-API-Key**.

### 3. Data Table `job_postings`

Create it in n8n under **Data Tables**. The workflow only reads `job_key`. The extra columns are used by the calling agent to store results:

| Column | Type | Purpose |
|--------|------|---------|
| `job_key` | string | **Required.** Unique ID, e.g. `ba:12345`, `remotive:678` |
| `short_code` | string | Short reference, e.g. `1-03` |
| `category` | string | Searched job title |
| `title` | string | Job title |
| `company` | string | Company name |
| `location` | string | Location |
| `url` | string | Posting URL |
| `source` | string | Source platform |
| `ats_score` | number | Match score 0–100 |
| `match_summary` | string | One-line reason |
| `status` | string | sent / approved / applied / … |
| `found_date` | string | YYYY-MM-DD |
| `notes`, `tailored_resume`, `cover_letter` | string | Optional |

Then open **Get Seen Jobs** and pick your `job_postings` table. The ID in the exported JSON belongs to the original instance and **won't work on yours**.

---

## Input

The trigger accepts two optional fields:

| Field | Type | Default | Example |
|-------|------|---------|---------|
| `job_titles` | string | 7 default categories (below) | `"Data Analyst, IT Operations"` |
| `location` | string | `Deutschland` | `"Berlin"` |

**Default categories** (used when `job_titles` is empty):

1. Data Analyst
2. IT Business Analyst
3. Junior IT Project Manager
4. Junior Technical Project Manager
5. IT Operations
6. Research Associate Computer Vision
7. Computer Vision Engineer

**Example call** from another workflow (*Execute Workflow* node) or from an AI agent tool:

```json
{
  "job_titles": "Data Analyst; Computer Vision Engineer",
  "location": "München"
}
```

---

## Output

The workflow returns **one item**:

```json
{
  "generated_at": "2026-11-28T08:00:00.000Z",
  "categories": ["Data Analyst", "Computer Vision Engineer"],
  "candidates_per_category": { "Data Analyst": 14, "Computer Vision Engineer": 6 },
  "total_candidates": 20,
  "already_seen_skipped": 42,
  "source_status": {
    "arbeitsagentur": 2, "remotive": 2, "jobicy": 2,
    "company_sites": 2, "kununu_glassdoor": 2, "stepstone_xing": 2,
    "arbeitnow": 1, "remoteok": 1
  },
  "jobs": [
    {
      "category": "Data Analyst",
      "source": "arbeitsagentur",
      "job_key": "ba:10000-1234567890-S",
      "title": "Data Analyst (m/w/d)",
      "company": "Example GmbH",
      "location": "Berlin (Homeoffice possible)",
      "url": "https://www.arbeitsagentur.de/jobsuche/jobdetail/10000-1234567890-S",
      "posted": "2026-11-27",
      "snippet": "Data Analyst, Business Intelligence",
      "remote": true,
      "german_level_warning": false
    }
  ]
}
```

### Output fields

| Field | Meaning |
|-------|---------|
| `generated_at` | ISO timestamp of the run |
| `categories` | Job titles that were searched |
| `candidates_per_category` | Number of fresh jobs returned per title (max 20) |
| `total_candidates` | Total jobs in `jobs` |
| `already_seen_skipped` | Number of job keys already stored in `job_postings` |
| `source_status` | Number of responses received from each source (a rough health check) |
| `jobs[].category` | Which searched title this job matched |
| `jobs[].source` | `arbeitsagentur`, `remotive`, `jobicy`, `arbeitnow`, `remoteok`, `stepstone`, `xing`, `kununu`, `glassdoor`, or `web:<domain>` |
| `jobs[].job_key` | Stable unique ID (`<source>:<id>` or `web:<url without query>`) |
| `jobs[].title` / `company` / `location` | Cleaned, length-limited text |
| `jobs[].url` | Link to the posting |
| `jobs[].posted` | Publish date when the source provides one |
| `jobs[].snippet` | Short description with HTML removed (max 280 characters) |
| `jobs[].remote` | `true` if the role is remote or allows home office |
| `jobs[].german_level_warning` | `true` if the snippet asks for fluent / C1 / C2 / native German |

> Web-search results (`web:*`, `stepstone`, `xing`, `kununu`, `glassdoor`) usually show location as `Germany (check posting)` and may have no company. Open or scrape the URL to get full details.

---

## Node-by-Node Explanation

### 1. Receive Search Request
- **Type:** Execute Workflow Trigger (v1.3)
- **What it does:** Entry point. Another workflow or an AI agent tool starts it.
- **Inputs defined:** `job_titles`, `location`.
- **Caller policy:** only workflows from the same owner can call it (`workflowsFromSameOwner`).

### 2. Prepare Search Titles
- **Type:** Code (JavaScript)
- **What it does:**
  - Splits `job_titles` on `,`, `;` or newline, and trims each part.
  - Uses the 7 default categories if nothing was given.
  - Uses `location`, or `Deutschland` if empty.
  - Creates **one item per title** with:
    - `category`: the original title (used for grouping)
    - `search_term`: the title with the word *junior* removed, for wider search results
    - `location`
- **Why:** each later node then runs once per title.

### 3. Search Arbeitsagentur
- **Type:** HTTP Request (GET)
- **URL:** `https://rest.arbeitsagentur.de/jobboerse/jobsuche-service/pc/v6/jobs`
- **Headers:**
  - `X-API-Key: YOUR_ARBEITSAGENTUR_API_KEY`
  - `User-Agent`: a browser user-agent string
  - `Accept: application/json`
- **Query parameters:**
  | Param | Value | Meaning |
  |-------|-------|---------|
  | `was` | `search_term` | What (job title) |
  | `wo` | `location` | Where |
  | `angebotsart` | `1` | Regular employment (not training or self-employment) |
  | `veroeffentlichtseit` | `7` | Published in the last 7 days |
  | `size` | `25` | Results per page |
  | `page` | `1` | First page |
- **Timeout:** 30 s · **On error:** continue

### 4. Search Remotive
- **Type:** HTTP Request (GET)
- **URL:** `https://remotive.com/api/remote-jobs`
- **Query:** `search = search_term`, `limit = 20`
- **Timeout:** 30 s · **On error:** continue

### 5. Search Jobicy
- **Type:** HTTP Request (GET)
- **URL:** `https://jobicy.com/api/jobs`
- **Query:** `tag = search_term`, `count = 30`
- **Timeout:** 30 s · **On error:** continue

### 6. Search Company Career Sites
- **Type:** Firecrawl → Map/Search → `search`
- **Query:**
  `<search_term> entry level job Germany careers apply -site:linkedin.com -site:indeed.com -site:indeed.de -site:stepstone.de -site:glassdoor.de -site:kununu.com`
- **Limit:** 10 results · **Time filter (`tbs`):** `qdr:w` (past week)
- **Goal:** find **direct company apply pages** and leave out the big job boards.
- **Always output data:** yes · **On error:** continue

### 7. Search Kununu and Glassdoor
- **Type:** Firecrawl search
- **Query:** `<search_term> job Germany (site:kununu.com OR site:glassdoor.de)`
- **Limit:** 10 · **Time filter:** past week · **On error:** continue

### 8. Search StepStone and XING
- **Type:** Firecrawl search
- **Query:** `<search_term> job Germany (site:stepstone.de/stellenangebote OR site:xing.com/jobs)`
- **Limit:** 10 · **Time filter:** past week · **On error:** continue
- Later, only URLs that match `stepstone.de/stellenangebote` or `xing.com/jobs/` are kept.

### 9. Fetch Arbeitnow Feed
- **Type:** HTTP Request (GET)
- **URL:** `https://www.arbeitnow.com/api/job-board-api`
- **Execute once:** yes. The feed is fetched one time and matched to every category later.
- **Timeout:** 30 s · **On error:** continue

### 10. Fetch RemoteOK Feed
- **Type:** HTTP Request (GET)
- **URL:** `https://remoteok.com/api`
- **Header:** `User-Agent: Mozilla/5.0 (n8n job search assistant)` (RemoteOK requires one)
- **Execute once:** yes · **Always output data:** yes · **On error:** continue

### 11. Get Seen Jobs
- **Type:** Data Table → Get rows
- **Table:** `job_postings`
- **Return all:** yes · **Execute once:** yes · **Always output data:** yes, so the flow continues when the table is empty
- **Purpose:** loads every `job_key` that was sent before, so those jobs are skipped.

### 12. Build Candidate List
- **Type:** Code (JavaScript)
- **What it does:**
  1. Reads the output of every earlier node with a safe helper. A failed node returns `[]` and doesn't stop the run.
  2. Maps each source's response format to one common job format (see [Output](#output)).
  3. Applies all filters (see [Filtering Logic](#filtering-logic)).
  4. Removes duplicates and skips jobs that were already seen.
  5. Groups jobs by category, sorts them newest first, and keeps the top 20 per category.
  6. Returns one summary item with `jobs`, counts and `source_status`.

---

## Filtering Logic

All filters live in **Build Candidate List**.

| Filter | Rule |
|--------|------|
| **Seniority / role type** | Title is dropped if it contains: `senior`, `sr.`, `lead`, `principal`, `head of`, `director`, `staff engineer`, `vp`, `chief`, `werkstudent`, `working student`, `praktikum`, `praktikant`, `internship`, `intern`, `ausbildung`, `trainee` |
| **Category match** | For Remotive, Jobicy, Arbeitnow, RemoteOK and web results, the title must contain at least 2 meaningful words from the category, or all of them if the category has fewer than 2. Ignored words: `junior`, `it`, `and`, `the`, `of`, `for`, and any word shorter than 3 letters. Arbeitsagentur results skip this check because the API already searched by title. |
| **Geography (remote boards)** | If a location is given, it must match Germany / Deutschland / Europe / EU / EMEA / worldwide / anywhere / global / a major German city. It must **not** be "US only", "USA only", "United States only", "Canada only", "UK only", "LATAM only" or "Americas only". |
| **Blocked domains** | `linkedin.*` and `indeed.*` are always dropped. StepStone/XING links are only kept from the StepStone/XING search. |
| **Arbeitnow locale** | Non-German Arbeitnow pages (`/fr/`, `/nl/`, `/es/`, `/it/`) are dropped. |
| **Already seen** | `job_key` already exists in `job_postings` → skipped. |
| **Duplicates** | Same `job_key`, **or** same `title + company` (case-insensitive) → skipped. |
| **German level flag** | Not a filter. Sets `german_level_warning: true` if the snippet mentions fluent German, *fließend Deutsch*, *verhandlungssicher*, *Muttersprache*, native German, C1, C2, *sehr gute Deutschkenntnisse* or excellent German. |
| **Limit** | Max 20 newest jobs per category. |

---

## Error Handling

- Every HTTP and Firecrawl node uses **On Error → Continue (regular output)**, so one failing source doesn't stop the workflow.
- Firecrawl, RemoteOK and Data Table nodes use **Always Output Data**, so the chain keeps running when they return nothing.
- `Build Candidate List` wraps every node read in `try/catch`.
- Check `source_status` in the output to see which sources answered. A value of `0` means that source returned nothing.

---

## Customisation

| What | Where |
|------|-------|
| Default job titles | `Prepare Search Titles` → `defaults` array |
| Default location | `Prepare Search Titles` → `'Deutschland'` |
| Look-back window (Arbeitsagentur) | `veroeffentlichtseit` (days) |
| Look-back window (Firecrawl) | `tbs`: `qdr:d` (day), `qdr:w` (week), `qdr:m` (month) |
| Results per source | `size`, `limit`, `count` query params / Firecrawl `limit` |
| Excluded seniority words | `SENIOR` regex in `Build Candidate List` |
| German-level detection | `GERMAN` regex |
| Allowed / blocked regions | `GEO_OK` / `GEO_BAD` regex |
| Max jobs per category | `.slice(0, 20)` in `Build Candidate List` |
| Add a new source | Add a node before `Get Seen Jobs`, then read it in `Build Candidate List` with `safe('Node Name')` and map it with `push({...})` |

---


## Limitations

- Web-search results (Firecrawl) often have no company, location or full description. Open the URL for details.
- StepStone, XING, Glassdoor and Kununu can block scraping of single pages.
- Public APIs (Arbeitsagentur, Remotive, Jobicy, Arbeitnow, RemoteOK) can change their format or rate limits without notice.
- Category matching is keyword-based, so some relevant jobs with unusual titles may be missed.
- Firecrawl searches use Firecrawl credits: 3 searches × number of job titles per run.
- The workflow **does not** apply to jobs or send messages. It only finds and filters them.

---

## License

MIT. See `LICENSE`.
