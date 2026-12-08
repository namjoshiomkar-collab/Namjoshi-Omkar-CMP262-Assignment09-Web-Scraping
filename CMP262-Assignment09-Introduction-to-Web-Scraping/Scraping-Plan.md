# Assignment 9 — Website Data-Collection Plan

Name: Omkar Namjoshi
Date: 11/24/26

## 1. Website and scope
- Website name: Wikipedia
- Main URL: https://www.wikipedia.org/
- Exact data-page URL: https://en.wikipedia.org/wiki/Main_Page
- Why this dataset interests me: Wikipedia's main page offers many diverse and well structured factual summaries and such.
- Small collection scope (how many pages/records): 15 - 50 structured records
- Confirm that the pages are public and contain no personal data: They are public

## 2. Five analysis questions
For each question, name the fields you would need.
1. Question / fields: Which featured topics or items appear most frequently across snapshots or sections? — Fields: section_name, item_title, article_url, snapshot_date.
2. Question / fields: How do article word or byte lengths compare across selected topics? — Fields: item_title, article_url, byte_length (or word_count), section_name.
3. Question / fields:Which articles reference specific years or dates in their lead summary or table? — Fields: item_title, year_mentioned, summary_text.
4. Question / fields: Do items in one section have longer summaries on average than items in another section? — Fields: section_name, item_title, summary_length.
5. Question / fields: Which linked articles share the same category or topic tag? — Fields: item_title, article_url, primary_category.

## 3. Data fields
| Field | Example value | Intended type | Possible cleaning |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

## 4. HTML extraction plan
- How I inspected the page (View Source or Inspect): Browser Inspect
- Short HTML excerpt from the data area (remove any private information):
```html
<!-- Paste a small excerpt here. -->

```
- Repeated element containing one record: Each <li> item inside a featured section container (such as #mp-itn or #mp-otd).
- Tags/classes/IDs or table identifier: Section container IDs (such as mp-itn for In the news or mp-otd for On this day) and <li> / <a> tags inside them.
- Proposed Beautiful Soup selector and why it matches: soup.select("#mp-itn li") because #mp-itn uniquely targets the In the news box and each <li> corresponds to an individual news item record.
- Is the data in the downloaded HTML, or only visible after JavaScript loads? The core article text and links are present directly in the downloaded HTML returned by the server; JavaScript mainly enhances interactive UI features (like popups, menus, or theme toggles).
- If the HTML does not contain it, what simpler source will I use? The MediaWiki Action API

## 5. Multiple pages
- One page or multiple pages: Multiple pages
- Two actual example URLs, if using multiple pages: https://en.wikipedia.org/wiki/Main_Page https://en.wikipedia.org/wiki/Python_(programming_language)
- Naming/pagination pattern, or why no pattern is needed: No numeric page-number pagination is used on Main_Page; instead, pages follow the /wiki/<Article_Title> path pattern from a curated list of links.
- Planned maximum page count: 10 pages maximum for this practice project
- How I will avoid duplicate records: Track visited URLs in a Python set (seen_urls) and deduplicate records by normalized (article_url, section_name) or item_title before saving.
- Planned output CSV filename: data/wikipedia_records.csv

## 6. Restrictions and responsible collection
- Date checked: 11/24/26
- Exact robots.txt URL: https://en.wikipedia.org/robots.txt
- Relevant user-agent group and Allow/Disallow directives: Under User-agent: *, /wiki/ is generally accessible while /w/, /api/, /wiki/Special:, and various administrative/process pages are disallowed (with narrow exceptions for specific endpoints like load.php or mobile/REST paths).
- Paths affected by those rules: Public encyclopedia articles
- Terms or scraping-policy URL and relevant guidance: https://foundation.wikimedia.org/wiki/Policy:Wikimedia_Foundation_User-Agent_Policy
- My decision (proceed with a small permitted plan / choose another source / seek permission): Proceed with a small permitted plan using a descriptive User-Agent header, strictly on public /wiki/ pages
- Planned pause between requests and stopping conditions: Pause 1.5–2 seconds between requests
- What I will do if the server returns an error or blocks access: Stop the script immediately, log the HTTP status code/response, avoid retrying aggressively in a loop, and either back off/adjust headers if appropriate or switch to a static saved HTML sample / official API.

If robots.txt is absent or no applicable restrictions are listed, state exactly what you observed. That alone does not establish permission. Do not invent rules or bypass blocks.

## 7. Next steps
Explain how you would collect, clean, and analyze the data later. You do not need to run a live scraper for this assignment.
