# Daily Content Pipeline Automation 

An n8n workflow that turns a content site's public articles into one reviewed, source-checked Facebook post per day. It reads the site's sitemap, picks an article it has not used before, drafts a short post with an LLM, and then checks the draft twice before a person sees it: a second model compares it with the source text, and rule checks in code catch over-long posts, wrong hashtag counts, banned claim wording, and prices or numbers that are not in the source. Approved drafts go to a human reviewer on Telegram, every run is logged, and failures send an alert.

**Status:** runs end to end in approval mode: extraction, selection, drafting, guardrails, Telegram review, logging and failure alerts. The Facebook publish step is built but has not been tested against a live Page, because Facebook returned a generic error each time I tried to create a test Page. See [Known limitations](#known-limitations).

## Contents

- [What it does](#what-it-does)
- [How it works](#how-it-works)
- [Guardrails](#guardrails)
- [Screenshots](#screenshots)
- [Sample output](#sample-output)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Design decisions](#design-decisions)
- [Testing](#testing)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Background](#background)
- [Repository contents](#repository-contents)
- [Author](#author)

## What it does

- **Reads, never scrapes blindly.** It uses the site's own sitemap, follows `robots.txt` (including its crawl delay and blocked paths), and fetches one article per run.
- **Never repeats itself.** Every handled URL (published, drafted or rejected) is stored in a data table, and the picker skips anything already in it.
- **Drafts from the source only.** The post has a hook, 2 to 4 short lines, a call to action and 3 to 5 hashtags, under 500 characters, using only facts found in the article.
- **Checks before a person sees it.** A second model reviews the draft against the source, and deterministic rules back it up.
- **Keeps a human in the loop.** A config flag switches between sending the draft to a reviewer and publishing it.
- **Fails loudly.** HTTP and model calls retry on temporary errors, and a separate error workflow sends a Telegram alert naming the node that failed.

## How it works

```mermaid
flowchart TD
    A[Schedule Trigger daily / Manual Trigger] --> B[Config: approval_mode, page ID, reviewer chat ID]
    B --> C[Fetch articles sitemap]
    C --> D[Parse XML]
    D --> E[Extract 20 newest URLs, skip robots.txt-disallowed paths]
    E --> F[Get logged URLs from data table]
    F --> G[Pick one unposted URL]
    G --> H{Any new article?}
    H -- no --> H1[Telegram alert: no new content]
    H -- yes --> I[Wait 10s crawl delay]
    I --> J[Fetch article page]
    J --> K[Parse title, description, image, body text]
    K --> L[LLM: generate post]
    L --> M[LLM: compliance check against source]
    M --> N[Rule checks: length, hashtags, banned wording, prices]
    N --> O{Approved?}
    O -- no --> O1[Telegram alert with issues] --> O2[Log: rejected_by_guardrail]
    O -- yes --> P{Approval mode?}
    P -- on --> P1[Send draft to reviewer on Telegram] --> P2[Log: pending_approval]
    P -- off --> Q[Publish to Facebook Page] --> Q1[Log: published with post ID]
    O2 --> R[(Data table: placidway_posts)]
    P2 --> R
    Q1 --> R
    Z["Separate workflow: Error Trigger"] --> Z1[Telegram alert: workflow failed]
```

| Component | Choice |
|---|---|
| Automation platform | n8n (self-run, SQLite) |
| Post writer | Google Gemini 2.5 Flash |
| Compliance checker | Google Gemini 3.5 Flash-Lite (a different model keeps the check independent of the writer and spreads free-tier quota) |
| Review and alerts | Telegram bot |
| Store and run log | n8n Data table (`placidway_posts`) |
| Publishing | Facebook Graph API `POST /{page-id}/feed` |

## Guardrails

A post is approved only if every layer agrees.

**Layer 1: second-model review.** A separate model call compares the draft with the source text and returns `{"pass": true/false, "issues": [...]}`. It fails posts that make medical claims, imply outcomes, state a price not in the source, or state any fact the source does not support.

**Layer 2: deterministic rules in code.**

| Rule | Behaviour |
|---|---|
| Length | Fails if the post exceeds 500 characters before the link |
| Hashtags | Fails unless the post has 3 to 5 hashtags |
| Banned wording | Fails on claim words such as cure, guarantee, risk-free, miracle, painless, no side effects, safe and effective, world-class, best, leading, state-of-the-art, life-saving, high-quality, renowned, exceptional, unmatched, skillful, esteemed |
| Invented prices | Fails if the post contains a currency amount that does not appear in the source text |
| Thin source | Fails if the page has too little usable text |

The generator prompt also tells the model to use only facts from the source, avoid medical claims and promises of outcomes, avoid superlatives, and never describe the quality, skill or reputation of doctors, hospitals, clinics or countries, even when the source does.

**Fail closed.** If the checker cannot run, the workflow errors and alerts instead of posting unchecked content.

## Screenshots

**The main workflow on the n8n canvas**

![Main workflow on the n8n canvas](workflow-canvas.png)

**The run log and never-post-twice table**

![Data table showing logged runs](Data-table.png)

**A forced bad draft rejected by the guardrails**

![Telegram alert showing the guardrail rejection](guardrail-rejection.png.webp)

**A failure alert from a scheduled run**

![Telegram alert for a failed scheduled run](failure-alert.png.webp)

## Sample output

Each post below was checked by hand against its source page. Rule versions are noted because the prompt and banned-word list were tightened during testing.

**Sample 1: Heart transplantation in Saudi Arabia** (after the superlatives prompt fix)
Source: https://www.placidway.com/article/9843/Heart-Transplantation-in-Saudi-Arabia-Bringing-New-Hope-to-Patients-Through-Coordinated-Multi-City-Organ-Donation

```
Explore heart transplantation in Saudi Arabia.
KFSHRC in Riyadh performs these procedures.
It involves coordinated multi-city organ donation, with hearts retrieved from Abu Dhabi, Jeddah, and Riyadh.
Operations are led by cardiac specialists, adhering to a strict 5-hour transport window.
Learn more about these procedures.
#HeartTransplant #SaudiArabia #MedicalTourism #KFSHRC
```

Result: approved, no issues. The hospital, the donor cities and the transport window all appear in the article.

**Sample 2: Orthopedic surgery in Mexico** (after the tightened rules)
Source: https://www.placidway.com/article/5295/orthopedic-surgery-mexico-us-patient-planning-story

```
Planning orthopedic surgery in Mexico?
Explore considerations for implants, rehabilitation, and travel.
Learn how to compare options and create a recovery plan.
Understand itemized quotes for services like surgeon and hospital room.
Factor in additional costs such as pre-op work and lodging.
Plan your journey with helpful insights.
#MedicalTourism #OrthopedicSurgery #MexicoHealth #PatientPlanning
```

Result: approved, no issues. The article contains many price ranges; the post correctly left them all out.

**Sample 3: Stem cell therapy destinations** (after the tightened rules)
Source: https://www.placidway.com/article/5261/stem-cell-therapy-guadalajara-destination-comparison

```
Considering stem cell therapy abroad?
We compare destinations like Guadalajara, Mexico City, and Panama City.
Our ranking considers factors such as travel access, aftercare, and provider checks for U.S. patients.
This helps you start your inquiry, with emphasis on safety and regulatory transparency.
Explore options to plan your medical journey.
#MedicalTourism #StemCellTherapy #TravelForHealth #PlacidWay
```

Result: approved, no issues. Every statement matches the article. The source is a cautionary guide and the post does not carry that caution over, which is why sensitive topics need human review (see [Known limitations](#known-limitations)).

**A gap found in testing: Istanbul hospitals** (before the tightened rules)
Source: https://www.placidway.com/article/2069/Best-Hospitals-in-Istanbul-Turkey

The first draft said Istanbul has "professional, high-quality doctors". The phrase comes from the article's own promotional text, so the "only facts in the source" check correctly passed it, and it was not yet in the banned list. It is still an unverifiable quality claim. I added the prompt rule and banned words described above, and a rerun of the same article no longer used the phrase. A similar case came up with the heart transplantation article, whose own summary calls a hospital's infrastructure "world-class", which led to the superlatives rule.

## Quick start

**Requirements:** a recent n8n version that includes Data tables, a Google AI Studio API key, a Telegram bot token, and optionally a Facebook test Page with a Page access token.

1. **Import both workflows.** In n8n create a new workflow, open the menu, choose *Import from file*, and select `PlacidWay Daily Facebook Post (Assessment).json`. Repeat in a second, separate new workflow with `PlacidWay Error Alert.json`.
2. **Create the data table.** Name it `placidway_posts` with six text columns: `url`, `title`, `status`, `post_text`, `fb_post_id`, `ran_at`. Open the **Get Logged URLs** and **Log Run** nodes and select this table.
3. **Add credentials in n8n.** No environment variables are required. Secrets live in n8n's credential store and are not included in exported workflow files.
   - *Google Gemini (PaLM) API*: attach to **Gemini Model (Generate)** and **Gemini Model (Check)**.
   - *Telegram API* (token from @BotFather): attach to **Alert No Content**, **Alert Rejected** and **Send Draft to Reviewer** in the main workflow, and to **Alert Error** in the error workflow.
   - *Facebook Graph API* (Page access token): attach to **Publish to Facebook**. Only needed for auto-publish mode.
4. **Edit the Config node** (see below), and type your Telegram chat ID directly into the **Alert Error** node in the error workflow, which cannot read from Config.
5. **Connect the error workflow.** In the main workflow's *Settings*, set *Error workflow* to `PlacidWay Error Alert`. n8n does not allow a workflow to be its own error handler in the version used here, so the alert lives in a separate workflow.
6. Keep the main workflow unpublished while testing, and publish it when you want the daily schedule to run.

**Running it**

- **Manual test:** click *Execute workflow*. One run takes about a minute (10 seconds of that is the crawl-delay wait).
- **Approval mode (`true`, the recommended default):** the draft arrives on Telegram and is logged as `pending_approval`.
- **Auto-publish (`false`):** the post is sent to the Facebook Page and logged as `published` with its post ID.
- **Reset an article:** delete its row from `placidway_posts` and it becomes eligible again.

## Configuration

**Config node values**

| Field | Meaning |
|---|---|
| `approval_mode` | `true`: send the draft to the reviewer on Telegram. `false`: publish to the Facebook Page |
| `fb_page_id` | ID of the test Facebook Page (used only in auto-publish mode) |
| `reviewer_chat_id` | Telegram chat ID that receives drafts and alerts |

**Data table `placidway_posts`**

| Column | Content |
|---|---|
| `url` | Source article URL (the never-post-twice key) |
| `title` | Article title |
| `status` | `published`, `pending_approval` or `rejected_by_guardrail` |
| `post_text` | The generated post, including the link when it was drafted or published |
| `fb_post_id` | Facebook post ID (empty unless published) |
| `ran_at` | Timestamp of the run |

**Pointing it at a different site.** The workflow is set up for one site's articles sitemap. To use another site, change the sitemap URL in **Fetch Articles Sitemap**, rebuild the blocked-path list in **Extract Recent URLs** from that site's own `robots.txt`, adjust the crawl delay and `User-Agent`, and update the brand wording in the two prompts.

## Design decisions

**Extraction: the site's sitemap.** `robots.txt` lists a sitemap index with a separate sitemap per content type. The workflow uses the articles sitemap because it is the site's own published list of URLs, it needs one request instead of crawling listing pages, it includes `lastmod` so the newest content can be sorted first, and it avoids fragile scraping of page layouts. Each chosen article is then read with a single request, taking title, description and image from the standard `og:` meta tags, which are more stable than page markup. An RSS feed or a headless browser would add cost without benefit here.

**Respecting robots.txt.** The site allows `/` for all agents and sets `Crawl-delay: 10`. The workflow makes two requests per run (one sitemap, one article) with a 10-second wait between page fetches, and identifies itself in the `User-Agent` header. A filter in code drops any URL under a disallowed path (`/api/v1/`, `/ajax/`, `/data/`, `/uploads/`, `/blog_old/`, `/blog_include/`, `/solutions/`, `/language/`). The page image is never downloaded; Facebook fetches the preview image itself from the linked article, which avoids touching disallowed paths. Only public pages are read.

**Never posting the same URL twice.** A data table stores every URL that has been published, drafted or rejected. Rejected URLs are stored too, so one failing article cannot block the workflow forever. Each run removes known URLs from the 20 newest candidates and picks the first remaining one.

**Approval mode.** A flag in the Config node switches between sending a draft to a reviewer and publishing. The first version is deliberately conservative: it should run in approval mode until the guardrails have been tuned on more articles.

**Failures, retries and alerts.** HTTP request nodes retry up to three times with a delay, and the model calls are set to retry on temporary errors such as HTTP 503 overload from Gemini. If a scheduled run still fails, the error workflow sends a Telegram message naming the workflow, the failing node and the error. A separate alert fires when no unposted article is available.

**Prompt changes after testing.** Testing on harder articles exposed gaps, described under [Sample output](#sample-output). The generator prompt now forbids superlatives and any description of the quality, skill or reputation of doctors, hospitals, clinics or countries, even when the source uses such wording, and the banned-word list was widened to match.

## Testing

**Guardrail rejection test.** I temporarily appended "Guaranteed cure, only $4,999." to a real draft (the stem cell post) and ran the workflow. The post was rejected, a Telegram alert listed the issues, and the run was logged as `rejected_by_guardrail`. The alert named the banned claim wording ("Guaranteed") and the possible invented price ($4,999). The second-pass model also returned comments, but they concerned other phrases in the draft ("Our", "Compare options"), not the injected claim. That shows why there are two layers: the deterministic rules caught the claims reliably, while the model reviewer's judgement varies between runs. The test line was removed afterwards.

**Failure alert test.** I temporarily replaced the sitemap URL with an unresolvable domain, set the schedule to run every minute, and published the workflow. The scheduled runs failed at **Fetch Articles Sitemap** after the retries, and the Telegram alert arrived naming the workflow, that node and the connection error. I then restored the real URL and the daily schedule. n8n only triggers an error workflow for automatic runs, not for runs started with the Execute button, so this test had to run on the schedule.

**Other checks.** The never-post-twice rule was confirmed by running the workflow repeatedly: each run chose a different article because earlier URLs were logged. Each sample post was verified by hand against its source page.

## Known limitations

- **Live Facebook publishing is untested.** Creating a test Page failed repeatedly with a generic Facebook error, so the **Publish to Facebook** node has never run against a real Page. It is configured to POST `message` and `link` to the Page feed (`/{page-id}/feed`) using a Page access token stored in an n8n Facebook Graph API credential. To test it: create a Page, add the Page token to the credential, set `fb_page_id` in Config, set `approval_mode` to `false`, and run. The Graph API version in the URL (`v21.0`) may need updating.
- **Approval is manual.** The reviewer receives the draft on Telegram, but there is no approve button that triggers publishing.
- **The model reviewer is not deterministic.** Across runs it sometimes flags harmless phrases and can miss others. The rule checks are the reliable layer; the reviewer adds a second opinion.
- **Sensitive topics need a human.** The rules check wording, not topic risk. A stem cell post passed every check even though its source is a cautionary guide and the post dropped that caution.
- **Banned words are blunt.** The list blocks words such as "best" even when the source uses them. This is intentional for a medical brand, but it can reject acceptable posts.
- **Rate limits and overload.** The free Gemini tier can return 429 or 503 errors. Retries help, but a run can still fail and alert.
- **Plain-text scraping.** Pages with heavy scripts or unusual markup can yield noisy text; the workflow rejects posts when too little usable text is found.
- **No variety control.** Articles are picked newest-first with no balancing across categories.
- **Local alert links.** The execution link in the failure alert points to a local n8n address, so it only opens on the machine running n8n.

## Roadmap

- Test live publishing on a Facebook test Page, and add a review step that publishes on approval.
- Force approval mode automatically for a sensitive-topic list (stem cell, cancer, transplant and similar).
- Add an `issues` column to the log so rejection reasons are stored with the run.
- Variety rules that rotate content types and categories across the week.
- Image handling, cross-posting to Instagram or LinkedIn, a dashboard of scheduled and published posts, and engagement read-back stored next to each post.

## Background

This project started as a take-home assessment for an AI automation role, where the task was to build a daily social media content workflow from a medical tourism company's public pages. It uses only publicly available pages, respects the site's `robots.txt`, and never posts to any of the company's own pages. It is an independent project and is not affiliated with or endorsed by that company.

The guardrail ideas from this workflow were also reused in a separate free agent skill, Source-Checked Post Drafter, published on the Agensi marketplace.

## Repository contents

| File | Purpose |
|---|---|
| `PlacidWay Daily Facebook Post (Assessment).json` | The main workflow |
| `PlacidWay Error Alert.json` | The error-alert workflow (Error Trigger to Telegram message) |
| `workflow-canvas.png` | The main workflow on the n8n canvas |
| `Data-table.png` | The run log and never-post-twice table |
| `guardrail-rejection.png.webp` | Telegram alert for the forced bad draft |
| `failure-alert.png.webp` | Telegram alert for a failed scheduled run |
| `README.md` | This document |

## Author

Olalekan Adeola, AI & Automation Engineer.
GitHub: github.com/Deoh645 | LinkedIn: linkedin.com/in/olalekan-adeola
