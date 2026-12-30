# How long should an AI assistant remember a proposed change?

A user asks an assistant to edit a transaction memo. The assistant shows the proposed edit. The user approves it. The client starts a fresh Model Context Protocol (MCP) session for the next call, and the server rejects the preview token.

In the hosted YNAB connector, each session had its own in-memory preview store. A client that started a session for every tool call could preview changes indefinitely without ever completing one.

## Choosing the owner of the preview

I considered three scopes for the record.

| Scope | What happens after reconnecting? | Consequence |
| --- | --- | --- |
| MCP session | The preview disappears. | Works for a long-lived local process. Breaks clients that reconnect between calls. |
| YNAB account | Every client authorized for the account could share the same pool of previews. | Requires another check to distinguish separate grants. |
| OAuth grant | A session with the same grant can claim the preview. | Revoking the grant also gives us a clear point to discard pending previews. |

I used the existing Cloudflare Durable Object that manages the grant. The preview record contains a hash of the token, a fingerprint of the proposed operation, and an expiry. The store can verify a claim without retaining a second copy of the transaction details. Local sessions keep their in-memory behavior.

## One edit, three sessions

1. **Preview.** Session A reads the transaction and returns the proposed edit for review. No financial write occurs.
2. **Confirm.** Session B presents the token under the same grant with explicit confirmation. The connector claims the token, rereads the transaction and checks that the operation still matches the preview.
3. **Retry.** Session C presents the same token. The connector rejects it. In the [hosted integration test](https://github.com/christfarah/ynab-mcp-server/blob/e66fed7546fad39ff000f119e0a70973f4a29d62/worker/test/worker.test.mjs#L1723-L1744), the simulated YNAB API records exactly one write across those three sessions.

The order matters. Claiming the token before the final check means a failed check costs the user another preview. That is a deliberate tradeoff. A retry has to start from the latest state.

## Where the guarantee ends

A single-use preview limits what the connector can submit with one token. Another client can still edit the transaction between the last read and the write. If the connection drops after submission, the caller should inspect the ledger before proposing a new change. The [validation code](https://github.com/christfarah/ynab-mcp-server/blob/e66fed7546fad39ff000f119e0a70973f4a29d62/lib/write-previews.mjs#L40-L57) makes this limitation explicit.

## Maintaining a fork

I [implemented the fix in my fork](https://github.com/christfarah/ynab-mcp-server/commit/b414ce54b53bbeb4a7b110aafbb3d4d2d20c9d7f). Oliver Ames [implemented grant-scoped previews upstream](https://github.com/christfarah/ynab-mcp-server/commit/2ddad4d142f72d2e71be35dba1634623cf2f634d). When I [merged version 6.1.0](https://github.com/christfarah/ynab-mcp-server/commit/dfca3419e0b3e116aee9f092e72bab5474a750bb), I adopted the upstream preview store. That leaves one implementation to maintain and a concrete set of behaviors to check on future upgrades.

## Reproducing the checks

At [revision e66fed7](https://github.com/christfarah/ynab-mcp-server/tree/e66fed7546fad39ff000f119e0a70973f4a29d62), all 13 preview-related tests selected below passed locally with simulated data. The checks cover stale state, replay, expiry, separate grants, revocation and storage limits. The runner uses forced exit because the worker suite kept the process open after the test run.

From the repository root with the project and worker dependencies installed, run

```sh
node --test --test-force-exit --test-name-pattern=preview \
  test/integration-mcp-http.test.mjs test/write-preview.test.mjs worker/test/worker.test.mjs
```
