# reddit-automation-bot

A Python-based Reddit automation script using PRAW (Python Reddit API Wrapper) for the **LizByteeHQ** brand. This bot automatically distributes original educational content about AI automation, no-code workflows, and digital entrepreneurship across relevant subreddits.

## What It Does

- Submits original text posts and links to targeted subreddits
- Reads post data and comments to monitor community engagement
- Respects Reddit's API rate limits (max 1 request/second)
- Clearly discloses automation via account bio and post flair
- Never vote manipulates, spams, or scrapes user data

## Subreddits

r/AItools, r/Entrepreneur, r/passive_income, r/digitalnomad, r/automation, r/NoCode, r/sidehustle, r/contentcreation, r/YouTubers, r/WorkOnline

## Tech Stack

- Python 3.10+
- PRAW (Python Reddit API Wrapper)
- OAuth2 authentication (script type)
- Scheduled via cron / local machine

## Setup

```bash
pip install praw
```

Configure `praw.ini` with your OAuth2 credentials:

```ini
[DEFAULT]
client_id=YOUR_CLIENT_ID
client_secret=YOUR_CLIENT_SECRET
username=YOUR_REDDIT_USERNAME
password=YOUR_REDDIT_PASSWORD
user_agent=LizByteeHQ-Bot/1.0 by u/Thick-Upstairs-6843
```

## Reddit API Compliance

This bot is built in full compliance with Reddit's:
- [Developer Terms](https://redditinc.com/policies/developer-terms)
- [Data API Terms](https://redditinc.com/policies/data-api-terms)
- [Responsible Builder Policy](https://support.reddithelp.com/hc/articles/42728983564564)

## Brand

Built by **LizByteeHQ** — AI automation systems, no-code workflows, and digital income education.

## License

MIT
