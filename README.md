# omp-editor-stash

**`git stash` — but for the prompt you're typing.**

Press <kbd>Alt+S</kbd> (<kbd>Option+S</kbd> on macOS) to park your half-written prompt, fire off the quick question that just came up, then press <kbd>Alt+S</kbd> again and the draft is back in the editor. No clipboard juggling, no re-typing.

A tiny extension for [omp](https://github.com/can1357/oh-my-pi). Ported from the Editor Stash feature of [pi-powerline-footer](https://github.com/nicobailon/pi-powerline-footer) as a standalone package — no powerline footer required.

## Why

You're ten lines into a carefully worded prompt when you realize you need to ask the agent one quick thing first. Until now your options were: park the draft in a clipboard or scratch file, or lose it. `omp-editor-stash` turns that workflow into a single keystroke — the same reflex as `git stash` before a quick fix.

## Features

- **One-key stash toggle** — `Alt+S` stashes, restores, or updates the editor draft (truth table below)
- **Visible state** — a `stash` marker shows in the status line while a stash is active
- **Persisted stash history** — every stashed prompt is saved (up to 12 entries, most recent first) and survives restarts
- **History picker** — `Ctrl+Alt+H` or `/stash-history` to browse and re-insert past prompts (insert / replace / append)
- **Zero config** — install it, press `Alt+S`

## The stash toggle

| Editor has text | Stash exists | `Alt+S` does                                               |
| --------------- | ------------ | ---------------------------------------------------------- |
| yes             | no           | Stash the text, clear the editor — _“Text stashed”_        |
| no              | yes          | Restore the stashed text — _“Stash restored”_              |
| yes             | yes          | Update the stash with the current text — _“Stash updated”_ |
| no              | no           | _“Nothing to stash”_                                       |

## History picker

`Ctrl+Alt+H` or `/stash-history` opens a picker over your persisted history:

1. Select an entry (shown as a single-line preview, truncated to 72 columns)
2. If the editor is empty → **Insert**
3. If the editor has text → choose **Replace** or **Append** (or cancel)

## Install

```
omp plugin install git+https://github.com/soraliu/omp-editor-stash
```

Requires omp 19.2 or newer (the `@oh-my-pi/*` extension API).

## Keybindings & commands

| Input                         | Action                                                  |
| ----------------------------- | ------------------------------------------------------- |
| `Alt+S` (`Option+S` on macOS) | Stash toggle: stash / restore / update the editor draft |
| `Ctrl+Alt+H`                  | Open the stash history picker                           |
| `/stash-history`              | Open the stash history picker (command form)            |

## Data & behavior

- History file: `~/.omp/agent/editor-stash/stash-history.json`.
- The **active stash is session-local**: `/new`, `/resume`, or a restart clears it. Stashed prompts stay in history regardless.
- Uses the omp editor/UI extension API; only omp is supported.

## Development

```
bun install
bun run check   # tsc --noEmit + biome check
node dev.ts --no-session   # runs omp with this checkout loaded via -e
```

`dev.ts` moves an installed copy of the same package aside for the run so it is not loaded twice, and restores it afterwards.

## Credits

Editor stash behavior ported from [pi-powerline-footer](https://github.com/nicobailon/pi-powerline-footer) by nicobailon (MIT). Same license — see [LICENSE](LICENSE).
