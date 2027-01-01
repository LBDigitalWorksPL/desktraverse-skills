---
name: first-run-help
description: Help a person start using DeskTraverse and fix connection problems — install and start the agent on Windows, macOS or Linux, approve the session, connect a second computer, and diagnose "computer offline", "no tools", sign-in failures, antivirus warnings, consents for windows and screen, the browser extension, and plan limits. Use this whenever the user has just connected DeskTraverse, says hello, asks what DeskTraverse can do or how to set it up, or when DeskTraverse tools fail with offline, not signed in, access off or limit messages.
---

# Getting DeskTraverse working

## A new user

1. Call `get_setup_instructions`. It returns the guide for this account: the install command for each system, which computers are online, and example requests.
2. Show the text in full, keeping the numbered steps and the commands unchanged, with commands in code blocks so they can be copied.
3. Wait. The user has to run the installer and start a session on the computer (Windows: Start session on the DeskTraverse capsule at the top of the screen; macOS and Linux: Start session in the DeskTraverse window that opens in the browser, or YES in the terminal if it asks there). Do not call other tools until they say it is running.
4. When they are back, try one harmless call (`get_system_info` or `list_directory` on their home folder) and then suggest two or three first tasks that fit what they said they want, for example from `get_prompts`.

## What the user sees on the computer when starting

**Windows:** DeskTraverse has no window. A small capsule appears at the top of the screen and shows everything: sign-in, updates, starting a session, what the assistant is doing (with Stop), and questions before risky steps.

1. **Start session** on the capsule — nothing works without it.
2. Two optional tick boxes next to it: **windows and clipboard** (needed for `list_windows` and `clipboard`) and **screen, mouse and keyboard** (needed for `screenshot` and `computer_control`).
3. Click the capsule to open it: **Activity** lists what was done and has End session; **Access** shows the folders and apps the assistant may use, with switches for the terminal, for connections to other computers (on, ask each time, off) and for read-only mode. The capsule can be hidden with its minus button; a small tab stays at the top edge.

**macOS and Linux:** the terminal window stays open, and DeskTraverse opens a small window in the browser with the same capsule: Start session with the two tick boxes, what the assistant is doing (with Stop), questions before risky steps, and the Activity and Access views. During a session its Access view can only narrow access; allowing more is done before a session starts. If that window cannot open (no desktop, or started with `--console`), the terminal asks three questions instead:

1. **Start this session? Type YES** — nothing works without it.
2. **Allow windows and clipboard? Type ALLOW** (optional).
3. **Allow screen, mouse and keyboard control? Type ALLOW** (optional).

A session lasts until the user ends it (End session on the capsule, or closing the window on macOS and Linux), the computer sleeps, or 12 hours pass. Settings changed on the website (allowed folders, allowed or blocked programs, read-only mode) are shown on the computer at the next start and apply only after the user confirms them there. On Windows the user can also change them directly in the Access view of the capsule.

## The browser extension (optional)

For websites in the user's own Chrome or Edge. Give these steps in order when they want it, or when a browser tool says the extension is missing or off:

1. DeskTraverse must be installed on the same computer and started once.
2. Open https://mcp.lbdigitalworks.pl/browser and press Add to Chrome (in Edge the same page works, with Get).
3. Pin it: puzzle-piece icon in the toolbar, then the pin next to DeskTraverse.
4. Click the DeskTraverse icon, press **Turn on** and allow access to websites when the browser asks. It is off until then.
5. Start the session with both boxes ticked: **Also: window titles and the clipboard** (needed to list tabs) and **Also: see the screen, use the mouse and keyboard** (needed to read pages, click and type). If a session is already running without them, end it and start a new one.

## Problems and fixes

| Symptom | Likely cause | What to tell the user |
| --- | --- | --- |
| "No computer is online" / offline | Agent not running, window closed, computer asleep, no internet | Start DeskTraverse again (desktop shortcut or the command from `get_setup_instructions`) and start a session (Start session on the capsule, or in the DeskTraverse window in the browser on macOS and Linux) |
| Tools work on the wrong computer | Several computers on the account | `list_my_devices`, then name the computer in each request |
| "Window and clipboard access is off" or "Screen … control is off" | Optional consent not given this session | End the session and start a new one with that consent (tick box next to Start session; ALLOW when the terminal asks) |
| "… is not in allowedCommands" / "in blockedCommands" / outside allowed folders / read-only | A safety setting the user chose | Explain which setting blocked it; the user can change it in the Access view of the capsule (Windows) or on the DeskTraverse website and confirm on the computer. The same goes for "turned the terminal off" and "connections to other computers". Do not work around it |
| The AI app says to sign in again, or every tool fails at once | The app's sign-in expired | Reconnect DeskTraverse in the app's connector settings and sign in |
| Windows Security or antivirus blocked a screenshot or a click | Old agent version | Update: restart DeskTraverse and accept the update offered at start |
| The free tool calls are used up | 2,000 tool calls this month used (`get_usage`) | They renew on the 1st of next month, or upgrade on the DeskTraverse website |
| On macOS or Linux nothing opens after installing | The installer does not start DeskTraverse there | Run `~/.local/bin/desktraverse` in a terminal and keep it open |

If none of these fit, ask the user for the last lines shown in the DeskTraverse window on the computer and the exact error from the tool, and point them to https://mcp.lbdigitalworks.pl/support.

## Another computer

The same account can connect up to 5 computers. Run the installer on the new computer and sign in with the same account; it then appears in `list_my_devices` under its own name.
