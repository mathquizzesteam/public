# Project Conversation Summary

Date range: March 24-26, 2026

This document summarizes the major decisions, implementation threads, and unresolved follow-ups captured in the project-specific Codex conversations for this repository.

It is not a verbatim transcript. It is a durable project-history note intended to preserve the reasoning that shaped the current MVP.

## Scope Of This Summary

The source material was the set of Codex session logs associated with this repo path:

- `/Users/piotr/Developer/muximum`

The conversations covered:

- competitive research for agent-oriented mux tools
- MVP scoping for a native macOS SwiftUI multiplexer
- runtime, layout, and testing architecture
- notification semantics
- parallel-agent workflow using Git worktrees
- local installation and signing flow
- a few operational side discussions

## Executive Summary

The project converged on a narrow MVP:

- macOS-only
- SwiftUI shell
- tmux-style recursive split tree, not a freeform grid
- one PTY-backed terminal session per pane
- explicit pane focus
- simple role metadata such as `dev`, `designer`, and `orchestrator`
- template-based local launches instead of a full orchestration control plane

Several ideas were deliberately deferred:

- left-rail tabs and broader workspace navigation
- freeform pane rearrangement
- multi-window support
- cloud or remote orchestration
- plugin systems
- deep provider-specific automation
- advanced terminal tooling
- most notification and attention UX beyond a minimal unread model

The implementation strategy consistently favored deterministic, testable behavior over clever but fragile UI or runtime tricks.

## Major Project Decisions

### 1. Product Positioning

Early competitive research concluded that the opportunity was not to build another generic terminal multiplexer. The stronger gap was an agent-aware local workspace that can:

- run multiple coding agents in parallel
- expose clear session state
- support Claude and Copilot-adjacent workflows
- eventually react to semantic events instead of scraping terminal text

Important external reference points discussed in the conversations included:

- `tmux`
- `Zellij`
- `Claude Squad`
- `CCManager`
- `Aider`
- `OpenCode`

The strongest direct local competitor identified was `CCManager`. The strongest architectural precedent for parallel-agent workflows was `Claude Squad`.

### 2. MVP Layout Model

The team repeatedly chose a recursive split tree over a spreadsheet-like grid.

Why:

- it matches tmux mental models
- resize behavior is easier to reason about
- persistence is simpler
- collapse-on-close behavior is natural
- it avoids overcommitting to a more complex layout editor too early

The pane interaction model that emerged was:

- split horizontally or vertically
- drag dividers to resize
- double-click divider to reset ratio
- click or keyboard-navigate focus
- `Cmd+W` closes the focused pane

### 3. Runtime Model

The runtime direction settled on:

- one PTY-backed session per leaf pane
- `SwiftTerm` as the terminal surface
- SwiftUI as the app shell around that terminal surface
- process ownership outside view state
- normalized session lifecycle tracking in central app state

Repeated guidance in the conversations was to avoid:

- building a terminal renderer from scratch
- tying product behavior to incidental terminal output
- using title changes as a semantic signal

### 4. Orchestration Scope

The word `orchestrator` appeared early, but the conversations narrowed its meaning.

For MVP, `orchestrator` became:

- a role label
- a launch template
- a local session-management concept

It did not become:

- a cross-pane task graph
- a scheduling engine
- a provider abstraction layer with deep semantic automation
- a plugin-based control plane

This scope control was a recurring theme across multiple planning sessions.

### 5. Notification Contract

The eventual notification/attention model became intentionally small:

- terminal BEL is the attention signal
- BEL on an unfocused pane increments attention and leaves unread state
- BEL on a focused pane increments attention but does not leave unread state
- focusing a pane clears unread attention
- relaunch resets attention counters and unread state
- title changes update metadata only

The conversations explicitly rejected using:

- title changes as notification proxies
- sound playback assertions in tests
- terminal text scraping as the primary test surface

### 6. Testing Strategy

Over time, the repo settled on a strict testing posture:

- prefer unit tests for model and state logic
- prefer deterministic runtime injection points for terminal behavior
- use XCUITests only for app-shell flows that truly need them
- drive UI tests through explicit accessibility probes and test hooks
- skip UI tests when macOS does not expose the accessibility tree in the environment

The repo-level verification command was standardized to:

- `make test`

This policy was later codified in [AGENTS.md](../AGENTS.md) and [ARCHITECTURE.md](../ARCHITECTURE.md).

