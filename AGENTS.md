# Codex instructions

Develop the Tower Defense game in large, cohesive batches. Inspect index.html before changing it; preserve existing mechanics and saved progress. The published file may be older than the user's latest local version: confirm the baseline before substantial edits.

## Priorities
- Complete large-number arithmetic, combat integration, economy balance, dungeon isolation, and performance optimization before adding new systems.
- Keep the mobile interface compact, with map-only pinch zoom and hero-follow camera. Optimize for iPhone Safari, battery use and large battles.
- Preserve wave rewards, creator mode restrictions, and checkpoint saves.
- Keep GitHub Pages deployment working with a standalone index.html.

## Workflow
- Work through multiple related stages in one task, fixing discovered regressions before stopping.
- Use a separate development branch and pull request for substantive changes; do not overwrite newer user work.
- Run JavaScript syntax checks, automated arithmetic/economy/save tests and browser smoke tests where available. Add reproducible tests for fixes.
- Report actual test results, limitations, and remaining work. Never claim iPhone testing or performance improvements without evidence.
- Do not publish untested changes automatically or run indefinitely.
