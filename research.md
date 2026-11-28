# Kiroween 2025 winner research

The 2025 winners offer several models for a technical 2026 entry. InteractionKit made reusable software and its Kiro workflow easy to inspect. UnitSet made a technically complex process visible through a single user workflow. WorldNotes turned 3D scenes into something people could edit and share. Faxi started with a concrete constraint imposed by the people it served.

## Verified awards

The awards below come from the badges on the individual Devpost entries. Product capabilities and development outcomes come from the teams' submissions unless otherwise noted.

| Award | Project | What the entry demonstrated |
| --- | --- | --- |
| 1st overall | [InteractionKit](https://devpost.com/software/kiro-interactionkit) | A Python and MediaPipe toolkit for webcam gesture input, demonstrated with a pumpkin-slicing math game and a hands-free lightboard. |
| 2nd overall | [UnitSet](https://devpost.com/software/unitset) | A design canvas that turns sketches and references into runnable interfaces, with live sandboxes and a visual editor. |
| 3rd overall | [SpookBnB](https://devpost.com/software/spookbnb-when-dark-mode-gets-truly-dark) | A vacation rental page whose dark mode turns familiar page elements into a flashlight-guided escape room. |
| Best Resurrection and Influencer Judges' Choice | [Faxi](https://devpost.com/software/faxi-16iecy) | A bridge from handwritten faxes to online services, including a two-way fax and email workflow for older adults in Japan. |
| Best Frankenstein | [RumorNet](https://devpost.com/software/rumornet) | Multilingual analysis that pairs signals from individual posts with network patterns such as echo chambers and possible coordination. |
| Best Skeleton Crew and Most Creative | [Impulse Kit](https://devpost.com/software/impulse-kit) | A shared reaction-training engine with distinct examples for drink choices, grammatical gender, and trading patterns. |
| Best Costume Contest | [Seance](https://devpost.com/software/seance) | An interactive folklore and history map with a page-turning book and questions that control progression. |
| Best Startup Project | [Splat-n-Treat / WorldNotes](https://devpost.com/software/splat-n-treat) | A browser editor for placing notes and objects inside 3D scenes, then publishing a link to a read-only viewer. |

[Devpost winner announcement](https://kiroween-2025.devpost.com/updates/39514-and-the-winner-is)

## What to learn from the projects

**InteractionKit made its Kiro usage inspectable.** The repository contains separate specs for both example apps, architecture and testing steering, and an MCP configuration. Its hand gesture hook responds to a file edit by asking Kiro to update the controller, test harness, and documentation. This gives a reviewer a specific repetitive task to inspect. The team reports using Context7 to check MediaPipe and Pygame details. [Repository](https://github.com/Harpita-P/Kiro-InteractionKit) · [Hook](https://github.com/Harpita-P/Kiro-InteractionKit/blob/main/.kiro/hooks/auto-integrate-hand-gesture.kiro.hook) · [Demo](https://www.youtube.com/watch?v=FHMdbhIxMt4)

**WorldNotes made a technical result shareable.** The editor can place notes in a Gaussian splat scene and publish a link. Someone else can open that link and inspect the notes in a read-only viewer. The committed Kiro spec separates shared rendering and scene management from the capabilities of each app. The award establishes competition recognition. The sources reviewed here do not establish adoption or revenue. [Architecture spec](https://github.com/yosun/worldnotes/blob/main/.kiro/specs/worldnotes-architecture/requirements.md) · [Demo](https://www.youtube.com/watch?v=QJFAIPCnAI4)

**Faxi turned a user constraint into a design constraint.** The entrant describes a Kiro requirement that a person could circle an option on a fax and complete the action through that same interface. That made confirmation and fallback behavior part of the architecture. The user could see a result arrive through the device that started the request. [Submission](https://devpost.com/software/faxi-16iecy) · [Demo](https://www.youtube.com/watch?v=P815zFoZgEY)

**UnitSet showed a complete transformation.** A sketch becomes a running interface, which can then be edited on the canvas. Its entrant also reported that depleted API credits affected testing. A hosted demo should make the core flow repeatable and expose dependency failures clearly. [Submission](https://devpost.com/software/unitset) · [Testing update](https://devpost.com/software/unitset/updates/724989)

**Impulse Kit showed that a reusable foundation can be small.** The repository separates the core template from three examples. The submission describes using Kiro to specify shared timing, state, scoring, and reaction logic before adapting it to several domains. [Repository](https://github.com/nightowl2626/go-no-go)

## Implications for a technical 2026 entry

- Pick an engineering problem whose output a judge can check. A demo could show which source rows changed a report, where an event stops validating, or how two offline replicas resolve a conflict.
- Demonstrate a complete workflow with a concrete input, visible result, and a way to verify that result. A small example with a known expected outcome makes the mechanism easier to assess.
- Use Kiro specs for one important behavior and its edge cases. Add a hook or other integration when it automates a task that actually recurs. Keep the relevant files and evidence in the public repository.
- Use the prior entries as references for scope, presentation, and engineering technique. The 2026 project must be new and built during the current submission period.

These are project selection criteria. The project, category, and stack are still open. [2026 Official Rules](https://kiroween.devpost.com/rules)
