# Connect your agent to Supersonic

Start here if you want your agent to read a project. Already installed the Supersonic skill? Keep it. The skill teaches workflows; the MCP connection gives the agent access. You don’t need to install the skill to check the connection.

## Choose your client

Open your project in [Supersonic](https://gosupersonic.sh) (or your team’s Supersonic workspace). On the board choose **Connect an agent** or **Agent setup**. You can also find it in **Settings → Access → Connect an agent**. Choose **Standard MCP (OAuth)**. Add the displayed `/mcp` URL as a remote HTTP server in your client and choose OAuth sign-in. Use the displayed public client settings if prompted; no client secret or login script is needed. For client-specific commands, select your client instead:

| Where you run your agent | What to do with the setup instructions |
| --- | --- |
| Claude Code | Run the add command in your project directory. Open `/mcp` in Claude Code, select `supersonic`, and authenticate. |
| Codex | Run the add command, then the login command. If the callback is rejected, ask your workspace administrator to check the exact callback URL printed by Codex, including its path. |
| Gemini CLI | Merge the server entry into your settings without replacing other servers. Restart Gemini CLI and run `/mcp auth supersonic`. |
| Pi | Run the add and login commands in the trusted directory where you use Pi. |

## Connecting over SSH

Start OAuth sign-in in your remote client and open its authorization URL in your laptop browser. After approval, the redirect must reach the client that started sign-in:

- **If your client offers callback paste**, copy the full redirected URL from the browser address bar into the waiting sign-in prompt, even if the browser says it cannot reach localhost. Never paste it into agent chat.
- **If your client waits for a loopback callback**, forward the callback port before starting login. For a registered callback at `http://127.0.0.1:8765/callback`, connect from your laptop with `ssh -L 127.0.0.1:8765:127.0.0.1:8765 user@host`. Use the address and port for your client’s actual listener and keep SSH open until login finishes.

Use device-code sign-in only if your client supports the OAuth device grant (RFC 8628) **for remote MCP servers**, not just for its own account. In that case, open the verification URL on your own device and enter the short code shown by your client. No callback is needed.

## Approve one project

In the browser, check the workspace address and project name before you choose **Authorize project access**. Return to your client and finish login. Don’t paste tokens, login codes, or API keys into an agent conversation.

## Check that it works

In the agent you just connected, ask:

> List the tasks in this Supersonic project. Don’t claim or change anything.

Compare the result with your board. An empty list is correct for an empty project. If the agent reports a different project’s tasks, stop and reconnect to the intended project before asking it to make changes.

- **Installed the skill but your agent has no tools?** Installing instructions doesn’t connect a server. Follow the client step above; don’t reinstall the skill.
- **The board says access is authorized but the client can’t read tasks?** The board checks for a project grant, not a live connection from this client. Check the server and login status in your client, confirm the workspace address, then retry the read.
- **Ready to work?** Try a workflow from the [official skill README](README.md#try-it). Claiming a task is a separate action, not part of connection testing.
