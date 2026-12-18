---
name: video-ad-hooks
description: "Writes opening hooks for video ads (TikTok, Reels, Shorts, Meta) with QuickAds: pulls trending on-screen text hooks for the product category, each with what the first 2 seconds show and a first spoken line, plus real openers from ads running now. Use when the user asks for ad hooks, video openers, a hook generator, the first line of a UGC script or ways to stop the scroll. Reads only; it does not generate a video, so no video credits are used."
---

# Video ad hooks

**Requires the QuickAds MCP server** (`quickads`, `https://api.brandbooster.ai/mcp-quickads`). The research-only `quickads-discover` server does not have the video tools. If `get_trending_hooks` is not among your tools, give the user the command for their client and stop until they have signed in:

- Claude Code: `claude mcp add --transport http --scope user quickads https://api.brandbooster.ai/mcp-quickads`, then `/mcp`, pick quickads, choose Authenticate.
- Codex: `codex mcp add quickads --url https://api.brandbooster.ai/mcp-quickads`, then `codex mcp login quickads`.
- Gemini CLI: `gemini mcp add --transport http quickads https://api.brandbooster.ai/mcp-quickads`, then `/mcp auth quickads`.
- Claude or ChatGPT apps: add a custom connector with the same URL and sign in.

Sign-in is OAuth in the browser with a QuickAds account.

This skill only reads. It does not make a video and uses no video credits.

## Steps

Input: what the product is (ask if missing). Optional: the video format, price point, cold or warm audience, country.

1. `quickads_start` once, to confirm the account.
2. `get_trending_hooks` with `category` = the product or industry in plain words ("dog treats", "skincare serum", "B2B SaaS"). Add what you know: `video_format` (ugc_review, testimonial, demo, unboxing, routine, listicle, comparison, skit, explainer, tutorial, founder), `price_point` (low, mid, high), `funnel_stage` (cold, warm), `country`. Keep `include_examples` on.
3. Pick 5 hooks from different mechanisms. Use the returned `test_set` (Primary, H2, H3) as the first three.
4. For each hook, write it for this brand: fill the [slots] in `text_hook` with the product's real specifics, then give the `warmup`/`visual` (what the first 0.5 to 2 seconds show) and a first spoken line in the style of `vo_open` (not the text hook read aloud, and not a pitch).
5. Show the `examples` as proof of what is running now: brand, platform, what the opener did. Adapt the mechanism; never copy another brand's words.

For more hooks in the same batch, call again with `exclude_hook_ids` set to the ids already used.

Result: 5 hooks, each with on-screen text, the first 2 seconds of picture, the first spoken line, and why it works, plus a few real openers as references.

## Rules

- Claim-sensitive categories (skincare, haircare, supplements, fitness, finance, education) leave out risky hooks by default. Keep it that way unless the user asks and their claims are approved.
- Do not promise results. Hooks are things to test.
- To turn a hook into a video, use the ugc-video-ad or video-ad-from-script skill.
- If a call fails twice, call `quickads_feedback` with `kind`, `tool` and `message`, then tell the user it was reported.
