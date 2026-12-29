<img src="logo.png" alt="Makrly" width="64" />

# Makrly MCP server

**You ship. Makrly follows through.**

Connect Makrly to Claude, ChatGPT, Cursor or any MCP client. Your agent can draft a changelog entry from merged pull requests, flag Help Center articles that need an update, and triage ideas and support tickets.

**Server URL:** `https://www.makrly.com/api/mcp` (streamable HTTP, OAuth 2.1 with dynamic client registration)

## Connect

| Client | How |
|---|---|
| Claude | Settings → Connectors → Add custom connector → paste the server URL |
| Claude Code | `claude mcp add --transport http makrly https://www.makrly.com/api/mcp` |
| Claude Code plugin | `/plugin marketplace add rgenzon/makrly-mcp` then `/plugin install makrly@makrly` |
| ChatGPT | Settings → Apps → Developer mode → Create → paste the server URL |
| Cursor / VS Code | Add an HTTP MCP server with the server URL |

You approve the connection in Makrly and choose which products it may use. Revoke it anytime in Dashboard → Settings → Agents and API.

## Example prompts

- "Write a changelog entry for PR #482 in my Makrly product."
- "What did we ship this week that doesn't have a changelog entry yet?"
- "Does yesterday's billing change affect any help articles?"
- "Show me the most-voted ideas that aren't on the roadmap."

## What the connection can change

The actions available depend on your client, product, role and granted permissions.

- **Publish updates.** Makrly can publish or schedule changelog entries and publish Help Center changes. Dashboard mode requires dashboard approval. Chat mode asks for confirmation after a preview. Unattended mode can publish eligible changes without a separate approval.
- **Contact customers.** The tools can post public comments, update the roadmap, notify voters, send release follow-ups and reply to support tickets. Depending on your settings, a ticket reply waits for Inbox approval or can be sent after confirming the ticket number.
- **Delete content.** The tools can discard unpublished drafts and delete changelog entries, help articles, ideas, comments and feedback. Review the deletion preview before confirming.
- **Change settings or access.** Additional permissions allow the tools to configure product settings, domains and webhooks, send test requests, invite teammates, revoke invitations or remove members and their product credentials.

See the [full list of tools and permissions](https://www.makrly.com/developers/mcp) for changelogs, Help Center articles, ideas, roadmaps, store releases and support tickets.

## Skill

`plugins/makrly/skills/makrly/SKILL.md` teaches agents which tools to call for each job. It works in Claude, Claude Code and other agents that read skills.

## Support

hello@makrly.com · [Privacy](https://www.makrly.com/privacy) · [Terms](https://www.makrly.com/terms)
