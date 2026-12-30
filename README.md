# Christopher J. Farah

**AI Software Engineer · Toronto**

I build AI assistants that can act on a user’s behalf and the infrastructure that runs them. My work spans authorization, distributed systems and performance engineering.

[Engineering essays](https://christopherfarah.com) · [LinkedIn](https://www.linkedin.com/in/christopherjfarah/)

## Designing for retries in AI agents

A budgeting assistant could show a proposed transaction edit, then lose it the moment the user approved it. The client opened a new session for each tool call. The server kept every preview in the session that created it.

In my YNAB MCP fork, I tied the preview to the user’s OAuth grant. A new session can complete the reviewed edit once. A different grant can’t claim it. When upstream added the same capability, I adopted its implementation and checked the behavior across upgrades.

**[Read the engineering case study](https://github.com/christfarah/christfarah/blob/main/approval-lifecycle.md)** · [My implementation](https://github.com/christfarah/ynab-mcp-server/commit/b414ce54b53bbeb4a7b110aafbb3d4d2d20c9d7f) · [Three sessions, one write in the integration test](https://github.com/christfarah/ynab-mcp-server/blob/e66fed7546fad39ff000f119e0a70973f4a29d62/worker/test/worker.test.mjs#L1723-L1744)

## Scaling an AI platform on AWS

I designed [Open WebUI on AWS](https://github.com/christfarah/openwebui-aws) as two ECS Fargate services. The chat interface scales on CPU and memory. The LiteLLM gateway keeps a configured task count and uses private DNS for discovery.

That lets the interface absorb load without starting a gateway for every new web task. It also means the gateway can become the bottleneck. Before scaling it, I’d measure how long requests wait at the gateway separately from how long the model provider takes to respond.

[Terraform architecture](https://github.com/christfarah/openwebui-aws#why-two-services) · [Scaling policies](https://github.com/christfarah/openwebui-aws/blob/600622aa19058f797006f5e6e7c6235060738a87/terraform/modules/ecs/main.tf#L343-L387)

## Keeping ambient lighting in sync with Fire TV

For ambient lighting, the newest frame matters more than processing every frame. In my Hyperion Android fork, I changed standard capture to respond when Android signals that a frame is ready. Bursts collapse into one pending read, and a timer checks for queued frames if callbacks go quiet. Audio, animation and intentional delay modes retain their existing timing.

[Capture loop and fallback logic](https://github.com/christfarah/hyperion-android-reborn/commit/8195d9199509ece799a736ce4b8c885ac75ff37e) · [Fire TV fork](https://github.com/christfarah/hyperion-android-reborn)
