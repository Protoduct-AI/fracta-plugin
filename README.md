# Fracta plugin

Connects your agent to [Fracta](https://fracta.protoductai.com/en), a personal task and memo app for iPhone, through Fracta's hosted MCP server at `https://mcp.fracta.protoductai.com/mcp`.

This plugin works in Cursor and Grok Bot. It contains one MCP server and one skill (`get-started`). It has no commands, hooks or local code.

## Requirements

- A Fracta account (the one you use in the Fracta iPhone app).
- Fracta Pro, to keep using the tools. Without it, your first 5 actions are free to try (within 7 days of your first use, once per account). Once the 5 actions are used or 7 days have passed, the task and memo tools return a short message saying Fracta Pro is required. If the server offers `get_access_status`, that tool keeps answering without Fracta Pro: it shows your plan, what is left of the free tries and the connected account, and is not counted against them.

## Connect

1. Install the plugin from the marketplace.
2. When the agent first calls Fracta, a sign-in page opens. Sign in with your Fracta account and approve access. Fracta uses OAuth 2.1 with PKCE and dynamic client registration, so there is no API key to paste.
3. To disconnect, remove the plugin.

## Try it

- "What are my Fracta tasks for today?"
- "Add a Fracta task: prepare the client demo tomorrow at 2 PM for 45 minutes."
- "Save a Fracta memo: ask the design team about the onboarding copy."
- "Show my Fracta task 'Submit expense report' as a card."

## Tools

| Tool | What it does | Changes data |
|---|---|---|
| `list_tasks` | List your tasks, optionally by status or day | No |
| `search` | Search task titles and notes | No |
| `fetch` | Get one task's full details | No |
| `render_task_card` | Show one task as a compact card | No |
| `create_task` | Create a scheduled, deadline, unassigned, habit or recurring task | Yes |
| `create_note` | Save a plain-text memo | Yes |
| `update_task` | Change fields of one task | Yes |
| `complete_task` | Mark one task complete or incomplete | Yes |
| `delete_task` | Permanently delete one task, only after you confirm that exact task | Yes |

## Privacy

Fracta only reads and writes your own tasks and memos. It does not access your calendar, email, files or chat history, and it cannot send messages or change other services. If you schedule a task for a future time, Fracta may send a reminder to your own iPhone.

- Privacy policy: https://fracta.protoductai.com/en/privacy
- Terms: https://fracta.protoductai.com/en/terms
- Support: https://fracta.protoductai.com/en/support (support@protoductai.com)

## License

MIT. See [LICENSE](LICENSE). The license covers the files in this repository, not the Fracta service.
