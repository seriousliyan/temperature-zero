# PRD — Temperature Zero

> **Brand:** Temperature Zero. The name references the LLM generation parameter `temperature=0`, which produces deterministic, non-creative output — a fitting stance for a site whose job is to surface verified facts and ranked picks rather than invented ones.
> **Repo:** `temperature-zero`.
> Status: v0 draft from brainstorm, 2026-04-17 (updated 2026-04-18). Lives alongside `Design.md`, `Architect.md`, `Agents.md`.

---

## 1. Problem & Vision

**Problem.** The AI landscape ships a credible new tool, model, or agent every day. Today someone who wants the *best* option for a concrete job (e.g. "top 5 TTS providers", "best coding assistant right now") has to piece it together from scattered Twitter threads, HN comments, subreddit posts, and marketing pages. Meanwhile breaking releases (a new frontier model, a major API price cut) take hours to reach most users because no single source combines *discovery* with *breaking news*.

**Vision.** A single English-language destination that answers two questions faster than any alternative:

1. **"What's the best AI for \<use case\>?"** → ranked Top-5 list with one-click try links, refreshed automatically from usage signals.
2. **"What just happened in AI?"** → a breaking-news stream (minutes-fresh for urgent items) plus a daily digest, TLDR-style.

The site runs as a **near-autonomous content engine** — crawled, summarized, ranked, and published by agents — with the operator acting as editor-in-chief on a few-hours-per-week cadence.

**Inspiration.** tldr.tech (news surface, voice, brevity); Product Hunt / There's An AI For That (catalog + discovery); Hugging Face trending (signal-driven ranking).

---

## 2. Audience

Two primary personas, served by two surfaces that share one backend. The site is designed so either persona's surface can be promoted to the homepage with a config flag — we will A/B which leads.

### P1 — Builder / Developer
- Ships code, picks APIs and frameworks, hunts for the best model for a given benchmark or budget.
- Cares about: raw capability, price/token, latency, GitHub activity, self-host options, license terms.
- Discovers via: Twitter/X, HN, GitHub trending, Reddit r/LocalLLaMA & r/MachineLearning.

### P2 — Practical Consumer
- Non-technical or semi-technical; wants to *use* AI to get something done (write, draw, automate, voice-over, etc.).
- Cares about: "what should I try first", ease of use, pricing tiers, screenshots, tutorials.
- Discovers via: Google ("best AI for X"), YouTube, TikTok, word-of-mouth.

Explicitly **out of audience for v1**: enterprise buyers (different purchase motion), academic researchers (arXiv/PapersWithCode own that).

---

## 3. Top Jobs-to-be-Done

| # | User | Job | Success signal |
|---|------|-----|----------------|
| J1 | P2 consumer | "Tell me the top 5 AI tools for \<use case\> and let me try the best one now." | Landing → outbound click in < 30s; >= 30% outbound CTR on Top-5 pages. |
| J2 | P1 builder | "Show me which model/framework currently leads on \<signal\> (HF downloads, GitHub stars, benchmark)." | Dev visits category page weekly; bookmarks or subscribes. |
| J3 | Both | "What just shipped in AI that I should care about *today*?" | Daily-active return visits; newsletter open rate > 30%. |
| J4 | Both | "Alert me the moment a major release drops." | Urgent-news subscribers grow week-over-week; click-through on alert email > 20%. |
| J5 | P1 builder | "Compare the top 3 options on price / latency / license side-by-side." | Comparison-page session time; shares. |

---

## 4. Scope — v1 (launch)

### 4.1 Verticals covered at launch
All four vertical clusters get *baseline* coverage (Top-5 list + auto-refreshed news tag):

1. **Voice / TTS + chatbots / general assistants** — ElevenLabs, OpenAI TTS, Kokoro, Play.ht • ChatGPT, Claude, Gemini, DeepSeek, Grok.
2. **Coding assistants & dev frameworks** — Cursor, Claude Code, Copilot, Windsurf, Cline • LangChain, LlamaIndex, agent SDKs.
3. **Image / video generation** — Midjourney, Flux, Sora, Veo, Runway, Kling.
4. **Agents & productivity apps** — Manus, Devin, n8n, Notion AI, Granola.

**Flagship vertical (recommended).** Pick *one* of the four to go deep on at launch — full Top-5 with rich cards, comparison table, benchmark data, weekly deep-dive article. The other three ship with auto-generated lists and stubs that we deepen over the first month.

> **Decision needed:** which vertical is the flagship? Recommendation: **Coding assistants & dev frameworks**, because (a) the builder audience is easier to activate on HN/Twitter/Reddit at launch, (b) signals are cleanest (GitHub stars, npm/pypi downloads), (c) you can validate the ranking engine against a community that will *loudly* tell you if the Top-5 is wrong.

