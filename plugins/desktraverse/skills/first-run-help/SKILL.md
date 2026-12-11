---
name: first-run-help
description: Help a person start using DeskTraverse and fix connection problems — install and start the agent on Windows, macOS or Linux, approve the session, connect a second computer, and diagnose "computer offline", "no tools", sign-in failures, antivirus warnings, consents for windows and screen, and plan limits. Use this whenever the user has just connected DeskTraverse, says hello, asks what DeskTraverse can do or how to set it up, or when DeskTraverse tools fail with offline, not signed in, access off or limit messages.
---

# Getting DeskTraverse working

## A new user

1. Call `get_setup_instructions`. It returns the guide for this account: the install command for each system, which computers are online, and example requests.
2. Show the text in full, keeping the numbered steps and the commands unchanged, with commands in code blocks so they can be copied.
3. Wait. The user has to run the installer and approve the session on the computer (type YES). Do not call other tools until they say it is running.
4. When they are back, try one harmless call (`get_system_info` or `list_directory` on their home folder) and then suggest two or three first tasks that fit what they said they want, for example from `get_prompts`.

## What the user sees on the computer when starting

1. **Start this session? Type YES** — nothing works without it.
2. **Allow windows and clipboard? Type ALLOW** (optional) — needed for `list_windows` and `clipboard`.
3. **Allow screen, mouse and keyboard control? Type ALLOW** (optional) — needed for `screenshot` and `computer_control`.

A session lasts until the window is closed, the computer sleeps, or 12 hours pass. Settings changed on the website (allowed folders, allowed or blocked programs, read-only mode) are shown on the computer at the next start and apply only after the user types YES there.

## Problems and fixes

| Symptom | Likely cause | What to tell the user |
| --- | --- | --- |
| "No computer is online" / offline | Agent not running, window closed, computer asleep, no internet | Start DeskTraverse again (desktop shortcut or the command from `get_setup_instructions`) and type YES |
| Tools work on the wrong computer | Several computers on the account | `list_my_devices`, then name the computer in each request |
| "Window and clipboard access is off" or "Screen … control is off" | Optional consent not given this session | Restart DeskTraverse and type ALLOW at that question |
| "… is not in allowedCommands" / "in blockedCommands" / outside allowed folders / read-only | A safety setting the user chose | Explain which setting blocked it; the user can change it on the DeskTraverse website and confirm on the computer. Do not work around it |
| The AI app says to sign in again, or every tool fails at once | The app's sign-in expired | Reconnect DeskTraverse in the app's connector settings and sign in |
| Windows Security or antivirus blocked a screenshot or a click | Old agent version | Update: restart DeskTraverse and accept the update offered at start |
| "Free plan limit reached" | 2,000 tool calls this month used (`get_usage`) | Upgrade on the DeskTraverse website, or wait for next month |

If none of these fit, ask the user for the last lines shown in the DeskTraverse window on the computer and the exact error from the tool, and point them to https://mcp.lbdigitalworks.pl/support.

## Another computer

The same account can connect up to 5 computers. Run the installer on the new computer and sign in with the same account; it then appears in `list_my_devices` under its own name.
