---
name: screen-automation
description: Use programs on the user's own computer that have no files or command line to work with — desktop apps, installers, settings windows, legacy business software — by looking at the screen and using the mouse and keyboard through DeskTraverse (screenshot and computer_control), safely and step by step. Use this whenever the user asks to click, fill in, open a window, change a setting in an app, "look at my screen", or do something in a program that DeskTraverse cannot reach through files or commands.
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
3. One `computer_control` action: `click`, `double_click`, `right_click`, `drag` (with `to_x`, `to_y`), `scroll` (`amount`, positive up), `type` (`text`), `key` (`keys`: `"enter"`, `"tab"`, `"ctrl+s"`, `"alt+tab"`, `"win+r"`), `focus_window` (`text`: part of a title or program name) or `wait` (`seconds`).
4. Set `screenshot_after: true` to see the result in the same call, and confirm the screen changed as expected before the next step.

Coordinates always refer to the latest screenshot; after scrolling or a window moving, take a new one. Prefer keyboard routes when they exist (`focus_window`, then `ctrl+l`, `tab`, shortcuts): they are more reliable than clicking small targets.

## Typing

`type` sends text as typed characters in any language, including Polish letters. Click into the field first and check the cursor is there. For long text, it is often more reliable to put it on the clipboard with `clipboard` (action `write`) and paste with action `key`, `keys: "ctrl+v"` (`cmd+v` on macOS).

## Stop and ask

Pause and ask the user before you:

- click anything that sends, submits, pays, buys, deletes, publishes or confirms (Send, Pay, Delete, OK on a warning);
- enter passwords, codes or card numbers — never do this; ask the user to type them;
- accept terms, licences, cookie banners beyond "reject non-essential", or permission prompts (including Windows UAC);
- see something unexpected: an error, a login screen, a different window than you aimed at.

If the same click fails twice, stop, describe what you see and ask, rather than trying many positions.

## Finish

Take a final screenshot, describe the result in one or two sentences and say what, if anything, the user still needs to do. Screen actions are not recorded for undo, so mention what to change back if needed.
