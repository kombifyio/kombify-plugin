---
name: stackkits-operations
description: "Use when operating a local StackKits installation through its MCP tools: validate, plan, apply, verify, status, or safe recovery."
---

# Operate StackKits safely

StackKits is the authority for local definitions, generated artifacts, runtime state and evidence; the `stackkit` MCP exposes the CLI's contract and the plugin simulates nothing. Call `tools/list` first. The lifecycle tools (`stackkit_validate`, `stackkit_plan`, `stackkit_apply`, `stackkit_verify` and the rest below) register only in the `actions` mode of `stackkit-mcp`, with `stackkit-mcp` next to a `stackkit` of the same release; the plugin's bundled `docs,local,server` modes do not include it, and `stackkit agent mcp-config` prints the configuration with `docs,local,server,actions`. Write tools register only with `STACKKIT_MCP_ALLOW_WRITE=true` (or `stackkit-server --mcp-allow-write`), or with a per-agent credential, where the owner approves each mutating call in their own terminal (`stackkit agent approval approve <id>`) and the agent then repeats the identical call.

## Sequence

1. Inspect: `stackkit_status`, `stackkit_self_check_plan`.
2. Validate: `stackkit_validate` or `stackkit_validate_spec`.
3. Preview: `stackkit_generate_preview` shows whether generation would work and writes nothing.
4. Get explicit owner approval before any write or destructive action. Every mutating tool takes `owner_approved=true` and `operation_confirmation` (the exact operation ID, shown in the tool's schema); set them only after the person approved that exact call.
5. Prepare and apply the approved plan (write mode): `stackkit_resolve`, `stackkit_generate`, review the saved plan with `stackkit_plan`, then `stackkit_apply`.
6. Verify: `stackkit_verify`; report evidence from `structuredContent`.

Use the returned plan hash, generation receipt and verification result; a requested call alone is not success. Other write tools when listed: `stackkit_init`, `stackkit_config_set`, `stackkit_setup`, `stackkit_backup`, `stackkit_restore`, `stackkit_upgrade`, `stackkit_remove` (needs one exact `workload_ref`).

## Safety

- Replace an existing StackSpec only with `expected_spec_hash`.
- Invent no inventory, provider identity, credentials or server state.
- A write tool that is unavailable, disabled or denied stops the work: relay the structured guidance (`stackkit.actionable-error/v1` when present); never bypass the gate with a shell command.
- Local credentials stay in the product's custody mechanism; this plugin ships none.
