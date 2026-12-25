---
name: stackkits-catalog
description: Use when browsing or evaluating StackKits definitions, kits, and catalog facts through the selected local StackKits connector.
---

# Browse the StackKits catalog

StackKits owns its CUE catalog and the `stackkit` MCP contract: ask the local connector for the current catalog, never infer kits from this skill. Call `tools/list` and use only returned names. Read-only catalog and docs tools (`docs`/`local`/`server` modes): `stackkit_docs_search`, `stackkit_api_overview`, `stackkit_api_endpoint`, `stackkit_get_openapi_spec`, `stackkit_install_plan`, `stackkit_module_profiles`, `stackkit_application_delivery_compatibility`, `stackkit_compat_check`, `stackkit_config_get`, `stackkit_status`, `stackkit_validate_spec`, `stackkit_generate_preview`. In `actions` mode more read-only tools appear (for example `stackkit_kit_list`, `stackkit_addon_list`, `stackkit_app_compatibility`).

- List definitions with these tools before recommending one; report the returned version, definition identity and evidence.
- Never call write tools (any tool that is not annotated read-only, for example `stackkit_init`, `stackkit_apply`, `stackkit_remove`, `stackkit_upgrade`, `stackkit_backup`, `stackkit_restore`, `stackkit_resolve`, `stackkit_generate`, `stackkit_config_set`); they belong to `$stackkits-operations` after explicit owner approval.
- Without the local connector, explain that `stackkit-mcp` or the StackKits-generated client configuration is required.
