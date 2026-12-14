# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this mod is

"The Macedonian: Rise of the Usurper" (module id `TheMacedonian`) is a Mount & Blade II: Bannerlord
gameplay-mechanics mod, not a culture/faction overhaul despite the name. Inspired by Basil I of
Byzantium, it adds a parallel "usurpation" path to power: become the ruler's Right Hand (Royal
Protector), build a hidden conspiracy among lords, assassinate the ruler or a rival via one of
several methods (poison, hunting accident, midnight dagger, duel provocation), optionally frame
someone else for it, then manage Legitimacy and Suspicion after taking the throne.

## How src/ maps to the design

- `src/SubModule.cs` - entry point (`TheMacedonian.SubModule : MBSubModuleBase`). Initializes Harmony
  (`com.macedonian.usurper`) in `OnSubModuleLoad`, registers the campaign behavior in `OnGameStart`.
- `src/Behaviors/MacedonianBehavior.cs` - the single `CampaignBehaviorBase` (~2100 lines) holding nearly
  all game-facing logic: save/load (`SyncData`), Right Hand progression, conspiracy/coup-strength
  tracking, suspicion decay, rivalry scoring, intrigue game-menu wiring, dialog flows, and
  post-coronation legitimacy management.
- `src/Models/UsurpationModel.cs` - pure probability/calculation engine (success chances, detection,
  leak risk, legitimacy deltas) consumed by the behavior. Keep RNG/formula logic here, not in the
  behavior, to match the existing split.
- `src/Models/IntrigueModels.cs` - enums and small data/record types shared across the mod
  (`AssassinationMethod`, `SuspicionLevel`, `ClanIntrigueData`, `PlotRecord`, etc.).
- `src/Models/BannerlordHelpers.cs` - version-safe wrappers around TaleWorlds APIs (trait access, clan
  strength, math clamps) so call sites don't touch fragile native APIs directly.
- `src/Patches/IntriguePatches.cs` - Harmony patches intercepting native game events (hero death,
  relation changes) that the behavior can't reach through normal campaign event hooks.
- `src/Settings/MCMSettings.cs` - Mod Configuration Menu (MCM) settings schema (difficulty modifiers,
  feature toggles, notification options); MCM is an optional runtime dependency.
- `src/API_REFERENCE.md` - verified TaleWorlds API signatures the team has already confirmed; check
  here before guessing at an API shape.

## Where to look for design intent

Don't duplicate game-design content into this file or into code comments — go to the source docs:

- `DESIGN_DOC.md` - the authoritative mechanic spec: formulas, requirements/thresholds, UI plans, and
  the phased roadmap (v0.1-v1.0). Check this first when implementing or changing a system's rules.
- `WIKI.md` - the player-facing manual for the *current implemented* behavior (step-by-step
  walkthroughs, actual cooldowns/levels, troubleshooting, version history). Check this to see what's
  actually shipped versus what DESIGN_DOC.md merely envisions; the two can and do diverge.
- `README.md` - high-level pitch and current release status only.

## Build & deploy

Standard Bannerlord workflow, confirmed by this repo's own files:

- Open `src/TheMacedonian.csproj` (target framework `net472`, C# 9, nullable enabled) in Visual
  Studio 2022, or build via `dotnet build`/`msbuild`.
- `OutputPath` is hardcoded to `..\bin\Win64_Shipping_Client\` (relative to `src/`), so a normal build
  drops `TheMacedonian.dll` + `.pdb` straight into `bin/Win64_Shipping_Client/` at the repo root —
  no manual copy step.
- The csproj references TaleWorlds DLLs via a `$(GameFolder)` MSBuild property currently hardcoded to
  a local Steam path; update that property (not individual `HintPath`s) if building on a different
  machine.
- Dependencies are NuGet packages: `Lib.Harmony 2.2.2` and `Bannerlord.MCM 5.*` (compile-only). There
  is no ButterLib dependency in this mod, unlike some sibling repos — don't assume it's present.
- `SubModule.xml` declares module id `TheMacedonian`, depends on `Native`, `SandBoxCore`, `Sandbox`,
  and optionally `StoryMode`; `SubModuleClassType` must stay in sync with the `SubModule` class's
  namespace if either is renamed.
- To test in-game: copy/symlink the whole mod folder (containing `SubModule.xml` and `bin/`) into
  `Mount & Blade II Bannerlord\Modules\`, then enable it in the launcher.

## Changelog convention

`CHANGELOG.md` follows Keep-a-Changelog style: `## [X.Y.Z] - YYYY-MM-DD - <Release Name>` sections
with `### Added` / `### Changed` / `### Fixed` / `### Technical` subsections, plus a running
`### Known Limitations` list with strikethrough items once a limitation is resolved. Version bumps
correspond to roadmap milestones from `DESIGN_DOC.md` §6 (e.g. 0.2.0 = full dialog/menu
implementation, 0.3.0 = Right Hand release) rather than to every commit — add an entry per
notable feature/release, not per code change.
