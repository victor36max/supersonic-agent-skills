# Connect your agent to Supersonic

Start here if you want your agent to read a project. Already installed the Supersonic skill? Keep it. The skill teaches workflows; the MCP connection gives the agent access. You don’t need to install the skill to check the connection.

## Choose your client

Open your project in [Supersonic](https://gosupersonic.sh) (or your team’s Supersonic workspace). On the board choose **Connect an agent** or **Agent setup**. You can also find it in **Settings → Access → Connect an agent**. Select your client to get the exact command or configuration for that workspace.

| Where you run your agent | What to do with the setup instructions |
| --- | --- |
| Claude Code | Run the add command in your project directory. Open `/mcp` in Claude Code, select `supersonic`, and authenticate. |
| Codex | Run the add command, then the login command. If the callback is rejected, ask your workspace administrator to check the exact callback URL printed by Codex, including its path. |
| Gemini CLI | Merge the server entry into your settings without replacing other servers. Restart Gemini CLI and run `/mcp auth supersonic`. |
| Pi | Run the add and login commands in the trusted directory where you use Pi. |
| Another MCP client | Choose **Other MCP client**. Use the displayed remote server URL and OAuth settings; no client secret is required. |
| A cloud terminal without a browser | Choose **Cloud agent (no browser)**. Run the helper in your terminal, open the device approval page on your own device, and enter only the code from that terminal. Finish setup in the new shell. |

## Approve one project

In the browser, check the workspace address and project name before you choose **Authorize project access**. Return to your client and finish login. Don’t paste tokens, login codes, or API keys into an agent conversation.

## Check that it works

In the agent you just connected, ask:

> List the tasks in this Supersonic project. Don’t claim or change anything.

Compare the result with your board. An empty list is correct for an empty project. If the agent reports a different project’s tasks, stop and reconnect to the intended project before asking it to make changes.

- **Installed the skill but your agent has no tools?** Installing instructions doesn’t connect a server. Follow the client step above; don’t reinstall the skill.
- **The board says access is authorized but the client can’t read tasks?** The board checks for a project grant, not a live connection from this client. Check the server and login status in your client, confirm the workspace address, then retry the read.
- **Ready to work?** Try a workflow from the [official skill README](README.md#try-it). Claiming a task is a separate action, not part of connection testing.
