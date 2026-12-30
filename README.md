# Christopher J. Farah

I’m an AI software engineer in Toronto. I build tools that let AI assistants work with real accounts and data, and the infrastructure that runs them.

[Engineering essays](https://christopherfarah.com) · [LinkedIn](https://www.linkedin.com/in/christopherjfarah/)

## What happens when an assistant reconnects?

A budgeting assistant previews a change. You approve it. The client opens a new session to submit it, and suddenly the server has no record of the preview.

I ran into this in the hosted [YNAB MCP server](https://github.com/oliverames/ynab-mcp-server). In my fork, I moved the preview record from the session to the authorization that the sessions share. The new session can complete the approved change once. A different authorization can’t use it, and the server still checks whether the budget has changed.

[Read the fix and tests](https://github.com/christfarah/ynab-mcp-server/commit/b414ce54b53bbeb4a7b110aafbb3d4d2d20c9d7f)

## Infrastructure

**[Open WebUI on AWS](https://github.com/christfarah/openwebui-aws)** · Terraform, ECS Fargate, PostgreSQL

I separated the chat interface and the LiteLLM model gateway into two services. The interface can add capacity under load while the gateway keeps a steady task count. [See how the services connect](https://github.com/christfarah/openwebui-aws/tree/main/terraform/modules/ecs).

## Changes in my forks

| Project | What I changed |
| --- | --- |
| [SplitPro](https://github.com/oss-apps/split-pro) | [Added group creation to the REST API](https://github.com/christfarah/split-pro/commit/ea6c6f3fc8a80417da8cd04c5d0b627d64043c39), including the OpenAPI definition and usage examples. |
| [Hyperion Android Reborn](https://github.com/evanwhitt/hyperion-android-reborn) | [Changed the screen capture loop](https://github.com/christfarah/hyperion-android-reborn/commit/8195d9199509ece799a736ce4b8c885ac75ff37e) to read frames when Android signals they’re available. This is part of my work on ambient lighting for Fire TV. |
