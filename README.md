# NCR Noida News Bot

Automated local news fetcher, AI rewriter, and WordPress draft publisher for **Times of NCR** covering New Greater Noida, Old Noida, Alpha Noida, Naweda, and nearby Noida NCR regions.

## Features

- Fetches local news from RSS feeds and official sources (New Noida, Greater Noida, Alpha Noida, Noida, NCR, Naweda).
- Filters relevant news using location keywords.
- Rewrites articles in simple Hindi/English mix using Gemini AI (without copying original content).
- Automatically adds source attribution and original link.
- Generates Meta Description & Keywords for SEO.
- Creates WordPress drafts with custom NewsArticle schema ready.
- Runs automatically 3 times a day via GitHub Actions (6:00 AM, 12:00 PM, 5:30 PM IST).

## Tech Stack

- Python 3.11
- feedparser, BeautifulSoup, trafilatura
- OpenAI SDK (Gemini API compatible)
- WordPress REST API
- GitHub Actions (Cron Schedule)

## Repository Structure

```text
ncr-noida-bot/
├── .github/
│   └── workflows/
│       └── Noida-news.yml
├── feeds.txt
├── requirements.txt
├── rewrite_feed.py
└── README.md
