---
name: ugc-video-ad
description: "Makes a UGC-style or short AI video ad for a product with QuickAds, starting from a ready video template for the product's category: recommends templates, tells the user which product images each one needs, quotes the video credit cost, then generates the video. Use when the user wants a UGC video ad, a TikTok or Reels ad, a product video ad or an AI video ad and has no script of their own. Uses video credits, so it always quotes the cost and waits for a yes."
---

# UGC-style video ad from a template

**Requires the QuickAds MCP server** (`quickads`, `https://api.brandbooster.ai/mcp-quickads`). The research-only `quickads-discover` server does not have the video tools. If `recommend_templates` and `generate_from_template` are not among your tools, give the user the command for their client and stop until they have signed in:

- Claude Code: `claude mcp add --transport http --scope user quickads https://api.brandbooster.ai/mcp-quickads`, then `/mcp`, pick quickads, choose Authenticate.
- Codex: `codex mcp add quickads --url https://api.brandbooster.ai/mcp-quickads`, then `codex mcp login quickads`.
- Gemini CLI: `gemini mcp add --transport http quickads https://api.brandbooster.ai/mcp-quickads`, then `/mcp auth quickads`.
- Claude or ChatGPT apps: add a custom connector with the same URL and sign in.

Sign-in is OAuth in the browser with a QuickAds account. Making a video uses video credits from the user's QuickAds plan (new users can start with a $1 trial; plans at https://www.quickads.ai/pricing).

Each tool's own description gives the exact order of questions. Follow it: ask one thing per turn, and when a tool shows a picker or gallery, make that the whole turn and wait for the user's pick.

## Steps

Input: the product (a product page URL or a short description) and, if they have them, product photos.

1. `quickads_start` once, to confirm the account and see the video credits.
2. `recommend_templates` with `category` = the product's industry ("Skincare", "Fashion", "Food") and `query` = the brief ("skincare ugc review"). Suggest the best fit, then tell the user what it needs: `required_image_count`, what each image is for (`image_roles`) and any text inputs (`input_fields`).
3. Gather the images. If the user gave a URL, `scrape_product_images_from_url` lets them pick product photos. Otherwise `open_image_uploader`, or `search_stock_images` for a background or scene. For a person on camera, `list_preset_avatars` and use the chosen avatar's `hosted_url`.
4. Optional, for a sharper opener: run the video-ad-hooks skill and use one hook where the template's script has its first line.
5. `check_video_credits` with the model and duration the template will use. Tell the user the cost against their balance and wait for a yes.
6. `generate_from_template` with `template_id`, `prompt` = the template's own storyboard with only the product name and image descriptions changed (never a new script), and `reference_image_urls` in the order of `image_roles`. Pass `generate_audio: false` for music-only templates.
7. The player updates by itself when the video is ready. Coding agents without the player: poll `get_task_status` and give the user the video link.

If a call returns `plan_required` or not enough credits, tell the user and link https://www.quickads.ai/pricing. Do not retry.

Result: one finished vertical video ad (9:16 by default) using the user's product images.

## Rules

- Never generate before the user has seen the cost and said yes.
- Only use people from `list_preset_avatars` or images the user owns. Do not make a real, named person appear in an ad.
- No medical, earnings or guaranteed-result claims in the script unless the user says they are approved.
- If a call fails twice, call `quickads_feedback`, then tell the user it was reported.
