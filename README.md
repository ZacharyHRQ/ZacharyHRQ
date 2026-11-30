# Zachary Hong

I build small, self-hosted tools that finish the job. Singapore.

Most of what I ship starts as a personal annoyance, gets scoped down hard, and ends up as something you can run in about a minute. Everything below links to something you can open and read, not an adjective.

## Flagship — [hireme](https://github.com/ZacharyHRQ/hiremepls)

A zero-cost pipeline that watches **400 company career pages** across **17 applicant-tracking systems** and pushes a Telegram alert the moment a relevant internship opens.

**[Browse the live board →](https://zacharyhrq.github.io/hiremepls/)** — the current snapshot, deployed to GitHub Pages.

- **One interface, many sources.** Fetcher modules for Greenhouse, Lever, Ashby, Workday, SmartRecruiters, Workable, Personio, Recruitee and more — adding a company is one line of config, not a new scraper.
- **Runs itself.** `fetch → filter → dedupe → rank → notify` on a 15-minute GitHub Actions cron. No server, no database, no hosting bill: state lives in version-controlled JSON and the workflow commits its own snapshots back.
- **Care where it counts.** Per-source failure isolation, flap-tolerant health alerts (three consecutive failures before it cries wolf), and a dry-run fallback when credentials are missing.
- **Zero runtime dependencies.** Strict TypeScript run straight through `tsx`, 12 test files, and a dependency-free dashboard whose filter state is encoded in the URL so a search can be bookmarked.

## Also shipped

| Project | What it is | The part I'd want you to read |
| :-- | :-- | :-- |
| **[-C](https://github.com/ZacharyHRQ/-C)** | Chrome extension for copying the current tab | `⌘⇧C` copies the URL, `⌘⇧M` copies it as `[title](url)`. No popup, no options page — just a confirmation pill. The README documents the tradeoffs against the extension it reimplements. |
| **[stars-checker](https://github.com/ZacharyHRQ/stars-checker)** | NTU STARS vacancy monitor | Polls course indexes for open slots and alerts when one frees up. Docker Compose one-liner, credentials via `.env`. |
| **[spygame](https://github.com/ZacharyHRQ/spygame)** | Spy Edition Telegram bot | DM-only ledger and scoring engine — role state machine, private balances, CSV audit export. Python, aiogram 3, SQLite. |

## Right now

- **[lex-agent](https://github.com/ZacharyHRQ/lex-agent)** — a legal research agent. Early, and its README still says `create-next-app`; fixing that is on the list.
- Learning **Rust**, and reading more agent infrastructure than is strictly healthy.

**Stack:** TypeScript and Python day to day; Next.js and Node for the web side; Go and Solidity from an earlier detour through smart contracts and zk.

📫 [zac.hong01@gmail.com](mailto:zac.hong01@gmail.com) · [Telegram](https://t.me/intelluman) · [X](https://twitter.com/Crypt0N0mad)
