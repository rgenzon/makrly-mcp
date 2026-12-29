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

Choose the products to share in Makrly. Review the included permissions and check any optional ones you need. Publishing, public idea changes, customer replies, store management, settings, automation, domain changes and team management have separate opt-ins when requested. To review or revoke a connection, open Dashboard → Settings → Agents and API.

## Example prompts

- "Write a changelog entry for PR #482 in my Makrly product."
- "What did we ship this week that doesn't have a changelog entry yet?"
- "Does yesterday's billing change affect any help articles?"
- "Show me the most-voted ideas that aren't on the roadmap."

## What the connection can change

Your client, role, product settings and granted permissions determine which actions are available. Some writes take effect on the first call. These include saving drafts, adding internal notes, updating tickets and queuing AI work. A queued job can use your plan’s allowance. Follow its review link for results.

- **Publish updates.** Dashboard mode leaves publication to a person in Makrly. Chat mode uses a preview and confirmation. Unattended mode can publish or schedule eligible changelog entries, edit live content and approve eligible Help suggestions in one call, including batches. Owner-only Help decisions stay in the dashboard. Publishing can also close linked ideas and trigger notifications.
- **Contact customers.** Public idea edits, comments and match decisions require a matching preview. Marking an idea shipped can notify confirmed idea subscribers, add comments or trigger follow-up emails. Ticket replies go to Inbox for approval or require a matching preview and ticket number for direct email.
- **Manage store releases.** Reporting a release can queue a draft or send a webhook. Linking a store can enable automated publishing. Reports and disconnections that affect live or scheduled updates require publishing permission and a current preview. Removing the last download link can withdraw an automatic or scheduled update.
- **Delete content.** Confirm the preview to discard a draft or remove content such as published updates, Help articles, ideas or feedback. Some deletions are permanent.
- **Manage settings and access.** Additional tools manage domains, email senders, automations, webhooks and team access. A confirmed webhook test sends a real POST. Invitations send email. Removing a member revokes that person’s product access. Automations can publish or email customers later.

See the [full list of tools and permissions](https://www.makrly.com/developers/mcp) for changelogs, Help Center articles, ideas, roadmaps, store releases and support tickets.

## Skill

`plugins/makrly/skills/makrly/SKILL.md` teaches agents which tools to call for each job. It works in Claude, Claude Code and other agents that read skills.

## Support

hello@makrly.com · [Privacy](https://www.makrly.com/privacy) · [Terms](https://www.makrly.com/terms)
