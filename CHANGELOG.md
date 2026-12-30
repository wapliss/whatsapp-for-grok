# Changelog

All notable changes to Wapliss WhatsApp for Grok. Created and maintained by netdigitaltech.

## 1.1.0 - 2026-12-30

- Skill and README now match the server: 22 tools, adding `reply_message`,
  `send_reaction`, `edit_message`, `delete_message`, `mark_read` and
  `set_typing`. Deleting and editing need a clear yes from the user.
- The skill reads the `status` of each send (`sent`, `queued`, `failed`) and
  explains plan limits (`plan_limit`, `new_contact_limit`) instead of retrying.
- README: current Free plan (3 chats you choose, 30 days, 200 assistant reads
  per day, 10 full files per week), the new-contact limit, 120 calls per minute
  and direct links to the guides.
- Same MCP server URL and sign-in.

## 1.0.0 - 2026-11-10

- First release for Grok Build: `.grok-plugin/plugin.json`, `.mcp.json` with the hosted
  Wapliss MCP server (`https://wapliss.com/mcp/v1`, Streamable HTTP, OAuth handled by Grok),
  the `wapliss-whatsapp` skill and a 512 × 512 logo.
- Same 16 tools as the other Wapliss plugins (Claude, ChatGPT, Gemini, DeepSeek, GitHub Copilot).
- `scripts/validate.py`: manifest, MCP config and skill checks (`--live` checks the endpoint).
