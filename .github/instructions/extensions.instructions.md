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

- When a command has multiple execution branches (e.g. standalone-eject vs. init fall-through,
  reuse vs. create), use `cmd.Flags().Changed("<name>")` to detect every flag the caller explicitly
  passed. Reject any flag that would be silently ignored on the active branch with a clear error
  that lists the discarded inputs. Never swallow flags silently, and never let `--no-prompt` mode
  succeed while quietly discarding configuration the caller provided.

  _Source: [#9404](https://github.com/Azure/azure-dev/pull/9404), [#9407](https://github.com/Azure/azure-dev/pull/9407)_

- Before generating or modifying infrastructure files with `--infra`, validate the project's
  existing infra configuration and refuse early rather than partially writing files:
  - Reject a non-default `infra.path` (the user's declared IaC directory would be orphaned).
  - Reject non-empty `infra.layers` (eject writes a single self-contained module and cannot
    preserve layer paths, ordering, hooks, or provider inheritance).
  - Reject a mismatched `infra.provider` (e.g. attempting Bicep eject on a Terraform project)
    unless the requested `--infra` flag explicitly targets that provider.

  Each refusal should use a dedicated error code and suggest the correct remediation.

  _Source: [#9407](https://github.com/Azure/azure-dev/pull/9407)_
