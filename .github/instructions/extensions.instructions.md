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

- **Non-deterministic map iteration**: When ranging over a Go map to make decisions or apply side
  effects (e.g., `for svc := range resp.GetProject().GetServices()`), the iteration order is
  non-deterministic. Always collect and sort the keys first — use
  `slices.Sorted(maps.Keys(m))` — before ranging, so the behavior is reproducible across runs.
  Picking the first matching entry from an unsorted range can assign configuration to an arbitrary
  service and produce bugs that are hard to reproduce.

  _Source: [#8879](https://github.com/Azure/azure-dev/pull/8879), [#8926](https://github.com/Azure/azure-dev/pull/8926), [#8933](https://github.com/Azure/azure-dev/pull/8933)_

- **Do not wrap structured extension errors with `fmt.Errorf`**: Extension-specific structured
  errors (`exterrors.Cancelled(...)`, `exterrors.Dependency(...)`, etc.) must be returned
  unchanged. Wrapping them with `fmt.Errorf("context: %w", err)` silently drops their structured
  metadata (code, suggestion, links) during gRPC serialization, so the host never receives the
  actionable fields. Return structured errors directly; add `fmt.Errorf` wrapping only for plain
  `error` values where adding context is meaningful.

  _Source: [#8868](https://github.com/Azure/azure-dev/pull/8868), [#8869](https://github.com/Azure/azure-dev/pull/8869)_

- **Validate all inputs before starting network calls in a loop**: When a function iterates a list
  and provisions/creates resources, run a full validation pass over every item *before* the loop
  that makes network calls. If the second item has an invalid configuration, the function should
  fail fast before any resource is created, not after partially provisioning the first item. Extract
  a dedicated `validateXxx` helper and call it upfront.

  _Source: [#8852](https://github.com/Azure/azure-dev/pull/8852), [#8933](https://github.com/Azure/azure-dev/pull/8933)_
