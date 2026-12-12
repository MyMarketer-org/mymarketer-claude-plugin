# MyMarketer for Claude

MyMarketer is a marketing workspace for small businesses and marketing agencies. This plugin adds six writing and consultation skills to Claude and connects Claude to your MyMarketer account, so drafts are grounded in the available information for the project you choose.

## Add to Claude Code

In a Claude Code session that supports `--marketplace`, run this command and review the source before trusting it:

```text
/plugin install mymarketer --marketplace MyMarketer-org/mymarketer-claude-plugin
```

This installs the plugin from MyMarketer’s own GitHub repository. Sign in to MyMarketer when prompted, check the project and permissions, then ask for a draft. If a connection needs attention, open `/mcp` in Claude Code. Installation alone does not grant project access or start a job.

## Skills

| Skill | What it helps with |
|---|---|
| marketing-consultation | General marketing questions: customers, targeting, pricing, messaging, improving campaigns |
| lp-structure | Landing page structure and section-by-section copy |
| ad-copy | Ad copy and angles to test |
| seo-content | SEO article outlines and drafts |
| email-line-sequence | Short email / LINE nurture sequences |
| x-content | X (Twitter) posts and threads |

## Try it

Replace 「青空教室」 with the name of a project you authorized.

- MyMarketerの「青空教室」で、無料体験の広告の見出しと本文を3案作って。
- MyMarketerの「青空教室」で、説明会の申込後に送るメールを3通下書きして。
- MyMarketerの「青空教室」で、保護者の不安に答えるLPの構成を作って。

## Connection and data use

- The plugin uses one OAuth connection to `https://api.mymarketer.jp/mcp/claude` operated by MyMarketer (株式会社WHAT). Check the permissions shown before allowing access. The service requests read and write scopes. These six skills only read and reply in the conversation.
- Select the project you want to use. Free users need project consultation access, including the project, and permission to produce drafts. Personal consultation alone does not give project access. A paid project connection uses its own project list and customer overview.
- The plugin requests the authorized project list, then sends the selected project ID to read that project's context. For paid project access it also sends the skill ID and protocol version to verify access using metadata. Writing instructions are included in the plugin. It does not download or execute remote guides.
- Claude receives available project information such as business details, customer research or consultation notes. Only use projects you are allowed to share with Claude. If a project is missing, check the account and grant in `/mcp`. Access can be revoked in MyMarketer's Settings > Integrations.
- The package contains no hooks, scripts or executables. These skills do not save a draft, create a work record, produce media, send messages, publish, or spend money.

## Requirements

A MyMarketer account with the applicable project permissions. Sign in at https://mymarketer.jp.

## Links

- Documentation: https://mymarketer.jp/connect/claude
- Support: https://mymarketer.jp/contact
- Privacy policy: https://mymarketer.jp/privacy
- Terms: https://mymarketer.jp/terms
