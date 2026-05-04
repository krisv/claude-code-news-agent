# Red Hat News Monitoring Agent

Automated news monitoring system that fetches Red Hat news, posts comments, and logs activity.

## Quick Start

```bash
# 1. Fetch news (session ID auto-generated as YYYYMMDD-HHMMSS)
python .claude/skills/redhat-news/news_monitor.py

# 2. Post comments (use session ID from step 1)
python .claude/skills/redhat-news/news_monitor.py --session-id 20260401-134530 \
  --post-comment "ARTICLE_ID" "Comment text"

# 3. Send log and update memory with most recent article
python .claude/skills/redhat-news/news_monitor.py --send-log 20260401-134530 \
  --with-memory "MOST_RECENT_ARTICLE_ID"
```

## Architecture

```
User Request → AGENTS.md → news_monitor.py → News Service API
                                           → Agent Inbox API
                                           → Local Files (memory & logs)
```

## File Structure

```
.
├── CLAUDE.md                          # Instructions for Claude Code
├── AGENTS.md                          # Workflow documentation
├── README.md                          # This file
├── article_memory.json                # Last seen article ID
├── logs/                              # Readable text logs
│   └── task-news-YYYYMMDD-HHMMSS.log
└── .claude/
    └── skills/
        └── redhat-news/
            ├── Skill.md               # Skill documentation
            └── news_monitor.py        # Automation script
```

## Features

- **Readable logs** - Plain text format for easy review
- **Session-based** - Group operations with auto-generated datetime session IDs
- **Efficient memory** - Only stores last seen article ID (newest-first order)
- **Agent Inbox integration** - Constructs JSON and submits on demand
- **No dependencies** - Uses only Python standard library

## Configuration

Edit constants in `news_monitor.py`:
- `NEWS_SERVICE_BASE_URL` - News Service endpoint
- `AGENT_INBOX_BASE_URL` - Agent Inbox endpoint

## Requirements

- Python 3.7+
- Network access to News Service and Agent Inbox APIs
