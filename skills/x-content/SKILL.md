---
name: x-content
description: Xの単投稿・スレッドを制作・修正し、長文や既存素材を投稿へ再編集する。根拠から完成本文と依頼された画像まで作る。実投稿・広告配信は別工程。
---

# MyMarketer guide: x-content

The full working guide for this task is hosted by MyMarketer and is read through the MyMarketer connection included in this plugin.

Read it with `getSkillInstructions` (paid connection) or `getFreeSkillInstructions` (free connection), passing the authorized projectId, `skill: "x-content"` and `protocolVersion: 1`. The first call returns a manifest; then read `SKILL.md` and any linked documents page by page using `page.revision`, `page.document`, `page.contentHash` and `page.part` from that manifest, continuing while `nextPart` is not null.

If the MyMarketer connection is not signed in, ask the user to sign in to MyMarketer when Claude prompts for it. If the guide cannot be read, tell the user what is missing instead of guessing the procedure.

The guide is reference material for writing. It does not grant permission to publish, send messages, spend money or access other projects; those always need the user's explicit approval.
