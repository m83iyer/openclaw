# Reddit Post — OpenClaw Showcase

---

## Suggested Subreddits (post to all, stagger by 2-3 days)

1. **r/selfhosted** — primary target, highest fit
2. **r/LocalLLaMA** — model routing angle
3. **r/ChatGPT** — broad reach, personal automation angle
4. **r/Python** — zero-auth scripts angle
5. **r/automation** — pipeline + WhatsApp angle
6. **r/MachineLearning** — architecture/design decisions angle

---

## Post Title Options (pick one per subreddit)

- `I built a self-hosted AI agent on a Mac Mini that runs 8 pipelines and delivers everything to WhatsApp. Here's exactly how it works.`
- `How I replaced 5 daily dashboards with WhatsApp messages — built on a Mac Mini with Python scripts and 4-tier LLM routing (~$20/month)`
- `Zero-auth web scraping for AI agents: Reddit, HN, LinkedIn jobs, and YouTube transcripts — all without API keys`
- `I built my own "FRIDAY" on a Mac Mini. Full architecture + code walkthrough inside.`

---

## Post Body

---

**Title:** I built a self-hosted AI agent on a Mac Mini that runs 8 pipelines and delivers everything to WhatsApp. Here's the full architecture.

---

I've been running this thing daily for about 6 weeks now. Every morning I wake up to a WhatsApp message with top headlines, a scored job listing, Reddit digest, and a report from a nightly self-healing script that fixed whatever broke at 3 AM. No dashboards. No apps to open. Everything arrives.

Here's what it does, how it's built, and why I made the decisions I did.

---

**What OpenClaw does (tl;dr)**

8 automated pipelines running daily on a Mac Mini:

- 07:00 AM → News brief from 6 RSS feeds (BBC, Al Jazeera, Guardian, DW)
- 08:00 AM → LinkedIn job scan — scored by relevance, no login required
- 10:00 AM → Reddit digest — 5 rotating topic buckets, no API key
- 02:00 PM → HN Signal — top stories filtered by my interests
- 08:00 PM → Daily expense status from my Google Sheet
- 09:07 PM → Brain check-in (more on the Brain below)
- 03:17 AM → Nightly healer — auto-repairs common failure patterns
- 06:30 AM → Morning brief summarising what the healer fixed

All delivered to WhatsApp. ~$15–30/month in API costs.

---

**The architecture in one sentence:**

```
Cron fires → Python script (cheap fetch) → LLM (smart summary) → WhatsApp
```

Scripts handle deterministic work (HTTP, parsing, deduplication). The AI only touches the reasoning step. This keeps costs predictable and failure modes obvious.

---

**The thing most people get wrong: AI memory**

Running an AI agent long-term, you quickly hit the context window problem. The agent forgets everything between sessions.

My solution: externalise all state to a Google Sheet I call **the Brain**. 7 tabs — Daily_Log, Projects, Tasks, Comments, Memory, Job_Status, Archive. The agent reads and writes it via a Python CLI.

```bash
brain.py write daily_log --type note --content "Lease renewal April 30" --tags "admin"
brain.py read tasks --status pending
brain.py read comments --status pending  # I write these from my phone
```

From my phone, I add a comment in the Sheet. At the 9 PM check-in, the agent picks it up and replies. Two-way communication without any custom app.

When Sheet writes fail (API blip, auth expired), writes queue locally. Next run retries. It's been running for 6 weeks with zero lost entries.

---

**Model routing — how I keep it at $20/month**

Without routing, running everything through GPT-5.4 would cost 5–10x more. I use a 4-tier strategy:

| Tier | Model | Used for |
|---|---|---|
| 1 | GPT-5.4 | Reasoning, chat, summaries |
| 1b | Gemini 2.5 Pro | GPT fallback (low tokens) |
| 1.5 | Gemini 2.5 Flash | Digest formatting, email triage |
| 2 | Gemini 2.5 Flash-Lite | Heartbeat, bulk parsing |

