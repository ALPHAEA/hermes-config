---
name: web-article-recipes
description: Site-specific web article extraction recipes (HTML→Markdown, tables, images) for the URL→Obsidian-note workflow. Patchable companion to the hand-authored url-to-obsidian-note / zhihu-article-fetch skills.
tags: [web-scraping, obsidian, markdown, recipes]
---

# Web Article Extraction Recipes

Class-level umbrella for per-site extraction techniques learned during URL→note tasks. The hand-authored skills `url-to-obsidian-note` and `zhihu-article-fetch` carry the main workflows but **refuse curator patches** — record new site recipes and conversion pitfalls HERE instead.

## General HTML→Markdown conversion pitfalls

- **Zhihu draft tables**: `article.content` may contain `<table data-draft-node="block" data-draft-type="table">`. Convert row-by-row (`<tr>` → `| cell | cell |`, first row = header + separator). Watch for accidental leading double-pipe `||` lines when joining — check output and fix.
- **Zhihu external links**: `<a href="https://link.zhihu.com/?target=<urlencoded>">` redirects must be unwrapped via `urllib.parse.unquote` on the `target` param; link text lives in `<span class="visible">`.
- **Timestamps**: `created`/`updated` in article JSON are unix seconds (UTC) — use for frontmatter date.

## Zhihu (zhuanlan.zhihu.com)

Main workflow in `zhihu-article-fetch` skill. Additional verified experience (2026-10):

1. **Empty page on first article navigation** → navigate to `https://www.zhihu.com` (homepage/signin) first to establish the session, then navigate to `https://www.zhihu.com/column/p/{article_id}`. This reliably fixes the empty-page result.
2. **New-style article IDs are 19-digit numbers** (e.g. 2082214691443585569); the `column/p/{id}` path works the same as for old short IDs.
3. Extract via `script[type="text/json"]` → `initialState.entities.articles` (title, content HTML, author.name, created).
4. Note naming convention for this user: `NOTE/Network/【知乎】<标题>.md` (or other NOTE subdirectory by topic).

## Conversion script

`scripts/html_to_md.py` — reusable HTML→Markdown converter (zhihu link unwrap, draft tables, double-pipe guard, frontmatter generation; reports `<img>` URLs to download afterwards). Usage:

```bash
python3 ~/.hermes/skills/note-taking/web-article-recipes/scripts/html_to_md.py \
  /tmp/content.html "<vault>/NOTE/Network/【知乎】<标题>.md" \
  --title "<标题>" --source "<URL>" --author "<作者>" --date <YYYY-MM-DD> --tags "知乎,..."
```

Prefer running this script over hand-writing conversion code each session. Save the raw article HTML (e.g. `window.__art.content` from browser console) to a temp file first.

## Baijiahao (baijiahao.baidu.com)

Verified 2026-11 (article id 1805377179451929557):

1. **curl/requests gets the 百度安全验证 anti-bot page** (tiny HTML, title "百度安全验证", no `article-content`). Must render with browser tools: `browser_navigate` to the URL, then extract via `browser_console`.
2. **Extraction**: walk the article container in JS, emitting `IMG:<src>` for `<img>` (read `src` — Baijiahao pages set it directly, not data-src) and text for block elements; stash the result in `window.__md`. Container selector observed working (2026-11): `document.querySelector('._18p7x')` (fallbacks: `#ssr-content`, `.article-content`). Convert to final markdown in-browser, base64 it, and pull in ≤16KB slices.
3. **Retrieval**: `btoa(unescape(encodeURIComponent(window.__md)))` → `window.__b64`, then pull via `browser_console` in ≤16KB slices (single-call 30s timeout). **Write each slice to a /tmp file immediately** — browser state can be lost if the gateway/session restarts mid-task (this happened; recovery only worked because the slices were already echoed in conversation).
4. **Images**: `pic.rmb.bdstatic.com` serves directly with plain UA + Referer `https://baijiahao.baidu.com/`, but the server is **slow and flaky** — see retry pattern below. Watermarked URLs carry long `?x-bce-process=...` query strings; keep the full URL when downloading (it renders the watermark server-side) and derive the file extension from the path *before* the `?`.
5. Note placement for this user: design/tech articles went to **vault root** (not `NOTE/`), `_assets/<md5-8>/` at vault top level per convention.

