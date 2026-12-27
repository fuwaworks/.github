<!-- Uncomment once profile/assets/fuwaworks-logo.png is uploaded -->
<!--
<p align="center">
  <img src="https://raw.githubusercontent.com/fuwaworks/.github/main/profile/assets/fuwaworks-logo.png" width="140" alt="fuwaworks" />
</p>
-->

<h1 align="center">fuwaworks</h1>

<p align="center">
  <strong>Weightless outside, disciplined inside.</strong><br />
  Lightweight, composable <a href="https://www.moonbitlang.com/">MoonBit</a> infrastructure primitives for concurrent runtimes and AI agents.
</p>

<p align="center">
  <a href="https://www.moonbitlang.com/"><img src="https://img.shields.io/badge/language-MoonBit-2D3553?style=flat-square" alt="MoonBit" /></a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/license-Apache--2.0-8EE3E8?style=flat-square&labelColor=2D3553" alt="License: Apache-2.0" /></a>
</p>

---

## Repositories

| Project | Focus | Package | Status |
| --- | --- | --- | --- |
| [**fuwaroid**](https://github.com/fuwaworks/fuwaroid) | Lightweight actor-style concurrency primitives (`Fuwaroid`, `Supervisor`, `OneShot`) over `moonbitlang/core/async` | `colmugx/fuwaroid` | Public |
| **fuwabox** | Lightweight capability sandbox (`bwrap` / macOS Seatbelt / Wasm) and use-without-read secret broker | `colmugx/fuwabox` | Private preview |

## Design Principles

- **Host-owned lifecycle** — Libraries provide small, composable primitives without hiding global runtimes, registries, or implicit background threads.
- **Fail-closed by default** — Boundaries, capacities, and capabilities refuse invalid or unauthorized operations explicitly rather than silently degrading.
- **Zero framework lock-in** — Community-first MoonBit modules with minimal dependencies, clean separation of concerns, and explicit error and cancellation semantics.
- **ふわり (fuwari)** — Featherweight surface area and ergonomics, backed by strict invariants underneath.

## Brand Assets

Shared brand icons and product wordmarks live in [`profile/assets/`](https://github.com/fuwaworks/.github/tree/main/profile/assets).

Palette: `#2D3553` (indigo ink) · `#FFFBF5` (cloud cream) · `#C8D6FF` (wisteria) · `#8EE3E8` (mint core) · `#F8BDD0` (sakura accent)
