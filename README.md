# pilot

A computer-use agent: give it a goal, it looks at the screen, acts, and stops
when the goal is done. It drives a browser, or the whole desktop, on Linux
(COSMIC, Wayland) and Windows. It is also an MCP server, so a coding agent
like Claude Code can use your screen as a tool.

> Status: planning. Nothing runs yet.

## The loop

```
goal → screenshot (+ accessibility tree / DOM) → model picks an action
     → act (click, type, key, scroll, navigate) → check → … → done | ask human
```

## Architecture

```
 Claude Code / agent loop ──MCP──► pilot (this repo) ──tailnet HTTP──► pilot-host on each PC
                                                                      ├─ pop-os  (COSMIC/Wayland)
                                                                      └─ Windows
```

- **pilot-host** runs on each PC: screenshot, mouse, keyboard, list windows.
  - Linux/Wayland: screenshot through the portal (or `cosmic-screenshot`),
    input through a uinput virtual device (same approach as `talk`).
  - Windows: `SendInput` and desktop duplication / GDI capture.
  - Browser mode: Playwright over CDP, which gives the DOM and is much more
    reliable than pixels when the task lives in a web page.
- **pilot** is the brain and the MCP server. It picks the PC you used last
  (presence, like `talk`'s speech relay) unless told otherwise.

## Safety

- Every action is logged with its screenshot.
- Confirm before: sending messages, purchases, deleting, anything with
  passwords. A kill switch on the host (hotkey) stops everything at once.
- The host listens on the tailnet only, with a token.

## Plan

- [ ] v0, browser only: Playwright + agent loop, goal → navigate → done
- [ ] MCP server exposing the browser tools
- [ ] pilot-host on pop-os: screenshot + uinput input
- [ ] Desktop mode in the loop (coordinates scaled to the screenshot)
- [ ] pilot-host on Windows
- [ ] Eval: a handful of fixed tasks with pass/fail, run on every change
