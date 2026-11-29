# Radius

**Only the news inside your company's radius.**

Radius turns 1,000+ daily news items into the few that touch a company's own suppliers, customers, lenders, markets and regulators. Each one comes with a short exposure chain: what happened, what it means for the company, roughly how much, and who on the team should check it.

This repository holds a clickable prototype built for a product management case study.

## What's in the prototype

- **Setup:** find your company, build an exposure profile from public filings, confirm the exposure map, and choose delivery settings.
- **Today:** a swipeable morning brief with one card per story.
- **Desk:** an intelligence desk with watch lists, a 7-day trend chart, matched and dropped stories.
- **Weekly note:** a Sunday summary, sent even on quiet weeks.
- **Check a headline:** paste any news to see whether it touches the company.
- **Guide:** a reviewer panel with persona notes, the pipeline, and demo controls.

## Notes

- This is a prototype with sample data. All people and companies are fictional; only the flat steel safeguard duty is a real event.
- Rupee figures are rough sizing from sample numbers.
- "Check a headline" uses keyword matching in this prototype. In the product, a GPT model writes the exposure chain from the retrieved articles, and a second check removes claims it cannot trace to a source.

## Running it

It is a single static file. Open `index.html` in a browser, or deploy the folder to any static host (Vercel, Netlify, GitHub Pages).
