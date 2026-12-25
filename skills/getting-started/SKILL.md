---
name: getting-started
description: Use when setting up the kombify plugin, connecting an agent to kombify Cloud, completing the kombify sign-in, choosing what the agent may do, walking the person through their first homelab or connector setup, reading a file on an equipped device, or diagnosing a kombify tool that is missing, unavailable or denied.
---

# Getting started with kombify

The plugin ships two connectors. Each is enabled and signed in on its own:

| Connector | Endpoint | What it reaches |
| --- | --- | --- |
| `kombify` | `https://api.kombify.io/mcp` | The one door to kombify Cloud through the kombify Gateway: homelab servers, Cloud account, Paperwork, kombify Vault references, Supply Dock, agent inbox and kombify knowledge. Which tools appear depends on the signed-in account (plan and permissions) and the owner's restrictions. |
| `stackkit` | local process `stackkit-mcp` | A StackKits installation on this machine. Enabled once `stackkit-mcp` is installed. |

Installing the plugin signs in nothing, starts nothing on a server and grants nothing.

## Connect to kombify Cloud

1. Let the client run the sign-in for `kombify` (in Claude Code: `/mcp`, select `kombify`, authenticate). The person signs in with their kombify account in the browser; never ask for a password, token or authorization header in chat or in a tool argument.
2. Run the `connect` skill (`/kombify:connect`) to confirm who the agent acts as and what it can reach.
3. **Carry the setup through; never hand it back.** When the person is setting up rather than reporting a fault, run the next step with them and report its evidence instead of returning a checklist: read what the account releases now (`tools/list`, then `connect`), open the Companion's Paperwork Companion Space with `paperwork.get_companion_space` when `paperwork.document-destinations.read` is released (`cloud-agents`), and take the first homelab step (`homelab-inventory`, `homelab-operations`) or connector step (`supply-dock`) through to a result. A list of steps, a shell command to paste or "ask whoever set this up" is not an answer while a released tool can do the step.
4. If tools the person expects are missing, name the possible causes without guessing which applies: the account's plan or permissions, the owner's pause or a switched-off ability under **Fleet > External agents** in the kombify app, a service or connector that is not connected, or a tool the Gateway does not release to external agents. The agent cannot change any of these.

## What the agent can and cannot do

- Every app the person connects acts as one external agent of theirs and sees the same tools: those the Gateway releases to external agents for the account, minus what the owner switched off. There is no per-app list to equip (`supply-dock` explains the connectors).
- Released changes run without a question. The closed high-stakes set waits for the owner instead: spending above their limit, deleting a whole server, stack, homelab or account, activating a paid product, making something public or inviting outsiders, and a right nobody in the chain may give. There the first call answers `external_agent_owner_confirmation_pending` with a `decision_id` (over the token API: `409 external_agent_owner_confirmation_required`), the owner decides in the kombify Companion inbox, and the same call with the same `idempotency_key` then runs once.
- No tool reveals a secret value; secrets are passed as kombify Vault item ids. Revealing one and changing what agents may do (grant, share) are never decisions for an outside agent: they are refused (`external_agent_secret_reveal_denied`, `external_agent_self_elevation_denied`) and the person does them in the kombify app.

A tool counts as *listed* when `tools/list` returns it or `find_tools` finds it; skills that say "when listed" mean either. Tool names appear in host-safe form: dots become underscores (`homelab.list_servers` is listed as `homelab_list_servers`). Skills write the dotted name; call the host-safe one. When `find_tools` is listed, most tools are not listed directly: find them with `find_tools` (`query` or `group`, the name prefix such as `homelab`, `paperwork` or `knowledge`; without both it lists the groups), read a schema with `describe_tool` and run them with `call_tool` (`name` = host-safe name, `arguments`). A tool `find_tools` returns is offered to this account; `call_tool` applies the same checks as a direct call.

## Where the Companion covers the rest

An outside agent acts on what the Gateway releases to external agents for the account, and no plan adds a first-party-only surface to that list: `dashboard.*` (dashboard views and live variants), `display.*` (the household's screens), `wallet.owner.grant` and `wallet.owner.reveal` never reach this host. Name such a step once, say the person's Companion does it in the kombify app, and continue with what is released instead of stalling the setup.

To hand a step over, use `agent.notify_owner` when it is listed: one short note naming the step and what it needs, which reaches the owner (`cloud-agents` owns what that note is and is not). Never bridge a gap yourself: no tunnels, no copied tokens, no editing another machine's configuration, and no claim about a capability `tools/list` does not show.

## Diagnose from the tools

Read [connector discovery and connection custody](references/connector-discovery.md) to pick a connector or explain a missing connection (in hosts that cannot open files, read `./references/connector-discovery.md` through the host's skill-file reader).

Check `tools/list` and `find_tools` before claiming availability. A structured denial is an answer: relay its reason and guidance, do not retry blindly. Knowledge comes from the knowledge tools (`knowledge-usage`), servers from the homelab tools (`homelab-operations`, `homelab-inventory`), agent identity and inbox from the agent tools (`cloud-agents`), local StackKits state from StackKits tools; never from this document or memory.

## Files on an equipped device

When the run offers `device_files_read`, read [the device file-read guide](references/device-file-read.md) (reader path `./references/device-file-read.md`). The tool uses the run's selected device and current Files permission; installation assigns no device and grants no access. If the tool is absent, explain the missing device assignment or permission with the product's guidance. The tool's result is the evidence of the read.