## Resuming after an interrupted session (gateway restart / compaction)

- Browser `window.*` state is **gone** after a gateway restart or long inactivity — verify with `typeof window.__final === 'string'` before assuming. If lost, cheapest recovery is usually `browser_navigate` to the same URL again and re-run the extraction JS (Baijiahao re-renders fine; the earlier 百度安全验证 curl block does NOT apply to browser re-navigation).
- **Clean stale assets before/after writing the note**: an interrupted earlier run may have left partial downloads in `_assets/<md5-8>/`. Since filenames are timestamp-based, a re-run generates *new* names and the old files become orphans (this session: 40 stale + 40 fresh = 80 files). After writing the note, delete every file in the asset dir not referenced by a `![[...]]` wikilink in the final markdown.
- Re-downloading images with a simple sequential Python `urllib` loop (plain UA + Referer, 0.15s sleep, size>1000 check) also worked 40/40 on pic.rmb.bdstatic.com — the curl retry pattern below is for when it's flaky, not mandatory.

## Image download retry pattern (flaky CDNs)

Parallel `xargs -P N curl` against a slow CDN can **silently produce almost nothing** (timeouts + shell quoting issues with URLs containing spaces/pipes in the args file). Reliable pattern that worked 40/40 on Baijiahao:

```bash
# urls file: "URL<TAB or |>DEST" per line; sequential loop with 3 retries + size check
while IFS='|' read url dest; do
  for i in 1 2 3; do
    curl -s --max-time 45 --connect-timeout 15 -A "Mozilla/5.0" -e "<site-referer>" "$url" -o "$dest"
    sz=$(stat -c%s "$dest" 2>/dev/null || echo 0)
    [ "$sz" -gt 1000 ] && break
    sleep 3
  done
done < /tmp/missing.txt
```

Key points: (a) build a *missing* list first (`stat -c%s < 1000`) so retries only redo failures; (b) verify by file size, not curl exit code; (c) run inside `terminal` with a generous timeout — 40 images took ~6 min sequentially.

## Nutstore sync timing

`sync-nutstore.py up` with a backlog of attachments can exceed 300s (foreground timeout). Run it via `terminal(background=true, notify_on_complete=true)` and `process wait` instead of blocking foreground.

## TechCrunch (techcrunch.com)

Verified 2026-12-22 (from datacenter IP, used for daily AI news cron):

1. **Article pages return 404 to datacenter IPs** — both `curl` and `browser_navigate` on `https://techcrunch.com/YYYY/MM/DD/<slug>/` land on "Page not found", even though the URL is correct (grabbed live from the category page). The **category listing page** (`/category/artificial-intelligence/`) still loads fine in the browser with headlines, authors, and "N hours ago" timestamps.
2. **RSS feed is also useless**: `/category/artificial-intelligence/feed/` returns a ~4.5KB shell with 0 `<item>` entries.
3. **Working path = WordPress REST API** (plain curl, any browser-ish UA):
   ```bash
   curl -sL -A "Mozilla/5.0" "https://techcrunch.com/wp-json/wp/v2/posts?per_page=10&orderby=date"
   # Single article by slug:
   curl -sL -A "Mozilla/5.0" "https://techcrunch.com/wp-json/wp/v2/posts?slug=<article-slug>"
   ```
   Each post has `title.rendered`, `date_gmt`, `link`, and `content.rendered` = **FULL article HTML**. Strip tags + unescape, take the first ~600 chars as summary. Pagination via `&offset=N` works but rate-limits occasionally — add `time.sleep(1)` between calls and retry on empty/invalid JSON.
4. Generalizable lesson: for WordPress-based news sites, when article HTML is blocked/dead, try `/wp-json/wp/v2/posts` before giving up.

## Site index

- Feishu wiki docs: see MEMORY (virtual-scroll + blob image recipe) — move here when it needs expansion.
- Toutiao: see MEMORY (mobile API recipe).
- Tencent Cloud developer: see MEMORY (static HTML, `.rno-markdown.new-version`).
- Zhihu: this file + `zhihu-article-fetch` skill.
- Baijiahao: this file (browser-render + retry pattern above).
