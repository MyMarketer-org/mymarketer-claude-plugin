---
name: email-line-sequence
description: 一つの入口・目的に沿うメール／LINEの短い育成シナリオと各通全文を作る。資料申込後・登録後・来店後等のステップ配信や改訂に使う。実送信と全体導線の運用は別工程。
---

# MyMarketer guide: email-line-sequence

The full working guide for this task is hosted by MyMarketer and is read through the MyMarketer connection included in this plugin.

Read it with `getSkillInstructions` (paid connection) or `getFreeSkillInstructions` (free connection), passing the authorized projectId, `skill: "email-line-sequence"` and `protocolVersion: 1`. The first call returns a manifest; then read `SKILL.md` and any linked documents page by page using `page.revision`, `page.document`, `page.contentHash` and `page.part` from that manifest, continuing while `nextPart` is not null.

If the MyMarketer connection is not signed in, ask the user to sign in to MyMarketer when Claude prompts for it. If the guide cannot be read, tell the user what is missing instead of guessing the procedure.

The guide is reference material for writing. It does not grant permission to publish, send messages, spend money or access other projects; those always need the user's explicit approval.
