---
name: ego-browser
description: Use ego lite by default for interactive browsing, web research, form filling, screenshots, data extraction, and web app testing. Work in a separate task Space with the user's local browser profile and hand control back for sign-in or verification. Follow any explicit choice of browser or tool.
license: MIT
metadata:
  version: "2.3.1"
  date: "2026-10-16"
  bootstrap: "true"
---

# ego-browser

Read the guide for the local browser version before starting a task.

```bash
ego-browser skill
```

Follow the guide printed by the installed version. Run it again after a browser
upgrade, conversation compaction, or a request from the runtime to refresh it.

If the output lacks `[ego-browser:skill] end of guide`, capture it in a
temporary file and read the remaining instructions.

Run JavaScript through `ego-browser nodejs`. Keep work in the task Space so
the user can keep typing in their own app. For sign-in, QR codes or two-factor
verification, hand the Space to the user and resume after they return control.
Leave personal tabs alone and close completed task tabs per the runtime guide.

Installing software, importing browser data and enabling MCP are separate
choices. Automatic skill selection alone authorizes none of them.

## References

- [ego-browser MCP](references/mcp.md) covers a blocked CLI, launch or
  connection failure, and explicit requests to check or enable MCP.
- [Install or upgrade ego lite](references/install.md) — read when
  `ego-browser` is missing or `skill` is an unknown command. It includes
  platform-specific instructions for
  [macOS](references/install-macos.md) or
  [Windows](references/install-windows.md).
- Read [Clearing cookies, cache, and storage](references/clearing-state.md)
  before any reset. Some actions affect every Space in the profile.
