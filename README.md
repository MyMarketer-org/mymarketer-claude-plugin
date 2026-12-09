# MyMarketer for Claude

MyMarketer is a marketing workspace for small businesses and marketing agencies. This plugin adds six writing and consultation skills to Claude and connects Claude to your MyMarketer account, so drafts are grounded in the strategy, target customers and customer research saved in your project.

## Skills

| Skill | What it helps with |
|---|---|
| marketing-consultation | General marketing questions: customers, targeting, pricing, messaging, improving campaigns |
| lp-structure | Landing page structure and section-by-section copy |
| ad-copy | Ad copy and angles to test |
| seo-content | SEO article outlines and drafts |
| email-line-sequence | Short email / LINE nurture sequences |
| x-content | X (Twitter) posts and threads |

## What this plugin connects to and sends

- **One remote MCP server:** `https://api.mymarketer.jp/mcp/claude`, operated by MyMarketer (株式会社WHAT). You sign in with OAuth and choose which projects Claude may access and whether it may only read or also save.
- **What is fetched:** each skill reads its full writing guide from that server, plus the project context you authorized (strategy, target customers, customer research, past deliverables).
- **What is sent:** the project IDs and guide pages Claude requests, and, only when you allow saving, the deliverables or notes Claude saves to your project.
- **Nothing runs locally.** The plugin contains no hooks, scripts or executables.
- Publishing, ad delivery, sending messages and spending are never performed by this plugin.

You can revoke access at any time from MyMarketer's Settings > Integrations.

## Requirements

A MyMarketer account (free sign-up at https://mymarketer.jp). A free account can use the consultation and writing guides; paid plans add saving to shared projects.

## Links

- Documentation: https://mymarketer.jp/connect/claude
- Support: https://mymarketer.jp/contact
- Privacy policy: https://mymarketer.jp/privacy
- Terms: https://mymarketer.jp/terms
