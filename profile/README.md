<!-- Uncomment once profile/assets/fuwaworks-logo.png is uploaded -->
<!--
<p align="center">
  <img src="https://raw.githubusercontent.com/fuwaworks/.github/main/profile/assets/fuwaworks-logo.png" width="128" alt="fuwaworks" />
</p>
-->

# fuwaworks

Foundational [MoonBit](https://www.moonbitlang.com/) infrastructure primitives for concurrent runtimes, capability isolation, and agent execution.

## Repositories

| Repository | Scope | Package | Visibility |
| --- | --- | --- | --- |
| [**fuwaroid**](https://github.com/fuwaworks/fuwaroid) | Single-writer actor concurrency, bounded task supervision, and one-shot cells over `moonbitlang/core/async` | `colmugx/fuwaroid` | Public |
| **fuwabox** | Declarative capability sandbox (`bwrap` / macOS Seatbelt / embedded Wasm) and use-without-read secret broker | `colmugx/fuwabox` | Private |

## Engineering Principles

- **Host-owned lifecycle** — Libraries compose into the caller's existing task group or host process without hidden global runtimes, registries, or implicit background threads.
- **Fail-closed by default** — Capabilities, mailbox bounds, and platform enforcement backends reject invalid or unsupported configurations explicitly rather than silently degrading.
- **Explicit semantics** — Cancellation, backpressure, error identity, and isolation boundaries are encoded directly in types and verifiable contracts.
- **Minimal surface, zero lock-in** — Standalone MoonBit modules with minimal dependencies and no coupling to any specific agent framework.

## Licensing

Repositories under `fuwaworks` are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) unless otherwise noted.
