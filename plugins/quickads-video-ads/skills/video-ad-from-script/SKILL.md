---
name: video-ad-from-script
description: "Turns the user's own script or idea into a storyboard and a finished AI video ad with QuickAds: the user picks the video model, the skill quotes the credit cost, builds a storyboard for review on models that support one, then generates the video. Use when the user has a script, a concept or a scene list for a video ad, or asks to storyboard an ad. Uses video credits, so it always quotes the cost and waits for a yes. For a video with no script, use the ugc-video-ad skill."
---

# Video ad from your script

**Requires the QuickAds MCP server** (`quickads`, `https://api.brandbooster.ai/mcp-quickads`). The research-only `quickads-discover` server does not have the video tools. If `list_video_models`, `build_storyboard` and `generate_video` are not among your tools, give the user the command for their client and stop until they have signed in:

- Claude Code: `claude mcp add --transport http --scope user quickads https://api.brandbooster.ai/mcp-quickads`, then `/mcp`, pick quickads, choose Authenticate.
- Codex: `codex mcp add quickads --url https://api.brandbooster.ai/mcp-quickads`, then `codex mcp login quickads`.
- Gemini CLI: `gemini mcp add --transport http quickads https://api.brandbooster.ai/mcp-quickads`, then `/mcp auth quickads`.
- Claude or ChatGPT apps: add a custom connector with the same URL and sign in.

Sign-in is OAuth in the browser with a QuickAds account. Making a video uses video credits from the user's QuickAds plan (new users can start with a $1 trial; plans at https://www.quickads.ai/pricing).

## Steps

Input: the script or idea, the length (15 seconds by default) and the format (9:16 by default).

1. `quickads_start` once, to confirm the account and see the video credits.
2. `list_video_models`. Show the options with their input rules and let the user choose. Never pick the model for them.
3. Optional references: a product sheet (`generate_product_sheet` from real product photos) keeps the product the same in every shot; a preset avatar (`list_preset_avatars`, use its `hosted_url`) gives a consistent person. Both go in `reference_image_urls`.
4. `check_video_credits` with the chosen model, duration, resolution, audio and number of references. Tell the user the cost against their balance and wait for a yes.
5. If the model has `storyboard_text: true` in `list_video_models` (the Seedance 2 family): `build_storyboard` with `script`, `model`, `duration_seconds`, `aspect_ratio` and any `reference_image_urls`. Poll `get_task_status` until it is Completed, show the storyboard, and let the user change lines or scenes before anything is generated. Then `generate_video` with the same model and the approved storyboard text as `prompt`.
6. Any other model makes one clip: skip the storyboard and call `generate_video` with the script as `prompt`, following that model's input rules.
7. `generate_video` opens a player that updates by itself when the video is ready. Do not poll `get_task_status` unless the user says it stopped updating. Coding agents without the player: poll `get_task_status` and give the user the video link.

If a call returns `plan_required` or not enough credits, tell the user and link https://www.quickads.ai/pricing. Do not retry.

Result: the finished video ad, made from a storyboard the user approved when the model supports one.

## Rules

- The user chooses the model. Never generate before they have seen the cost and said yes.
- Pass an `idempotency_key` on `generate_video` so a repeated call does not start and charge a second video.
- Only use people from `list_preset_avatars` or images the user owns.
- No medical, earnings or guaranteed-result claims unless the user says they are approved.
- If a call fails twice, call `quickads_feedback`, then tell the user it was reported.
