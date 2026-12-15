# AI Lead Finder (n8n + Gemini with Google Search)

Type a niche and a city, for example *"dental clinics, Cebu City"*. The workflow finds real businesses on the web, reads each website, scores how much they need your offer, and writes a personalized cold-email opener for each one, all in a Google Sheet ready for outreach.

```mermaid
flowchart LR
  A[Form: niche, city,<br/>how many, your offer] --> B[Gemini + Google Search<br/>grounding]
  B --> C[One item per business<br/>dedupe, skip directories]
  C --> D[Read their website<br/>3 at a time]
  D --> E[Extract text + contact emails]
  E --> F[Gemini: fit score 1-10<br/>+ personalized intro]
  F --> G[Google Sheets: Leads<br/>status 'To review']
```

## Why it's different from a scraper
- **Real search results**: Gemini's Google Search grounding finds currently operating businesses, so there are no made-up companies, and directory links (Yelp, Facebook, Maps) are filtered out.
- **Personalized, not templated**: each intro mentions a real detail from the business's own website and connects it to your offer.
- **Fit scoring**: sort by `fit_score` and contact the best 20% first.
- **Human in the loop**: leads are saved as `To review`. Nothing is emailed automatically.

## Output columns
`found_at, niche, city, name, website, emails, phone, address, fit_score, observations, subject, intro, status`

## Setup
1. n8n: **Import from file** → `workflow.json`.
2. Both Gemini nodes: Header Auth credential, `x-goog-api-key` = your [Gemini API key](https://aistudio.google.com/apikey).
3. **Save leads**: Google Sheets credential + sheet URL, tab `Leads` with the columns above.
4. Activate and open the form's Production URL.

## Responsible use
It only reads public homepages, slowly (3 requests every 1.5 seconds). Follow anti-spam rules (CAN-SPAM, GDPR, the Philippine Data Privacy Act) when you contact leads: identify yourself, keep it relevant, and honor opt-outs.

## Tech
n8n · Gemini API with Google Search grounding · HTTP Request · Google Sheets · JavaScript

---
Built by Glendell Dia, AI automation & web specialist. [Hire me / contact](https://github.com/PL0e)