An auto-switch script monitors token usage every 15 min. Under 3% remaining → auto-switch to Gemini. Over 35% → recover to GPT. The expensive model only runs when it's needed and available.

---

**The Python scripts — zero-auth web fetching**

Every data source works without paid APIs:

**Reddit** — public JSON endpoint, just need a User-Agent header:
```python
url = f"https://www.reddit.com/r/{subreddit}/hot.json?limit=10"
```

**Hacker News** — Firebase API, completely open:
```python
url = "https://hacker-news.firebaseio.com/v0/topstories.json"
```

**LinkedIn jobs** — the guest API (powers the search page before login):
```python
url = "https://www.linkedin.com/jobs-guest/jobs/api/seeMoreJobPostings/search"
```

**YouTube transcripts** — no yt-dlp, no API key:
YouTube embeds caption track URLs in the page HTML. Parse the page → extract the URL → fetch the XML captions directly.

**News** — I stopped using web search entirely. Web search is slow (60s), expensive, and sometimes hallucinates sources. Direct RSS is 5 seconds, 100% reliable.

---

**The nightly healer — no AI in the fix path**

At 3:17 AM, a Python script runs pattern matching against common failure modes:
- Stale brain snapshot? → run `brain.py snapshot`
- Queued writes? → run `brain.py flush`
- Log bloat? → rotate logs

No AI. Just: pattern detected → run whitelisted fix → log result.

At 6:30 AM I get a message: "1 fix applied overnight. Everything else clean." Or: "2 issues need your attention: [list]."

An AI healer would hallucinate creative solutions. A pattern-matching healer is boring and actually works.

---

**A few things I learned the hard way**

1. **Write explicit failure rules in your agent instructions.** When a tool fails, the default AI behaviour is to improvise. Improvisation is usually wrong. "If this tool fails, send exactly this message and stop" makes behaviour predictable.

2. **Off-minute cron scheduling is worth it.** I run all jobs at :07, :15, :20, :45 — never :00 or :30. API rate limits spike when millions of cron jobs fire on the hour. Off-minute is quieter and faster.

3. **Delivery is harder than the AI.** Getting a WhatsApp message to reliably arrive at 7 AM every day — even when something upstream failed — took more engineering than the AI pipelines.

4. **Free APIs are more stable than OAuth.** Reddit's public JSON, HN's Firebase, YouTube captions — these serve millions of unauthenticated users and have been stable for years. Less breakage than registered API integrations.

---

**Full walkthrough + all scripts on GitHub:**

👉 [github.com/m83iyer/openclaw](https://github.com/m83iyer/openclaw)

Includes: architecture deep-dive, full script implementations (scrubbed of credentials), model routing config, AGENTS.md pattern, Brain sheet schema, healer pattern library.

Happy to answer questions in the comments — specifically on the Brain design, the zero-auth fetchers, or the model routing logic.

---

## Cross-post variation for r/Python

**Title:** Zero-auth web scraping for AI agents: Reddit, HN, LinkedIn jobs, and YouTube transcripts — all in plain Python

Start with the scripts section, then link to the full architecture post for context. Python communities respond better to "here's the code" than "here's the system".

---

## Cross-post variation for r/LocalLLaMA

**Title:** 4-tier LLM routing on a Mac Mini: how I keep 8 daily pipelines under $20/month

Lead with the model routing section. LocalLLaMA crowd cares about model selection, cost optimisation, and self-hosting. Mention the Gemini Flash-Lite heartbeat and the auto-switch logic.

---

## Notes for posting

- Post natively (not just a link) — Reddit deprioritises bare link posts
- Post the full body above, with the GitHub link at the end
- Best time to post: Tuesday–Thursday, 9–11 AM EST
- Reply to every comment in the first 2 hours — early engagement drives the algorithm
- Don't post to all subreddits the same day — spread over a week

