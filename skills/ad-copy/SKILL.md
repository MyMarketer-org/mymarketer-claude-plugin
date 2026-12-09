---
name: ad-copy
description: MyMarketerの選択案件や保存済みLPの顧客・オファー・根拠を引き継ぎ、広告コピーと訴求案を制作・修正・保存する。広告の入稿・配信や事業戦略全体の策定は行わない。
---

# MyMarketer guide: ad-copy

The full working guide for this task is hosted by MyMarketer and is read through the MyMarketer connection included in this plugin.

Read it with `getSkillInstructions` (paid connection) or `getFreeSkillInstructions` (free connection), passing the authorized projectId, `skill: "ad-copy"` and `protocolVersion: 1`. The first call returns a manifest; then read `SKILL.md` and any linked documents page by page using `page.revision`, `page.document`, `page.contentHash` and `page.part` from that manifest, continuing while `nextPart` is not null.

If the MyMarketer connection is not signed in, ask the user to sign in to MyMarketer when Claude prompts for it. If the guide cannot be read, tell the user what is missing instead of guessing the procedure.

The guide is reference material for writing. It does not grant permission to publish, send messages, spend money or access other projects; those always need the user's explicit approval.