### 4.2 Content surfaces
- **Catalog.** ~100 hand-seeded resources at launch, one row per tool/model/framework, each with: name, category, short description, pricing tier, provider, launch date, primary link, affiliate link (nullable), ranking signals.
- **Top-N pages.** One per use-case (e.g. `/best/tts`, `/best/coding-assistant`), machine-generated from ranking engine, human-overridable.
- **News feed.** Chronological stream, tagged by category and urgency tier. Each item: headline, 2–3 sentence LLM summary, source link, tag, timestamp, reading-time.
- **Daily digest.** Generated once a day (US morning), published to site + newsletter.
- **Urgent alerts.** Rare, trusted-source-gated (see §6); delivered via on-site banner, email, and optionally Telegram/Slack webhook.
- **Search.** Full-text across catalog + news, category filters, vertical filters.

### 4.3 Ranking
**Fully automated** composite score per use-case, recomputed daily. Inputs vary by resource type:

| Resource type | Signals |
|---------------|---------|
| Model / API | HF downloads, HF likes, published benchmarks (lmarena, MMLU, etc.), provider pricing, release recency decay |
| End-user app | Traffic estimate (SimilarWeb/Semrush), Product Hunt rank, App Store / Chrome Web Store ratings, social mentions |
| Dev framework | GitHub stars, forks, commit recency, npm/pypi monthly downloads, contributor count |

A `manual_override` field exists on every ranking record but is unused at v1 launch — reserved for when signals clearly mislead.

### 4.4 Ingestion sources (tiered)
Full list in `Agents.md §Sources`. Summary:

- **Tier A — trusted official** (auto-publish allowed): Anthropic, OpenAI, Google DeepMind, Meta AI, Mistral, xAI, DeepSeek blogs; HF model releases; GitHub releases from allowlisted orgs.
- **Tier B — social signal** (must be corroborated before publish): Twitter/X AI lists, HN front page, r/LocalLLaMA, r/MachineLearning.
- **Tier C — aggregators** (cross-check only, never primary): TLDR AI, Ben's Bites, The Rundown, Smol AI news.
- **Tier D — ranking signals** (never news; feeds the catalog scoreboard): GitHub API, HF API, SimilarWeb, Product Hunt.

### 4.5 Publishing gate
**Auto-publish with suspicion flagging.**

- Tier A source → auto-publish to site + urgent alerts (if flagged urgent).
- Tier B source with corroboration from >= 2 Tier A/B sources → auto-publish to news feed (not urgent).
- Tier B uncorroborated OR verifier agent flags (contradictions, unknown entities, extreme claims) → hold in review queue.
- Daily "approve queue" email at 09:00 local time lets operator bulk-approve/reject in one sitting.

### 4.6 Item lifecycle / retention
Every news and queue item moves through a simple lifecycle: `pending_review` → `published` → `archived` → (deleted).

- **Pending review > 48h without operator action** → auto-move to `archived` (never appears on the site).
- **Published items** stay visible indefinitely on the news feed; search remains available by date.
- **Archived items > 30 days old with no traffic** → permanently deleted in a monthly cron sweep.
- **Corrections to published items** produce a visible "updated" stamp; the pre-correction version is retained in the archive for audit.

---

## 5. Out of scope (v1)

- User accounts / login (other than newsletter email capture).
- User-submitted reviews or voting.
- Chinese-language version (possible v2; architecture should not block it).
- Enterprise procurement features (RFP helpers, vendor comparisons for security/compliance).
- Video content, podcasts, YouTube embeds at scale.
- Full-text original reviews or tutorials (hybrid weekly deep-dive is *post-launch*, month 2+).
- Mobile app (mobile web is responsive and sufficient).
- Paid tiers, API access, white-label (revisit in §7 after traction).

---

## 6. Success Metrics

### North Star
**Weekly active readers** — unique sessions in a 7-day window, measured on category and news surfaces. Target by end of month 3: **20,000 WAU**.

### Supporting KPIs

| Tier | Metric | 90-day target |
|------|--------|---------------|
| Top of funnel | Organic search sessions / wk | 10,000+ |
| Engagement | Avg pages/session | >= 1.8 |
| Activation | Outbound click-through on Top-5 pages | >= 25% |
| Retention | Newsletter subscribers | 3,000 |
| Retention | Newsletter open rate | >= 35% |
| Retention | Urgent-alert opt-ins | 500 |
| Quality | Hallucination rate (sampled audit) | <= 2% of published items |
| Quality | Time-to-publish for Tier-A breaking news | < 15 min median |
| Ops | Review queue cleared daily | 100% cleared within 24h |

### Quality guardrails (must-hold)

- Zero fabricated links. Every outbound link must resolve to its cited source.
- No silent edits to published claims; edits produce a visible "updated" stamp.
- Rankings are reproducible — each Top-N page shows "ranked on \<date\> using \<signals\>".

---

## 7. Business model

**Launch posture:** no monetization and no sponsorship scaffolding. Optimize for credibility and traffic. Do *not* compromise ranking to favor any resource.

