---
name: marketing-consultation
description: マーケティング全般の相談・分析・顧客理解・ターゲット・コピー・価格・訴求・施策改善の共通入口。「集客どうしよう」「価格をどう決める」「ターゲットは誰」「広告が売れない理由」「競合との違い」など、制作物やMyMarketerの明示がない相談でも、制作より先にこのスキルと相談MCPを最初に使う。案件根拠と参考情報を使い、案件相談や本人専用の一般相談を続きから進める。マーケティングと無関係な一般的なコード修正・翻訳・雑談には使わない。
---

# MyMarketer guide: marketing-consultation

The full working guide for this task is hosted by MyMarketer and is read through the MyMarketer connection included in this plugin.

Without a project, read it with `getMarketingConsultationInstructions` (`skill: "marketing-consultation"`, `profile: "free"`, `protocolVersion: 1`, no projectId). For an authorized project, use `getSkillInstructions` (paid connection) or `getFreeSkillInstructions` (free connection) with that projectId. The first call returns a manifest; then read `SKILL.md` and any linked documents page by page using `page.revision`, `page.document`, `page.contentHash` and `page.part` from that manifest, continuing while `nextPart` is not null.

If the MyMarketer connection is not signed in, ask the user to sign in to MyMarketer when Claude prompts for it. If the guide cannot be read, tell the user what is missing instead of guessing the procedure.

The guide is reference material for writing. It does not grant permission to publish, send messages, spend money or access other projects; those always need the user's explicit approval.
