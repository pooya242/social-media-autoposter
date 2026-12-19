# Social Media Auto-poster

Telegram bot that rewrites news items with an LLM, hosts media, and schedules posts to social channels through Buffer.

## Features
- LLM-based rewriting and schedule parsing (Persian aware)
- Image hosting (ImgBB / Publitio) with cleanup
- Buffer publishing and post-history store

## Tech stack
Python, python-telegram-bot, Buffer API

## Setup
```bash
pip install -r requirements.txt   # if present
cp .env.example .env              # then fill in your own values
```

> All credentials, user data and session files are intentionally excluded. Configure everything through environment variables.