**Built-in from day one** (because they'd be painful to retrofit, and they cost nothing):
- Newsletter subscription funnel, sent via **Resend** with our own templating — gives us full control of layout, deliverability tuning, and data, at much lower cost than hosted platforms. Tradeoff: we own the unsubscribe/bounce/compliance plumbing.
- UTM and click tracking on all outbound links.
- A stable news-item schema that can later accept optional sponsor/affiliate fields *without* a migration.

**Not designed-for at launch:**
- No `sponsor_slot` field in the schema yet. We'll add it only when we decide to sell.
- No affiliate link column on the catalog yet (same reasoning).

**Post-traction (revisited month 3+ at the earliest):**
1. **Newsletter sponsorships** — TLDR-style, clearly labeled, inventoried per issue.
2. **Affiliate links** — only where natural and disclosed; never used as a ranking signal.
3. **Paid alerts / API** — e.g. Telegram / Slack webhook for urgent feed, or a Pro tier that sends category-scoped alerts.

Explicitly declined even post-traction: display ads, paid Top-5 positions, paywalled primary content.

---

## 8. Launch plan (phased)

### Phase 0 — Foundation (weeks 1–2)
- Lock brand/domain.
- Seed catalog: ~100 resources hand-entered across the 4 verticals.
- Stand up Next.js + Postgres + Vercel skeleton; deploy the static catalog page.
- Author 10 hand-written Top-5 pages (quality bar reference for the agents).

### Phase 1 — Ingestion MVP (weeks 3–4)
- Build news ingestion for Tier A sources only (official blogs + HF + allowlisted GitHub orgs).
- Summarizer agent running daily, with auto-publish to news feed.
- Daily digest email via Resend using our own React-Email templates.
- Reader metrics wired (PostHog or Plausible).

### Phase 2 — Ranking engine (weeks 5–6)
- Signal ingestion jobs (GitHub stars, HF downloads, SimilarWeb, Product Hunt).
- Top-N pages auto-render from scored ranks; category URLs stable.
- Catalog search + filter.

### Phase 3 — Breaking-news tier + Tier B sources (weeks 7–8)
- Tier B social ingestion with corroboration gate.
- Urgent-alert path (site banner + email blast).
- Review queue + daily approval email.

### Phase 4 — Launch (week 9)
- HN Show, Twitter/X announcement, Product Hunt launch (irony noted), Reddit posts in r/LocalLLaMA and r/ChatGPT.
- Monitor hallucination rate and queue backlog daily; tune prompts and allowlists.

### Post-launch (month 3+)
- Weekly human-authored deep dive.
- Comparison tables (Top-3 side-by-side).
- Consider Chinese-language version.
- Monetization per §7.

---

## 9. Open questions

- [x] **Brand** — Temperature Zero (confirmed 2026-04-18).
- [ ] **Domain purchase** — candidates: `temperaturezero.com`, `temperaturezero.ai`, `temp0.ai`, `tempzero.ai`, `t0.news`. Check availability and price before committing.
- [x] **Flagship launch vertical** — coding assistants & dev frameworks (confirmed 2026-04-18).
- [x] **Newsletter vendor** — Resend + React-Email templates, no sponsorship features at launch.
- [ ] **Homepage lead** — consumer-first vs dev-first as v1 default; will be flag-configurable either way.
- [ ] **WeChat article** — source reference (https://mp.weixin.qq.com/s/kfaxQI4A80xbWybrhq2zOg) is behind a verification wall; operator to paste contents so Agents.md can fold its recipe in.
- [ ] **Hallucination-rate audit process** — who samples and at what cadence? Probably a weekly self-audit script using a second LLM as judge; needs defining.
- [ ] **Legal / attribution.** Confirm our "fetch + summarize + link back" pattern is within each source's ToS; some sites (Twitter/X in particular) restrict scraping. Architect.md §Ingestion covers fallbacks (RSS, official APIs, Nitter mirrors).

---

## 10. Risks

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| LLM hallucinations published as fact | High | Verifier agent; Tier-gated publish; sampled audits; visible "corrections" log |
| Gamed rankings (a vendor farms stars/downloads) | Medium | Multi-signal composite, recency decay, `manual_override` escape hatch |
| Source ToS violation / cease-and-desist | Medium | Official APIs and RSS preferred; rate limits; respect `robots.txt`; link-out only |
| "Yet another AI directory" positioning | High | Clear dual promise: *ranked* Top-5 + *fast* news. Most directories do neither well. |
| Solo operator burnout | Medium | Bulk-approval email; 48h queue auto-archive; weekly (not daily) deep dives |
| Vercel / Postgres cost spike from cron & LLM calls | Low | Budget alerts; cache summaries; use Haiku for bulk summaries, Claude Sonnet for QA only |
| Newsletter inbox placement (Gmail Promotions tab) | Medium | Beehiiv deliverability defaults; clean list; branded sending domain |
