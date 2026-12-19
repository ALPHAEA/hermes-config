---
name: ai-news-daily-digest
description: Collect same-day AI industry news (funding, launches, policy, major company moves) into a verified Chinese-language digest. Uses TechCrunch listing pages + Bing News 24h snippets + HN Algolia API triangulation. Use for daily/one-off "today's AI news" requests.
---

# AI News Daily Digest

Collect 5-7 verified AI industry news items from the last 24 hours. Complements (does not replace) the protected skills `News Gathering via Browser` and `bing-news-search` — this one carries the verified fallback playbook for when article detail pages are bot-blocked.

## Three-Source Playbook (all verified 2026-12-19)

### 1. TechCrunch AI listing page (browser)

`browser_navigate("https://techcrunch.com/category/artificial-intelligence/")` → snapshot gives headline, author, relative timestamp ("8 hours ago"), category tag.

**CRITICAL: article detail pages are BLOCKED from datacenter IPs.** Both `curl` and `browser_navigate` to `techcrunch.com/YYYY-MM-DD/slug/` return **404**, and `/feed/` RSS returns **403**. Do NOT waste turns retrying article URLs or clicking through — go straight to triangulation (step 2). (Note: the protected `News Gathering via Browser` skill still claims TechCrunch article pages work with curl — that claim is OUTDATED.)

Extract real article URLs from the listing via browser_console:
```js
Array.from(document.querySelectorAll('main h3 a')).map(a=>a.href).join('\n')
```

### 2. Bing News 24h filter (browser) — the summary source

```
https://www.bing.com/news/search?q=<keywords>&qft=interval%3d%2224%22&setlang=en
```

- ❌ **NO `OR` operators** — `q=OpenAI+OR+Anthropic+OR+...` returns "No results found" on JP-localized Bing. Use plain multi-keyword: `q=OpenAI+Anthropic+Nvidia+AI+news`.
- ✅ Add `&setlang=en` to avoid Japanese-locale results dominating.
- Snippets give the 2-3 sentence summaries that TechCrunch detail pages couldn't.

### 3. HN Algolia API (curl, no browser) — launch confirmation + points signal

```bash
curl -s "https://hn.algolia.com/api/v1/search?query=AI&tags=story&numericFilters=created_at_i%3E$(($(date +%s)-86400)),points%3E100" \
  | python3 -c "
import json,sys
for h in json.load(sys.stdin)['hits']:
    print(h['points'],'|',h['title'],'|',h.get('url'),'|',h['created_at'])"
```

Fast, never bot-blocked, returns REAL source URLs (unlike Google News redirects). 100+ point AI stories confirm major launches (official blog posts from Google/Meta/OpenAI) and surface researcher-resignation/safety stories.

## Triangulation Rule

A story is reportable when it appears in ≥2 sources with matching timestamps, OR appears once in a primary source (official blog, HN-linked URL). Snippet-level knowledge must be reported as snippet-level — never present Bing snippets as if the full article was read. Disclose in the report which items were triangulated.

## Output Format (user preference, verified)

Chinese-language digest; source names kept in original English. Per item:
- **Bold Chinese headline** (translated)
- 来源 (source name) | 时间 (relative timestamp)
- 2-3 sentence factual summary based ONLY on what was actually seen
- URL (real URL when available; label Bing-wrapped links as such)
- End with 补充候选 (runner-up items) and a short 遇到的问题/数据来源说明 (methodology + blockers disclosure)

## Pitfalls

- Don't retry TechCrunch article pages or RSS after the first 404/403 — the block is IP-based and won't resolve.
- Don't use Google News from datacenter IPs (redirects to bot-check); the three sources above cover the need.
- Sponsored items on TechCrunch listings ("SPONSORED" label, inside Iframe Advertisement) must be excluded.
- `IN BRIEF` items on TechCrunch are real news (short-form), not ads — include them.
