---
name: supersonic
description: Use when an agent works in a Supersonic project to inspect or take queued work, hand off a task, or organize tasks, documents and events.
---

# Work in Supersonic

**Discover before acting.** Use the connected MCP server as the source of truth for what this deployment supports and how each operation works. Confirm the intended project with a read before making changes. If access is missing, ask the user to connect the project through Supersonic; do not ask for a credential in chat.

**Match the action to the request.** A request to inspect or plan work is not a request to take ownership. A role routes queued work; it is not a permission level.

- To inspect a task, read its current state, checkpoint and relevant evidence. Leave ownership unchanged.
- To take, continue or hand off assigned work, follow [Queued work](references/queued-work.md).
- To organize the backlog, maintain a brief or schedule a review, follow [Workspace management](references/workspace.md).

**Report the outcome.** Distinguish saved changes from suggestions. Give the user a reference to the result and name anything still blocked. If the server lacks a capability, explain the limitation rather than implying the action succeeded.
