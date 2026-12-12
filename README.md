# MyMarketer for Claude

MyMarketer is a marketing workspace for small businesses and marketing agencies. This plugin adds six writing and consultation skills to Claude and connects Claude to your MyMarketer account, so drafts are grounded in the available information for the project you choose.

## Before you start

Choose the project and review its permissions when Claude asks for access. If you already requested a draft, continue in the same conversation. Allowing access on its own does not start a job.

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
- The plugin requests the authorized project list, then sends the selected project ID to read that project's context. For paid project access it also sends the skill ID and protocol version to verify access using metadata. The six writing guides are part of this plugin. All writing takes place in the conversation.
- Claude receives available project information such as business details, customer research or consultation notes. Only use projects you are allowed to share with Claude. If a project is missing, check the account and project permissions in Claude’s connection settings. Access can be revoked in MyMarketer's Settings > Integrations.
- The package contains no hooks, scripts or executables. These skills do not save a draft, create a work record, produce media, send messages, publish, or spend money.

## Requirements

A MyMarketer account with the applicable project permissions.

## Links

- Documentation: https://mymarketer.jp/connect/claude
- Support: https://mymarketer.jp/contact
- Privacy policy: https://mymarketer.jp/privacy
- Terms: https://mymarketer.jp/terms
