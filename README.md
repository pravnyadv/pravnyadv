# Hi, I'm Praveen

Senior backend and full stack engineer in Delhi, India. Nine years at [Niswey](https://www.niswey.com), Tech Lead since 2024, running a team of 5. I build event-driven systems in Node.js and PHP/Laravel on AWS, and applied AI (RAG) for enterprise SaaS customers. I write at [pravn.dev](https://pravn.dev).

## At work

Most of this lives in private client repos, so the public list below is the smaller half.

- **Vira**, a HubSpot to WhatsApp messaging pipeline on AWS (Lambda, SQS, DynamoDB, all in Terraform). Per-account lanes so one busy customer can't delay the rest, and a claim in DynamoDB before each send so a retry can't send twice. Load-tested to 1.01M messages in one run at about 2,100/sec with zero data loss.
- **Atlas**, a RAG support agent on WhatsApp. OpenAI embeddings in pgvector, confidence-scored answers, and a handoff to a human below the threshold. Live with 5 enterprise clients.
- A WhatsApp and HubSpot integration that grew to 300+ paying enterprise customers and about 2M messages a day.

## HubSpot

- [hubspot-php](https://github.com/pravnyadv/hubspot-php): a framework-free PHP SDK for HubSpot's dated APIs, with OAuth refresh, retries, pagination and webhook verification. On [Packagist](https://packagist.org/packages/pravnyadv/hubspot-php).

## Claude Code tools

- [safekeys](https://github.com/pravnyadv/claude-safekeys): type `$:NAME=value` and the key goes to your OS keychain. Claude only ever sees `$NAME`, and tool output is masked.
- [cpssh](https://github.com/pravnyadv/cpssh): copy a screenshot on your Mac, paste it into Claude Code running over SSH.
- [claude-monday](https://github.com/pravnyadv/claude-monday): a monday.com CLI and skill that also tracks which Claude session worked on which task and MR.
- [claude-slack](https://github.com/pravnyadv/claude-slack): read and reply on Slack as yourself, with every message drafted for your approval first.

The plugins install from one marketplace:

    /plugin marketplace add pravnyadv/claude-plugins

## Apps

- [dev-essentials](https://github.com/pravnyadv/dev-essentials): interactive lessons on data structures and algorithms, AI engineering and system design. [Live](https://dev-essentials.pages.dev)
- [habitrack](https://github.com/pravnyadv/habitrack): a habit tracker where quit streaks count up until you log a slip. Syncs live across devices. [Demo](https://habitrack-6yj.pages.dev/profile/demo)

[Email](mailto:py3008@gmail.com) | [LinkedIn](https://www.linkedin.com/in/pravnyadv/) | [X](https://twitter.com/pravnyadv)
