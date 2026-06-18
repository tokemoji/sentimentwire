# SentimentWire — Project Documentation

> Premium financial/intel signal feed. "Market mood, explained."

**Audience.** AI agents (OpenClaw, Codex, Claude) producing news posters, ticker content, and site updates for the SentimentWire brand. NOT a marketing document.

---

## 1. Brief

### 1.1 What it is
Signal/intel feed that turns noisy global news into categorized market-relevant signals. Tagline: **"Market mood, explained."**

### 1.2 Architecture decision
**Separate from Tokemoji** (different DB project, blast radius, scaling, RLS isolation).
- Tokemoji → exposes read-only cached endpoints for SentimentWire widgets (CORS allow sentimentwire.com, cache headers)
- SentimentWire has its own Supabase project
- Cross-brand widgets but clean separation

### 1.3 Visual identity (strict — never deviate)

**Colors (mandatory):**
- Background: `#0b0d12` (near-black with cool tint)
- **Accent: `#00cc66` (saturated GREEN — always green, never cyan/teal)**
- Text primary: `#ffffff`
- Text muted: `#9aa3b2`
- ❌ NEVER use cyan as the accent
- ❌ NEVER use orange or red as the accent

**Logo:** green heartbeat/ECG line + "SENTIMENTWIRE" uppercase bold white, wide tracking.
**Tagline:** "Market mood, explained" in small gray, lowercase.

**Categories (for pill tags):**
GEOPOLITICS · CRYPTO · TECH · AI · MARKETS · POLITICS · CULTURE

---

## 2. Required elements on every news poster

Every SentimentWire news graphic MUST include:

1. **LIVE indicator** (top-right, small, pulsing green)
2. **Category pill tag** (top-left, one of the 7 categories above)
3. **Heartbeat/ECG line watermark** (bottom, subtle, accent green)
4. **Headline** (3–6 words, white, bold, sans-serif)
5. **Source attribution** (bottom-right, e.g. "via Reuters", gray)

If any of these is missing, the graphic is OFF-BRAND. Regenerate.

---

## 3. Templates (Nano Banana)

For full prompt templates + worked examples, see `nano-banana-workflows/templates/sentimentwire/` in the central workflows repo.

**Format templates:**
1. `breaking-news.png` — main 16:9 format (web hero, OG image)
2. `vertical-feed.png` — 9:16 for X/TG mobile
3. `square-card.png` — 1:1 for IG feed
4. `live-banner.png` — wide for site hero

Each template enforces:
- Background `#0b0d12`
- Green accent only (`#00cc66`)
- White text, gray muted
- LIVE indicator + category pill
- Heartbeat/ECG watermark

---

## 4. Content pipeline

### 4.1 Scout (idea source)
- Tavily web search (Polish + English sources)
- Categories filter (focus on news that fits one of the 7 categories)
- Priority: market-moving events, not noise

### 4.2 Editor (poster generation)
- Take Scout candidate
- Categorize (pick 1 of 7)
- Write headline (3–6 words, strong, factual)
- Pick source attribution
- Generate poster via Nano Banana using template
- Schedule to push live (cron)

### 4.3 Distribution
- Site hero (auto-rotate top 5)
- X (Twitter) auto-post
- Telegram channel auto-post
- IG manual post (later)

---

## 5. Tech stack

**Frontend (site):** Next.js (`sentimentwire-site/`)
- Brand colors in `globals.css`
- Logo in `public/`
- `NANO_BANANA.md` has the full prompt library per template

**Backend:**
- Supabase (separate project from Tokemoji)
- Schema: `signals` table with `category`, `headline`, `source`, `poster_url`, `created_at`, `expires_at`

**API exposure for Tokemoji widgets:**
- `GET /api/signals?category=CRYPTO&limit=5`
- Cache-Control: `public, max-age=300, s-maxage=300`
- CORS: `Access-Control-Allow-Origin: https://tokemoji.com`

---

## 6. Existing assets

In workspace:
- `sentimentwire-repo/` — backend code (no remote yet, just local)
- `sentimentwire-site/` — Next.js frontend (local only)
- `sentimentwire-assets/` — logo references + variants (`logo-v1.png` to `logo-v4.png`)
- `sentimentwire-site/NANO_BANANA.md` — **complete prompt library per template** (15KB, the canonical source)

The local repos were never pushed to GitHub — that's being fixed now (this repo created).

---

## 7. Open items

| Item | Status | Action |
|---|---|---|
| Backend deploy (Supabase) | not started | Create project, schema, RLS |
| Site deploy (Vercel) | not started | Push this repo, link domain |
| Cron for auto-posting | not started | Same pattern as Tokemoji Scout+Editor |
| Telegram channel | not started | Create, configure webhook |
| X (Twitter) auto-post | not started | API keys, rate-limit handling |
| IG manual post | not started | Schedule + queue |

---

## 8. Related

- `nano-banana-workflows` — full image generation rules (§2.2 SentimentWire section)
- `tokemoji` repo (separate) — cross-brand widget source
- Memory: `memory/2026-03-12.md` — architecture decision (separate DBs)

## 9. Brand spec at-a-glance

| | |
|---|---|
| **Tagline** | Market mood, explained |
| **Colors** | bg `#0b0d12` · accent `#00cc66` · white text · muted `#9aa3b2` |
| **Logo** | green heartbeat + "SENTIMENTWIRE" wide tracking |
| **Categories** | GEOPOLITICS · CRYPTO · TECH · AI · MARKETS · POLITICS · CULTURE |
| **Required** | LIVE indicator + category pill + heartbeat watermark + source |
| **Tone** | Premium intel, factual, fast |