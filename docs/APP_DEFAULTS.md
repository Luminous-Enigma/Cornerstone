# App defaults: themes and credit

**Applies to:** every app and every piece of work made under Cornerstone.
**Status:** In force since November 28, 2026, by the owner's decision.

## 1. Agent-ready, always

Restated so it can't be missed: every app and every piece of work follows the
[Baseline Rule](BASELINE_RULE.md). An AI agent must be able to use it fully: data files, a CLI,
CI checks, MCP (or AppFunctions on Android), and a skill plus agent docs. Work isn't finished
until a person, a command line, an automated check and an AI agent can all use it.

## 2. Themes come from Soul Mark Themes

Every app with a screen offers the
[Soul Mark Themes](https://github.com/Luminous-Enigma/Soul-Mark-Themes) suite as its theme
choice.

- **Settings has a Theme screen** using the Soul Mark layout: signature themes at the top,
  "Mark it with your own taste" below, About at the bottom.
- **Every Soul Mark theme that is ready** is offered (for example Solid Tones, Gradients, Neon,
  Glass), and new ones are added as they ship.
- **Use the Soul Mark engine, don't copy colors by hand.** The app calls the engine (or its
  exported CSS, JSON or design tokens), so the readability guard keeps every text at WCAG AA.
  Pin the version the app uses, and record where the copy came from.
- **Agents can choose themes too:** a theme is a data file, so the app's CLI, MCP tools or deep
  links can read and set it, the same as a person can.
- An app may add its own look on top, but never removes the Soul Mark choice.

## 3. Credit: Luminous Enigma

The copyright holder for everything made under Cornerstone is **Luminous Enigma**.

- Copyright line, in `LICENSE`, About screens and file headers that carry one:
  `Copyright (c) <year> Luminous Enigma`
- Repos without a license yet say: "All rights reserved by Luminous Enigma until a license is
  chosen."
- Keep the `Co-Authored-By` lines on commits. They record who helped write the code; they don't
  change who holds the copyright.
- Changing a license, adding a CLA, or claiming anything as "proprietary" needs the owner's
  go-ahead.

## Checklist for every app plan

```
## App defaults (per Cornerstone docs/APP_DEFAULTS.md)
- [ ] Agent-ready per the Baseline Rule checklist
- [ ] Settings → Theme offers every ready Soul Mark theme, through the engine; version pinned
- [ ] Theme readable and settable by agents (CLI / MCP / deep link)
- [ ] Copyright (c) <year> Luminous Enigma in LICENSE (or "all rights reserved" until chosen)
      and on the About screen
```
