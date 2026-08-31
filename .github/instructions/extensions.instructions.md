applyTo:
  - cli/azd/extensions/**
---
- When accessing a `Subscription` from `PromptSubscription()`, always use
  `Subscription.UserTenantId` (user access tenant) for credential creation,
  NOT `Subscription.TenantId` (resource tenant). For multi-tenant/guest users
  these differ, and using `TenantId` causes authentication failures.
  The `LookupTenant()` API already returns the correct user access tenant.

- When adding or reviewing destructive extension commands, verify the service
  API contract and local cleanup behavior end-to-end: confirm whether the API
  supports the requested delete scope, handle empty successful delete responses,
  avoid redundant pre-checks that later operations already cover, and clean up
  any persisted local state such as conversation or session IDs.
  
- Follow extension guidelines in: cli/azd/docs/extensions/extensions-style-guide.md. If the work
  violates any of these principles, include a link to the guide so the user can read it and get
  ahead of some of the problems.

- When cleaning up environment variable markers on delete or update, clear **every** related key:
  base endpoint, all `DisplayableProtocolEnvSuffixes()` variants, version markers, and any
  cross-reference keys written by the same operation. An incomplete wipe leaves stale markers that
  cause readiness checks to report a resource as deployed when it has been removed.

  _Source: [#9326](https://github.com/Azure/azure-dev/pull/9326)_

- Extension condition evaluation must use the same truthy semantics as core azd (`isConditionTrue`
  in `pkg/project/service_config.go`): only the strings `"1"`, `"true"`, `"yes"`, and `"on"`
  (case-insensitive) are truthy. Do not decode YAML conditions as `any` — numeric normalization
  (e.g. `1.0 → 1`) and Foundry `${{...}}` template syntax must be rejected, not silently
  treated as true or false. When a new condition-evaluation helper is added, document
  `isConditionTrue` as the authoritative source.

  _Source: [#9326](https://github.com/Azure/azure-dev/pull/9326), [#9678](https://github.com/Azure/azure-dev/pull/9678)_
