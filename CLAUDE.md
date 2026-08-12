# CLAUDE.md

## CatWrangler

This project's code, decisions, and history live on the CatWrangler server, not on this machine.

### Session startup

1. **Determine the project id.** Check the `CATWRANGLER_PROJECT_ID` environment variable first:
   - **If it is set (non-empty):** skip discovery and call `init_session` directly with that project id. Do not call `list_projects`.
   - **If it is empty or unset:** call `list_projects`, then call `init_session` with the chosen project id. If more than one project could apply, ask me — do not guess. Once we settle on a project, ask me to add `CATWRANGLER_PROJECT_ID=<id>` to this Claude Code cloud environment's configuration so future sessions skip this step. This runs in a Claude Code cloud environment where env vars are set on the environment itself, which only I (the user) can edit — you cannot persist it yourself, and exporting it in the shell won't survive to the next session. So surface the exact name and value for me to add, then continue this session using that project id.

2. `init_session` returns an `agent_id`. Include it as `_agent_id` in EVERY later call to this server. After `AUTH_REQUIRED` or a reconnect, reclaim that `agent_id` rather than starting a new identity.

3. Use CatWrangler MCP tools for all project code and decision access. Do not use local file tools to explore the project.

4. Treat the `init_session` response as authoritative, even where it goes beyond these instructions.

5. A sub-agent must call `init_session` with your `agent_id` as `parent_agent_id`; it cannot reuse your identity.
