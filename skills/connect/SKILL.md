---
name: connect
description: Check the agent's connection to kombify Cloud and report what it can reach. Use when the person runs /kombify:connect, asks "am I connected to kombify", "what can you do in my homelab", "which kombify tools do I have", asks to start or finish their kombify setup, or after signing in to the kombify connector.
argument-hint: "[area: homelab | paperwork | agents | knowledge]"
---

# Check the kombify connection

Produce a short connection report from live tool results. Read only; change nothing.

## Steps

1. **Connector.** Check the client's available connection status and current tool list. If the client reports sign-in is needed, use `/mcp` in Claude Code or the client's connector settings to guide sign-in. An empty tool list alone does not establish whether OAuth failed or the signed-in account has no offered rights. Report the observed status and any uncertainty.
2. **Identity.** If `agent.whoami` is listed, call it. Report the agent identity it returns (client, address handle when present) and its ceiling. It lists no equipment: what the agent can reach is what `tools/list` and `find_tools` show. If absent, say identity is not offered in this run without inferring the profile or reason.
3. **Reach per area.** Group the listed tools by prefix; when `find_tools` is listed, call it once without arguments for the groups and then per area below (`group` = the name prefix, `limit` 50) instead. Report one line per area that is present. Names are host-safe (`homelab_list_servers` for `homelab.list_servers`): match the prefixes below with `_` instead of `.` and run a tool that is not listed directly through `call_tool` with that name.
   - `homelab.*`: homelab servers. If offered, call `homelab.list_servers` with `limit` 5. Report names and count for that page, not a total unless the result establishes it. Follow the cursor only when needed for the request.
   - `paperwork.*`: Paperwork (mail, documents, lists). Do not read content for this report. If `paperwork.get_companion_space` is listed, call it and report the Companion Space in one line (canonical id, mailboxes, what it holds); it is the Space where the Companion keeps its own mail history, documents, lists and notes (`cloud-agents`).
   - `agent.*`: agent identity, inbox and owner notifications.
   - `knowledge.*`: kombify documentation and reviewed fixes.
   - `cloud.*`, `wallet.*`, `supplydock.*`, `kombifyme.*`, `speechkit.*`: account, kombify Vault references, connectors, kombify Me service access, voice devices.
   - `web.*`, `browserbase.*`, `agent-browser.*` and the owner's own search connectors (`tavily`, `exa`, `firecrawl`, `parallel`, `tinyfish`): web search and browsing. Hyphens stay in host-safe names (`agent-browser_session`).
   - `connector_find_tools`: the owner's other connected connectors (see `supply-dock`).
   - Anything else: name the prefix.
   With an argument, report only that area in more depth (for `homelab` also call `homelab.server_health` for the first server).
4. **Local StackKits.** Use a relevant StackKits status tool only if the client lists it. Otherwise report that no such tool was offered, without inferring installation state.
5. **Gaps.** For an area the person expected but that is missing, name the likely causes without guessing which applies: the account's plan or permissions do not include it, the owner paused external agents or switched that ability off under **Fleet > External agents** in the kombify app, the service is not connected (for a connector: `supply-dock`), or the Gateway does not release it to external agents. The agent changes none of these itself.

## Report

A heading line with the observed connection status, then the identity line, one line per area and the gaps. No raw JSON, no ids the person did not ask for, no secrets. Relay a structured denial with its reason and guidance instead of retrying. Answer in the person's language.

When the person asked to start or finish setup rather than to report a fault, this report is the first step and not the last: continue into the next step the offered tools allow (`getting-started` for the order, `supply-dock` for connectors, `homelab-inventory` and `homelab-operations` for servers) and report its evidence. A gap the agent cannot close is named once, with the Companion as the one who closes it in the kombify app.
