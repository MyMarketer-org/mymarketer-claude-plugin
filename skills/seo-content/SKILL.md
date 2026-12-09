---
name: seo-content
description: 検索者の問いと一次資料から記事構成・本文・実例・出典・内部リンクを完成し、既存記事を改訂する。サイト全体の優先順位や継続分析はseo-growth-systemへ。
---

# MyMarketer guide: seo-content

The full working guide for this task is hosted by MyMarketer and is read through the MyMarketer connection included in this plugin.

Read it with `getSkillInstructions` (paid connection) or `getFreeSkillInstructions` (free connection), passing the authorized projectId, `skill: "seo-content"` and `protocolVersion: 1`. The first call returns a manifest; then read `SKILL.md` and any linked documents page by page using `page.revision`, `page.document`, `page.contentHash` and `page.part` from that manifest, continuing while `nextPart` is not null.

If the MyMarketer connection is not signed in, ask the user to sign in to MyMarketer when Claude prompts for it. If the guide cannot be read, tell the user what is missing instead of guessing the procedure.

The guide is reference material for writing. It does not grant permission to publish, send messages, spend money or access other projects; those always need the user's explicit approval.
