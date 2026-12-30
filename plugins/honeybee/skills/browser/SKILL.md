---
name: browser
description: Use when delegating a task that needs a browser.
---

# Browser

Access → Connect

## Access

To keep access human-approved, ask first, never assume.

- **Do:** "Open `chrome://inspect/#remote-debugging` and send me the port."
- **Never:** "Installed `chrome-devtools`, trying port 9222."

## Connect

To keep every agent in the user's browser, connect before delegating, never open another.

- **Do:** Run `chrome-devtools start --wsEndpoint=ws://127.0.0.1:<port>/devtools/browser` yourself.
- **Never:** Leave `start` to a subagent.
- **Do:** Run `chrome-devtools list_pages` to trigger Allow.
- **Never:** Delegate before the user clicks Allow.
