# The event log: every app can say what went wrong

**Applies to:** every app made under Cornerstone, new and existing, on every platform.
**Status:** In force since December 27, 2026, by the owner's decision: "Every app we create and
every app that we've already made gets this ... an event logger, an event watcher that watches
everything. That way we can always go ahead and see what the problem was."

> When something goes wrong, the app already knows what happened, in order, and can show it.
> Nobody has to make it happen again to find out why.

Two parts. The **logger** writes down what the app does. The **watcher** notices what the app
can't report about itself: that it crashed, froze, got stuck, or is showing something untrue.

## 1. The logger: what is written down

| Kind            | Examples                                                                                |
|-----------------|-----------------------------------------------------------------------------------------|
| Start and stop  | Each start, the version and build, why the last run ended                               |
| What was tapped | Which control or menu item, by its code name; never what was typed                      |
| State changes   | On to off, paused, signed in, full screen; always from what, to what, and why           |
| Steps of a job  | Started, finished or failed, and how long it took: a download, a decode, a save, a sync |
| Outside calls   | Which service, the status code, how long, whether it was tried again                    |
| Permissions     | Asked, granted, refused; a service the system connected, disconnected or stopped        |
| Agent actions   | Which tool an AI agent called, its effect, and whether a person approved it             |
| Errors          | Every caught error too, not only the ones that end the app: its kind and place in code  |

- **No silent failure.** Code that catches an error and carries on logs it. An empty `catch` is a
  bug.
- **One format:** one JSON object per line, matching
  [`templates/event-log.schema.json`](../templates/event-log.schema.json). A line has the time, a
  steady clock (so a changed phone clock can't scramble the order), the run it belongs to, its
  number in that run, the build, the level, the area, a stable event code, and small details.
- **Event codes are stable and listed.** They live in one file in the repo, each with a sentence in
  plain words. The app's screen shows the sentence; a script or an AI agent reads the code.

## 2. The watcher: what the app can't report about itself

| It watches for           | How it knows                                                                                                                                                                                  |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| A crash                  | A last-chance handler writes the event before the app closes                                                                                                                                  |
| A stop it never saw      | On the next start, it asks the system why the last run ended (native crash, low memory, frozen, stopped by the person). No clean ending and no answer is logged as "ended without saying why" |
| A freeze                 | The main thread hasn't answered for 2 seconds: logged with where it was stuck                                                                                                                 |
| A step that never ends   | Every long step states its limit when it starts; past it, "stuck" is logged                                                                                                                   |
| A screen that isn't true | What a screen, button or notification says is compared with the real state, at every start and every change; a mismatch is logged and put right                                               |
| Parts that went missing  | A service, helper process or connection the app relies on is gone                                                                                                                             |

## 3. It survives what it records

- Warnings, errors and the last events before a crash are on disk before the app closes.
- Kept small by itself: at most 2 MB and 14 days, oldest out first. It never fills a device.
- Never in the way: logging can't crash the app, block the screen, or slow a job a person would
  notice. If the log can't be written, the app carries on.

## 4. Privacy: what happened, never what was in it

The log is for finding faults. It must be safe to send to someone.

- **Never logged:** text from a screen, messages, documents, names, contacts, searches, addresses of
  pages, file names, location, pictures, sound, keys, tokens or passwords. An error's own message
  is left out as well, because it can quote any of these: its kind and place in the code are
  enough.
- **The code makes it hard to get wrong.** Details accept only numbers, yes/no, and codes from a
  fixed list. There is no way to pass free text to the logger.
- **It stays on the device.** Sending it is always the person's own tap, after seeing it.

## 5. Everyone can read it

- **A person:** Settings → Event log, newest first, in plain words. The latest problem is at the
  top with what led up to it. It can be filtered, updates by itself, and is cleared or shared with
  one tap. After a crash, the next start says so and links there.
- **A command line:** the exported file is plain JSON Lines; the app's CLI reads and filters it
  (`log --level error --json`), where the app has a CLI.
- **An automated check:** CI validates the examples and the events the tests produce against the
  schema.
- **An AI agent:** a read-only action returns recent events (effect `READ`), through the doors the
  app already has, only if the person has turned those on.

## 6. Checks that prove it works

Each is tested by planting the failure, per
[Checks that really catch things](BASELINE_RULE.md#checks-that-really-catch-things):

1. **Plant a crash:** the next start shows it, with its place in the code and the events before it.
2. **Plant a freeze** and **a step that never ends:** both are logged within their limits.
3. **Plant a wrong button** (state off, button says "Turn off"): logged and corrected.
4. **Plant private text** in an error message and on a screen: a search of the log finds none of it.
5. **Fill the log:** it stays under its limit, and the newest events are the ones kept.
6. **Break the disk:** the app works on when the log can't be written.

## Existing apps

An app that doesn't have this yet gets it with its next piece of work, before any new feature. An
app nobody is working on gets it as an update of its own.

## Checklist

```
## Event log (per Cornerstone docs/EVENT_LOG.md)
- [ ] Logger: starts, taps, state changes, job steps, outside calls, permissions, agent actions, every caught error
- [ ] Watcher: crash, unseen stop, freeze, stuck step, untrue screen, missing part
- [ ] On disk before a crash closes the app; at most 2 MB and 14 days; never blocks or breaks the app
- [ ] Privacy: numbers, yes/no and listed codes only; stays on the device until the person sends it
- [ ] Settings → Event log: plain words, latest problem first, filter, share, clear, updates by itself
- [ ] Events match the schema; event codes listed in one file; an agent can read it (READ)
- [ ] The six planted failures are all caught in CI
```