### 7. Parallel-Agent Workflow

Another recurring decision was that multiple agents should not share one checkout.

The conversations formalized:

- one Git worktree per agent
- one branch per worktree
- explicit ownership boundaries where possible
- merge or cherry-pick back into the main line after review

This became part of the documented repo workflow rather than an ad hoc recommendation.

## What Was Built Or Documented

Across the implementation-heavy sessions, the following major outcomes were described:

- a greenfield SwiftUI app shell for the mux
- split-tree pane models and workspace state
- `SwiftTerm`-backed session runtime integration
- pane focus, close, resize, and relaunch behaviors
- persistence for workspace layout and launch metadata
- deterministic runtime and UI-test hooks
- an Xcode project in addition to package-based development
- repo workflow guidance in `AGENTS.md` and `ARCHITECTURE.md`
- local install/signing flow documentation and scripting

Files repeatedly mentioned across the conversations include:

- `Sources/MuximumKit/App/WorkspaceStore.swift`
- `Sources/MuximumKit/Models/PaneModel.swift`
- `Sources/MuximumKit/Models/SessionModel.swift`
- `Sources/MuximumKit/Runtime/SessionRuntime.swift`
- `Sources/MuximumKit/Views/WorkspaceView.swift`
- `Sources/MuximumKit/Views/PaneTreeView.swift`
- `Sources/MuximumKit/Views/PaneLeafView.swift`
- `Tests/MuximumKitTests/MuximumKitTests.swift`
- `UITests/MuximumUITests/MuximumUITests.swift`
- `ARCHITECTURE.md`
- `AGENTS.md`
- `Scripts/verify-local.sh`
- `Scripts/install-local-app.sh`
- `docs/local-install.md`

## Notable Turning Points

### Competitive Research To MVP Narrowing

The first conversations cast a wide net: agent muxes, notification tools, Claude hooks, Copilot hooks, and market structure. That quickly turned into a narrower product stance: build a local-first multiplexer first, not a broad orchestration platform.

### Planning To Concrete Runtime

Multiple parallel planning threads explored UX, runtime, and orchestration separately. Those threads mostly converged rather than diverged, which reinforced the split-tree layout, PTY runtime, and lightweight-role model.

### Testability Over Flash

When UI quality and test reliability came up, the decisions consistently moved toward:

- stable accessibility identifiers
- deterministic launch/test modes
- explicit state assertions

rather than brittle assertions against rendered terminal contents.

### Workflow Hardening

Later sessions shifted from product design into operational quality:

- standard repo instructions
- worktree policy
- local install flow
- stricter test entrypoint rules

This marked the transition from prototype thinking to maintainable project workflow.

## Deferred Or Still Open

The conversation history leaves several items open or intentionally deferred:

- richer notification UX beyond the minimal BEL-driven unread model
- final implementation and coverage of attention-state behavior
- broader Claude/Copilot semantic event normalization
- more resilient UI testing in environments where AX exposure is inconsistent
- any true cross-agent orchestration beyond launch templates and role labels
- future sidebar/tab concepts and multi-workspace navigation

## Side Threads

Not every conversation was core product work. A few smaller threads covered:

- whether local macOS notifications require a paid Apple developer membership
- how to keep a locally installed app current with a low-friction signing flow
- whether a large Ollama model could exhaust unified memory on a 24 GB MacBook Pro
- image/screenshot interpretation in the middle of implementation work

These threads influenced operational decisions, but they were not primary drivers of the app architecture.

## Durable Takeaways

If someone needs the shortest durable readout from the conversation history, it is this:

1. Muximum is intended to be a native macOS SwiftUI terminal multiplexer for running multiple local coding-agent sessions in parallel.
2. The MVP is a tmux-style split-tree workspace, not a general orchestration platform.
3. `SwiftTerm` plus PTY-backed session management was the chosen runtime path.
4. BEL is the attention signal; title changes are metadata only.
5. Deterministic tests and explicit test hooks matter more than ambitious but flaky UI assertions.
6. One Git worktree per agent is the required parallel-workflow model.
7. The repo-standard verification command is `make test`.

## Related Documents

- [ARCHITECTURE.md](../ARCHITECTURE.md)
- [AGENTS.md](../AGENTS.md)
- [Local Install](./local-install.md)
- [Competitive Research](./competitition.md)
