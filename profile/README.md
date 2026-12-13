# Hegemony

**Orchestration for long-running network and infrastructure changes.**

Hegemony is a self-hosted platform built on Temporal. Describe a change as a
workflow of pluggable steps, run it through maintenance windows and approvals,
and keep the execution evidence needed to understand what happened.

## What it does

- **Durable workflows** that survive restarts, retries, and long waits.
- **Controlled changes** with role-based access, approval gates, and audit trails.
- **Execution evidence** for each step and the devices it touches.
- **Pluggable integrations** for inventory, secrets, notifications, and automation.
- **Existing tools, coordinated** — run device commands, containers, and
  infrastructure automation as steps in a larger workflow.

Built for network and infrastructure teams that need changes to be repeatable,
reviewable, and traceable.

## Get started

- **Try it on one machine:** the [demo](https://github.com/hegemony-sh/hegemony-demo)
  runs Hegemony next to a small simulated lab. It needs an x86-64 host (Linux,
  an Intel Mac, or Windows through WSL 2); check yours first with
  `curl -fsSL https://hegemony.sh/install.sh | sh -s -- --preflight`.
- **Choose your path** (demo, self-hosted evaluation, production):
  [hegemony.sh/docs/getting-started](https://hegemony.sh/docs/getting-started)
- **Documentation:** [hegemony.sh/docs](https://hegemony.sh/docs/), built
  from the current stable release
- **Releases and compatibility:** [current stable release](https://hegemony.sh/docs/releases)
  and the [plugin releases it was tested with](https://hegemony.sh/docs/compatibility)

## Repositories

| Repository | What it holds |
| --- | --- |
| [hegemony](https://github.com/hegemony-sh/hegemony) | The platform: API, worker, scheduler and UI |
| [hegemony-demo](https://github.com/hegemony-sh/hegemony-demo) | The one-command demo and its installer |
| [hegemony-demo-inventory](https://github.com/hegemony-sh/hegemony-demo-inventory) | The demo's Git inventory |
| [hegemony-step-plugins](https://github.com/hegemony-sh/hegemony-step-plugins) | Step handlers, probes and transports |
| [hegemony-inventory-plugins](https://github.com/hegemony-sh/hegemony-inventory-plugins) | Inventory providers |
| [hegemony-secret-plugins](https://github.com/hegemony-sh/hegemony-secret-plugins) | Secret backends |
| [hegemony-notification-plugins](https://github.com/hegemony-sh/hegemony-notification-plugins) | Notification transports |
| [hegemony-audit-sink-plugins](https://github.com/hegemony-sh/hegemony-audit-sink-plugins) | Audit sinks (early: no sink type ships yet) |
| [hegemony-github-workflows](https://github.com/hegemony-sh/hegemony-github-workflows) | Shared CI and release workflows |
| [hegemony-sh.github.io](https://github.com/hegemony-sh/hegemony-sh.github.io) | The hegemony.sh website |

## Project status

Hegemony is under active development. It is proven in labs but not yet in
production: pilot it in a lab first, and read the
[Production Hardening Guide](https://github.com/hegemony-sh/hegemony/blob/main/docs/deployment/production-hardening.md)
before you expose an instance. Install stable releases only; prereleases
(`-rc.N`) are for testing. Supported versions are listed in
[SECURITY.md](https://github.com/hegemony-sh/hegemony/blob/main/SECURITY.md#supported-versions).
Hegemony is developed by [Rexonix s.r.o.](https://rexonix.cz/); to ask about
commercial support, write to [contact@hegemony.sh](mailto:contact@hegemony.sh).

## Licensing

Licensing is defined per repository. The core platform and several supporting
components use AGPL-3.0-or-later. Other Hegemony components are proprietary and
may not be publicly available. Refer to each repository’s licensing files for
its terms.
