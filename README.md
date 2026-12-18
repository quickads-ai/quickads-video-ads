# QuickAds Video Ads

Make UGC-style and AI video ads from Claude, ChatGPT, Claude Code, Codex, Cursor or Gemini CLI, with the QuickAds MCP server.

- **Hooks:** trending on-screen hooks for your product category, each with what the first two seconds show and a first spoken line, plus real openers from ads running now.
- **UGC-style video from a template:** pick a template made for your category, add your product photos, get a finished vertical video.
- **Video from your script:** turn a script or idea into a storyboard you can edit, then into the finished video, on the video model you choose.

This repository holds agent skills and client configuration. QuickAds is a hosted service; no source code is published here. For ad research (searching the ads other brands run), see [quickads-ai/quickads-mcp](https://github.com/quickads-ai/quickads-mcp).

## Server

| Name in commands | URL | Auth |
|---|---|---|
| `quickads` | `https://api.brandbooster.ai/mcp-quickads` | OAuth 2.1 in the browser with your QuickAds account. No API key. |

Transport: Streamable HTTP. Official MCP Registry name: `ai.quickads/quickads`.

## Connect

**Claude Code**
```bash
claude mcp add --transport http --scope user quickads https://api.brandbooster.ai/mcp-quickads
```
Then run `/mcp`, pick quickads and choose Authenticate. Or install the plugin below, which also adds the skills.

**Codex**
```bash
codex mcp add quickads --url https://api.brandbooster.ai/mcp-quickads
codex mcp login quickads
```

**Gemini CLI**
```bash
gemini extensions install https://github.com/quickads-ai/quickads-video-ads
```
Then run `/mcp auth quickads` and sign in.

**Cursor** (`~/.cursor/mcp.json`)
```json
{ "mcpServers": { "quickads": { "url": "https://api.brandbooster.ai/mcp-quickads" } } }
```

**Claude or ChatGPT apps**
Add a custom connector named QuickAds with the URL `https://api.brandbooster.ai/mcp-quickads`, then connect and sign in. Full steps for every client: [quickads-ai/quickads-mcp](https://github.com/quickads-ai/quickads-mcp#connect).

## Plugin and skills

**Claude Code**
```
/plugin marketplace add quickads-ai/quickads-video-ads
/plugin install quickads-video-ads@quickads-video-ads
```

**Codex**
```bash
codex plugin marketplace add quickads-ai/quickads-video-ads
```
Then install `quickads-video-ads` from the plugin list.

Other agents: copy the folders under `plugins/quickads-video-ads/skills/` into the agent's skills folder and connect the server as above.

| Skill | What it does | Credits |
|---|---|---|
| `video-ad-hooks` | 5 hooks for your category: on-screen text, first 2 seconds, first spoken line, and real openers as references | None, it only reads |
| `ugc-video-ad` | Recommends a video template for your category, tells you which product images it needs, quotes the cost, makes the video | Video credits, quoted first |
| `video-ad-from-script` | You pick the model; it quotes the cost, builds a storyboard you can edit, then makes the video | Video credits, quoted first |

## Example prompts

- "Give me 5 TikTok hooks for a dog treat brand, cold audience."
- "Make a 15-second UGC-style video ad for this product page: https://example.com/product"
- "Here's my script. Storyboard it for a 9:16 Reels ad, then make the video."

## Accounts and credits

You need a QuickAds account; you can create one during sign-in. Making videos uses the video credits on your QuickAds plan, and every skill here tells you the cost and waits for your yes before it generates. New users can start with a $1 trial. Plans and pricing: https://www.quickads.ai/pricing

If this is useful, a star helps other people find it.

## Links

- Website: https://www.quickads.ai/mcp
- Privacy policy: https://www.quickads.ai/privacy-policy
- Terms of use: https://www.quickads.ai/terms-of-use
- Support: support@quickads.ai

## License

Documentation, configuration and skills only. QuickAds is proprietary software operated as a hosted service. See [LICENSE](LICENSE).
