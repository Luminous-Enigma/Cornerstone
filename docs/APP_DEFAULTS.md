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
- **Full settings, not a sample:** each family offers every setting and ability the Soul Mark
  standard lists (Soul-Mark-Themes `docs/STANDARD.md`), in the same order and words. A first
  install or an update isn't done until the app passes that checklist.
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

## 4. Live refresh: screens update by themselves

**In force since November 30, 2026, by the owner's decision** ("it needs to be a permanent aspect
of all our apps from now on").

When an app's data changes, whoever changed it (an AI agent through MCP or the CLI, another app,
another device, a background job), every screen showing that data updates by itself, within
seconds, with no manual refresh.

- **The server says when something changed.** It offers a change signal the app can wait on:
  a held request that answers the moment anything changes (for example
  `GET /api/changes?since=<stamp>&wait=50`), or a push. Not a timer every few minutes.
- **The app reloads only what moved** (the list, the open item, a job's status), and shows a short,
  quiet "Updated".
- **Never overwrite what the person is typing.** If the text they are editing changes elsewhere,
  keep their words and offer the new version.
- **Pause in the background, look again on return.** Stop waiting while the app is hidden, and
  check at once when it comes back.
- **Offline is not an error.** Keep trying, a little slower each time, and say once that it can't
  reach the server.
- **Agents count.** An agent's change must reach the person's screen as fast as their own tap does;
  it is the main reason this rule exists.

## 5. Settings pages: a pinned header

Every settings page keeps its header pinned at the top while the page scrolls (owner, 2 Dec 2026):
a back arrow on the left (on every page below the first) and the page's name beside it. Where you
are and the way back stay in reach and in sight. The header takes the theme's top-bar look (on
Soul Mark: Glass, the same glass as the bars).

This holds for every menu, not only Settings (owner, 5 Dec 2026): any page that scrolls, at any
depth, including menus laid over a game or a player, keeps its name and its way back (Back, or
Back to the game) pinned at the top while the rest scrolls under it.

Why (owner, 9 Dec 2026): "so the user can always know exactly where they're at. Ease of
Navigation through the app. Core principle for quality apps." The header floats over the page;
it never scrolls away with it.

## 6. An event log and watcher

**In force since December 27, 2026, by the owner's decision.** Every app, new and existing, writes
down what it does and watches itself for crashes, freezes, stuck steps and screens that say
something untrue, so a problem can be seen after the fact instead of guessed at. What to log, what
never to log, and how to prove it works: [`EVENT_LOG.md`](EVENT_LOG.md).

## Checklist for every app plan

```
## App defaults (per Cornerstone docs/APP_DEFAULTS.md)
- [ ] Agent-ready per the Baseline Rule checklist
- [ ] Settings → Theme offers every ready Soul Mark theme, through the engine; version pinned
- [ ] Soul Mark passes the standard's checklist (Soul-Mark-Themes docs/STANDARD.md) for every family
- [ ] Theme readable and settable by agents (CLI / MCP / deep link)
- [ ] Live refresh: screens update by themselves when the data changes, an agent's change included
- [ ] Every menu page, at any depth: back and page name pinned at the top while scrolling
- [ ] Event log and watcher per docs/EVENT_LOG.md, its checklist done; the six planted failures caught
- [ ] Copyright (c) <year> Luminous Enigma in LICENSE (or "all rights reserved" until chosen)
      and on the About screen
```
