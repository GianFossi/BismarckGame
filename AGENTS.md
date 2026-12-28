# AGENTS.md

<!-- BEGIN MANAGED DEVELOPMENT STANDARD -->
Common development standard **2.0.0**. Conversation in Italian; source code,
comments, documentation and commit messages in English.

Read the following local snapshots before editing, as applicable to the solution:

- [CSHARP_GUIDELINES.md](.ai/common-standard/CSHARP_GUIDELINES.md)
- [DEVELOPMENT_STANDARD.md](.ai/common-standard/DEVELOPMENT_STANDARD.md)
- [ENGINEERING_STANDARD.md](.ai/common-standard/ENGINEERING_STANDARD.md)
- [FSHARP_GUIDELINES.md](.ai/common-standard/FSHARP_GUIDELINES.md)
- [PYTHON_GUIDELINES.md](.ai/common-standard/PYTHON_GUIDELINES.md)
- [TESTING_STANDARD.md](.ai/common-standard/TESTING_STANDARD.md)

Read and preserve the repository-specific instructions below, any existing
nested AGENTS.md files and the project profile/memory. Concrete local paths,
commands, units and documented project exceptions take precedence over generic
examples. Escalate substantive conflicts; never silently change local contracts.
The common standard does not mandate versioned application persistence or migrations.
Do not edit the managed snapshots manually. All standards maintenance commits
must include `[skip ci]`. The marker identifies generated instructions only.
<!-- END MANAGED DEVELOPMENT STANDARD -->

## 13. Repository-specific instructions

The existing project instructions below remain applicable. Their concrete paths, commands, domain units and documented project exceptions take precedence over generic examples. Do not silently resolve substantive conflicts. Game rules and their cited sources apply instead of engineering standards; preserve existing result contracts unless a migration is approved.

Last synchronized: 2026-08-06

# AGENTS.md



Generic instructions for AI coding agents (OpenAI Codex, and any tool
that reads `AGENTS.md`) working in this repository. See also
`.ai/CLAUDE.md`, `.ai/GEMINI.md`, and `.github/copilot-instructions.md`
— this file and those are kept in sync in spirit; if they ever visibly
disagree, `.ai/PROJECT_MEMORY.md` has the most recent decision.

## Project summary

F# engine implementing the *Bismarck* (Avalon Hill, 1978/79) board
wargame's Basic Game rules, transcribed from photographs of the physical
components. No clean digital rules source exists — every non-obvious
number or mechanic in this codebase should trace back to a cited rule
number or photographed component in a nearby comment.

## Setup

```
dotnet restore BismarckGame.sln
dotnet build BismarckGame.sln
```

The current branch builds and tests under .NET 10; still verify after
every meaningful change because F# offside/indentation regressions can
appear during edits.

## Test

```
dotnet test BismarckGame.Tests/BismarckGame.Tests.fsproj
```

Add tests alongside any change to `BismarckGame.Core/Update.fs` or
`BismarckGame.Core/Tables/*.fs` — see `BismarckGame.Tests/TablesTests.fs`
for the pattern of pinning specific printed table values so future edits
can't silently break them.

## Code map

- `BismarckGame.Core/Update.fs` — the only place rules are enforced
  (`Command -> GameState -> Result<GameState, string>`).
- `BismarckGame.Core/Tables/` — transcribed printed-chart data, pure
  lookups only, no state mutation.
- `BismarckGame.Core/Scenarios/BismarckBasicGame.fs` — the one concrete
  scenario's data; the engine itself must stay scenario-agnostic (see
  `Scenario.fs`'s `ScenarioDefinition`).
- `BismarckGame.Core/Configuration.fs` — typed runtime options and
   storage/XML configuration values.
- `BismarckGame.Core/Simulation.fs` — full-turn automatic command
   simulation helpers used by tests/harness.
- `BismarckGame.Core/PlayerView.fs` — the hidden-information projection;
  a real client renders from this, never from raw `GameState`.
- `BismarckGame.Console/Program.fs` — a debugging harness, not a UI.
- `BismarckGame.Console/Persistence.fs` — XML persistence helpers for
   options/config/search-map/game-status.
- `BismarckGame.Console/EventLogger.fs` — optional XML event logger for
   command and movement traces.

## Rules for changes

1. Cite a source (rule number / photographed component) for any new
   game data; mark uncertain values as uncertain in the comment.
2. Every public type/module/function needs an English
   `/// <summary>...</summary>` doc comment.
3. Prefer `Result<'T, string>` over exceptions in anything reachable
   from `Update.update`.
4. Update `README.md`'s TODO list and `.ai/PROJECT_MEMORY.md` when you
   resolve, discover, or deliberately simplify something rules-related.
5. Read `.ai/PROJECT_MEMORY.md` before assuming a design choice is
   arbitrary — most aren't.
