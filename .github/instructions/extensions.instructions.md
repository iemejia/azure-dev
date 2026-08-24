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

- **YAML schema migration safety**: When removing or renaming fields from a YAML/config schema
  parsed with `yaml.Unmarshal` (which silently drops unknown keys), do NOT simply remove the old
  struct fields. Instead, either:
  - Preserve the legacy field and emit an actionable migration error in the validator (e.g.
    "`resources.instance_type` is no longer supported; move your value to `capacity_unit_count`"),
    or
  - Switch to a strict decoder that rejects unknown fields with a clear message.
  Silent field removal means users who upgrade lose settings they deliberately chose without any
  warning. Additionally, validate constrained enum fields (e.g. allowed capacity units, priority
  values) in offline validation rather than deferring to a network round-trip to discover the error.

  _Source: [#9349](https://github.com/Azure/azure-dev/pull/9349)_
