# release-checklist-bot

Slack bot that enforces pre-release checklists for engineering teams.

## Overview

`release-checklist-bot` listens for release-related activity in Slack and enforces a configurable checklist before a release can be approved. The SDM or delivery lead must confirm all items before the bot grants a green light.

Built after too many releases going out without proper sign-off on UAT, rollback plans, or client notifications.

## Features

- ✅ Configurable checklist per product or release type
- 🔒 Blocks merge-to-main confirmation until all items are checked
- 📣 Posts checklist to designated Slack channel automatically
- 👤 Assigns checklist items to specific team members
- 📋 Logs all release approvals with timestamp and approver name

## Tech Stack

- **Language:** JavaScript (Node.js)
- **Framework:** Slack Bolt SDK
- **Storage:** JSON file (or swap for SQLite)
- **Hosting:** Any Node-compatible host (Railway, Render, etc.)

## Getting Started

```bash
git clone https://github.com/penagomezluis0-sudo/release-checklist-bot.git
cd release-checklist-bot
npm install
```

Create a `.env` file:

```
SLACK_BOT_TOKEN=xoxb-your-token
SLACK_SIGNING_SECRET=your-signing-secret
SLACK_CHANNEL_ID=C0XXXXXXXX
```

Run locally:

```bash
npm start
```

## Checklist Configuration

Edit `checklists/default.json` to define your release gates:

```json
[
  "UAT sign-off received from client",
  "Rollback plan documented and reviewed",
  "Release notes sent to stakeholders",
  "Smoke test passed in staging",
  "On-call engineer confirmed for release window",
  "SDM final approval"
]
```

## How It Works

1. Engineer types `/release start` in Slack
2. Bot posts the checklist as an interactive message
3. Each item is checked off by the responsible person
4. Once all items are complete, bot posts ✅ Release Approved and logs the event

## Roadmap

- [ ] Jira ticket auto-linking per release
- [ ] PagerDuty integration for on-call confirmation
- [ ] Multi-environment support (staging / prod)

## License

MIT
