---
name: lmarena-leaderboard-parquet
description: Extract LMArena (Chatbot Arena) leaderboard data reliably via the official HuggingFace parquet dataset when lmarena.ai/arena.ai is blocked by Cloudflare. Covers Agent/Text/WebDev/Vision/Text-to-Image/Text-to-Video/Image-to-Video configs, parsing rules, and Chinese-model rank scanning.
---

# LMArena Leaderboard via HF Parquet Dataset

## When to Use
- Any report/digest needing LMArena (Chatbot Arena) rankings — Agent, Text, WebDev, Vision, Text-to-Image, Text-to-Video, Image-to-Video, etc.
- Especially when `lmarena.ai` / `arena.ai` shows a Cloudflare "Verify you are human" challenge.

## Key Facts (re-verified 2026-12-15)
- Cloudflare on lmarena.ai/arena.ai blocks headless browsers; clicking the "Verify you are human" checkbox does NOT pass. Do not waste turns retrying — go straight to the parquet dataset.
- Official dataset: `lmarena-ai/leaderboard-dataset` on HuggingFace. Per-category "latest" parquet:
  `https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset/resolve/main/<config>/latest-00000-of-00001.parquet`
  Configs include: agent, text, webdev, vision, document, image_edit, text_to_image, text_to_video, image_to_video, video_edit, search (+ `*_style_control` variants).
- HF `datasets-server.huggingface.co` rows/filter endpoints are unreliable (500/502/422) for this dataset — download parquet directly.

## Steps
1. Download (sequential for-loop; Hermes terminal rejects `&` backgrounding in foreground mode):
   ```bash
   mkdir -p /tmp/lmarena && cd /tmp/lmarena && for cat in agent text webdev vision text_to_image text_to_video image_to_video; do curl -sL -o lb_$cat.parquet "https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset/resolve/main/$cat/latest-00000-of-00001.parquet"; done
   ```
2. Ensure pyarrow env: `uv venv /tmp/pqenv && VIRTUAL_ENV=/tmp/pqenv uv pip install pyarrow` (reuse if `/tmp/pqenv/bin/python` exists). Known venv breakages and fixes:
   - `ModuleNotFoundError: _virtualenv` → `VIRTUAL_ENV=/tmp/pqenv uv pip install --reinstall pyarrow`
   - `AttributeError: module 'pandas' has no attribute '__version__'` raised by pyarrow's pandas-shim (verified 2026-12-17) → `VIRTUAL_ENV=/tmp/pqenv uv pip install -q --reinstall pandas`, then re-run. The parquet files themselves are fine; don't re-download.
   - Never use `.to_pandas()` — parse with pure `to_pylist()` to minimize pandas coupling.
3. Run `scripts/parse_lmarena.py` (in this skill) with `/tmp/pqenv/bin/python`. It prints JSON top-N per category plus a Chinese-model rank scan.

## Parsing Rules (pitfalls)
- Each config contains MANY `category` values (overall, coding, chinese, english, hard_prompts, ...). ALWAYS filter `category == "overall"`.
- Duplicate model rows exist across sub-lists — sort by rank, then dedupe by `model_name`.
- Rating-based configs (text/webdev/vision/t2i/t2v/i2v): columns `rank, model_name, organization, rating, vote_count, leaderboard_publish_date`.
- Agent config is different: use `score` (net-improvement fraction, ×100 = 净提升率%), `observation_count`, `session_count`, `cost_per_task_p50`.
- `leaderboard_publish_date` varies per category (text/vision can lag weeks behind agent/webdev). ALWAYS report the data date per table — never present stale categories as "today's" data.

## Chinese Model Attribution
Regex-scan model_name for `qwen|kimi|deepseek|glm|seedance|seedream|minimax|kling|wan|hunyuan|ernie` and organizations `alibaba, bytedance, minimax, kling, moonshot, zai (=Zhipu GLM), tencent, baidu, deepseek`. Mark with 🇨🇳 in reports per user preference.

## Companion: TechCrunch as News Fallback
When Google News triggers `/sorry` CAPTCHA from datacenter IPs (re-confirmed 2026-12-17), use TechCrunch:
- Category page snapshot (`techcrunch.com/category/artificial-intelligence/`) gives clean headlines + authors + "N hours ago" timestamps via `browser_navigate`.
- For article detail (2-3 sentence summaries), fetch permalinks with curl. DO NOT hand-guess slugs — guessed slugs 404 (e.g. "in-6-months" vs real "in-six-months"). Extract real URLs from the listing HTML instead:
  `curl -sL -A "Mozilla/5.0 ..." https://techcrunch.com/category/artificial-intelligence/ | grep -oE 'https://techcrunch\.com/2026/[0-9]{2}/[0-9]{2}/[a-z0-9-]+/' | sort -u`
  (adjust the date regex to the current year/month). Then per article: `curl -sL -A <UA> <url>` and pull `<meta name="description">` + first 1-2 substantive `<p>` tags with a small python/re one-liner — no browser needed.
- RSS alternative: `https://techcrunch.com/feed/` works via plain curl and gives title + pubDate + description for the ~12 latest posts.

## Verification
Sanity-check output: rank 1 exists per category, ratings in plausible Elo range (1300–2000), agent scores in 0–0.5 range, and publish dates within ~4 weeks of today.
