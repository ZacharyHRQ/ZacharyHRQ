# Zachary Hong

Software engineer in Singapore. I build systems that fetch, filter, rank and alert, mostly in TypeScript and Python.

**Open to software engineering internships and new-grad roles.** [zac.hong01@gmail.com](mailto:zac.hong01@gmail.com)

## Selected work

### hireme

An internship radar. It watches 400 company career pages across 17 applicant-tracking platforms (Greenhouse, Lever, Ashby, Workday, SmartRecruiters) and sends a Telegram alert when a relevant role opens.

The [live board](https://zacharyhrq.github.io/hiremepls/) filters by role, company, region, freshness and score, and keeps the filter state in the URL so a search can be bookmarked. The [code](https://github.com/ZacharyHRQ/hiremepls) shows how it runs every 15 minutes on GitHub Actions with no server and no database, committing its snapshots back to the repo. A source that breaks gets skipped instead of failing the run, and a health alert fires only after three consecutive failures.

TypeScript, GitHub Actions, no runtime dependencies, 12 test files.

### lex-agent

Parallel browser agents drive 24 Asia-Pacific court portals that have no API. The results are normalized, deduplicated and ranked into a precedent memo, and per-source status streams to the UI while the agents work.

Next.js 16, Prisma, Postgres, TinyFish, OpenAI.

### -C

A Chrome extension. Cmd+Shift+C copies the current tab's URL, and Cmd+Shift+M copies it as a Markdown link. There is no popup and no options page. A small confirmation pill appears after a successful copy. Manifest V3, Chrome 116+, using the offscreen API for clipboard writes.

TypeScript, Chrome MV3.

## Also shipped

stars-checker monitors NTU STARS course indexes for open slots, with a Docker Compose setup. spygame is a DM-only Telegram ledger bot built on aiogram 3 and SQLite.

## Stack

TypeScript and Python most days, with Next.js, Node, Postgres and Docker around them. I also write some Go, and I am learning Rust.

[zac.hong01@gmail.com](mailto:zac.hong01@gmail.com) | [Telegram](https://t.me/intelluman) | [X](https://twitter.com/Crypt0N0mad)
