# Zachary Hong

**Software engineer in Singapore.** I build the plumbing — ingestion, dedupe, ranking, alerting — and the small tools I kept wishing existed.

**Open to software engineering internships and new-grad roles.** · [zac.hong01@gmail.com](mailto:zac.hong01@gmail.com)

## Selected work

### [hireme](https://github.com/ZacharyHRQ/hiremepls) — internship radar

Watches **400 company career pages** across **17 applicant-tracking platforms** (Greenhouse, Lever, Ashby, Workday, SmartRecruiters…) and pushes a Telegram alert the moment a relevant role opens.

**→ [Live board](https://zacharyhrq.github.io/hiremepls/)** — filter by role, company, region, freshness and score, with filter state encoded in the URL.

`TypeScript` · `GitHub Actions` · `zero runtime dependencies` · `12 test files`

Runs unattended every 15 minutes with no server and no database: snapshots are committed back to the repo. A broken source is isolated and skipped rather than failing the run, and health alerts only fire after three consecutive failures.

### [lex-agent](https://github.com/ZacharyHRQ/lex-agent) — legal research

Parallel browser agents drive **24 Asia-Pacific court portals** that have no API. Results are normalized, deduplicated across jurisdictions and ranked into a precedent memo, with per-source status streamed to the UI while the agents work.

`Next.js 16` · `Prisma + Postgres` · `TinyFish agents` · `OpenAI`

### [-C](https://github.com/ZacharyHRQ/-C) — Chrome extension

`⌘⇧C` copies the current tab's URL; `⌘⇧M` copies it as a Markdown link. No popup, no options page — a confirmation pill and nothing else. Manifest V3, Chrome 116+, using the `offscreen` API to write the clipboard.

`TypeScript` · `Chrome MV3`

## Also shipped

[stars-checker](https://github.com/ZacharyHRQ/stars-checker) — NTU STARS vacancy monitor with a Docker Compose setup. [spygame](https://github.com/ZacharyHRQ/spygame) — DM-only Telegram ledger bot on aiogram 3 and SQLite.

## Stack

TypeScript and Python day to day. Next.js, Node, Postgres/Prisma, Docker and GitHub Actions around them. Go, and enough Rust to be dangerous.

📫 [zac.hong01@gmail.com](mailto:zac.hong01@gmail.com) · [Telegram](https://t.me/intelluman) · [X](https://twitter.com/Crypt0N0mad)
