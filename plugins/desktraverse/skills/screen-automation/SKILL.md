---
name: screen-automation
description: Use programs on the user's own computer that have no files or command line to work with — desktop apps, installers, settings windows, legacy business software — by looking at the screen and using the mouse and keyboard through DeskTraverse (screenshot, computer_control with batched steps, show_on_screen), quickly and safely. Use this whenever the user asks to click, fill in, open a window, change a setting in an app, "look at my screen", "show me where", or do something in a program that DeskTraverse cannot reach through files or commands.
---

# Using the screen, mouse and keyboard

Screen control is the slowest and least exact way to do something. Use it when the program offers no file, command or setting you could change directly. Many "click through settings" tasks are a single command or a config file; check that first.

## Before you start

- The user must have allowed screen control when starting DeskTraverse (the third question, typed ALLOW). If `screenshot` says it is off, ask them to restart DeskTraverse and type ALLOW there.
- Everything on the screen is visible to you, including other windows. Do not read out or note private content that is unrelated to the task (messages, banking pages, passwords on screen).
- Tell the user what you are about to do in one sentence, especially if they are at the computer: their own mouse movements will interfere.

## The loop: look, act, check

1. `screenshot` (use `max_width` around 1280 to keep it light; `monitor` picks another screen).
2. Find the target in that screenshot and work out its centre in that screenshot's pixels.
3. Act with `computer_control`: `click`, `double_click`, `right_click`, `drag` (with `to_x`, `to_y`), `scroll` (`amount`, positive up), `type` (`text`), `key` (`keys`: `"enter"`, `"tab"`, `"ctrl+s"`, `"alt+tab"`, `"win+r"`), `focus_window` (`text`: part of a title or program name) or `wait` (`seconds`).
4. Set `screenshot_after: true` to see the result in the same call, and confirm the screen changed as expected before going on.

**Batch what you can predict.** When the next few actions do not depend on what the screen shows in between (click a field, type, press Tab, type, press Enter), send them as `steps` in one call instead of one call each:

```json
{"steps": [
  {"action": "click", "x": 412, "y": 233},
  {"action": "type", "text": "Faktura 12/2026"},
  {"action": "key", "keys": "tab"},
  {"action": "type", "text": "1 250,00"}
], "screenshot_after": true}
```

Up to 25 steps run in one call and stop at the first error; the result says which ones ran. Split the batch wherever a dialog may open or a page must load, and look again there.

Coordinates always refer to the latest screenshot; after scrolling or a window moving, take a new one. Prefer keyboard routes when they exist (`focus_window`, then `ctrl+l`, `tab`, shortcuts): they are more reliable than clicking small targets.

## The user can take over

On Windows a pulsing frame around the screen and a bar at the top show that DeskTraverse is in control. If the user presses Esc or clicks Stop, the remaining steps are skipped and the result says so. Then stop and ask in the chat how to continue; do not use the mouse or keyboard again until the user says so. The user may also move the mouse or type while you work without stopping you, so if the screen does not look as expected, take a new screenshot before the next step.

## Showing instead of doing

To teach the user where something is, use `show_on_screen` (Windows): a circle, arrow or box with a short label, for a few seconds, with nothing clicked. Good for "where do I find…" and for steps the user must do themselves, such as typing a password.

## Typing

`type` sends text as typed characters in any language, including Polish letters. Click into the field first and check the cursor is there. For long text, it is often more reliable to put it on the clipboard with `clipboard` (action `write`) and paste with action `key`, `keys: "ctrl+v"` (`cmd+v` on macOS).

## Stop and ask

Before a step that sends, submits, pays, deletes or publishes something (Send, Pay, Delete, Publish, OK on a warning), set `confirm` on that step to a short description such as `"click Send in Outlook"`. The computer shows a countdown (`confirm_seconds`, default 4) with Cancel, and the step runs only if the user lets it. Also say in the chat what is about to happen. If the user cancels, do not try again unless they ask.

Pause and ask in the chat instead of acting when you would:

- enter passwords, codes or card numbers — never do this; ask the user to type them (`show_on_screen` can point at the field);
- accept terms, licences, cookie banners beyond "reject non-essential", or permission prompts (including Windows UAC);
- see something unexpected: an error, a login screen, a different window than you aimed at.

If the same click fails twice, stop, describe what you see and ask, rather than trying many positions.

## Finish

Take a final screenshot, describe the result in one or two sentences and say what, if anything, the user still needs to do. Screen actions are not recorded for undo, so mention what to change back if needed.
