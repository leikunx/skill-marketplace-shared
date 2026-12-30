# Browser testing and account selection

Prefer `$ego-browser` for browser tests, browsing and automation. Honor an explicit user choice of tool and keep existing project test suites. Record any requested alternative in goal state.

With ego lite, run `ego-browser skill` first and follow the installed guide for `ego-browser nodejs`, task space reuse and cleanup. If the CLI is blocked, follow the skill's `references/mcp.md` for ego-browser MCP. Never silently switch tools. Collect fresh page evidence.

## Account checks

Inspect or select a browser profile only when the user names it. Use task context and established project mappings to identify the expected account and organization. Before account-sensitive actions or external writes, verify the live identity and tenant with a read-only check. Record the selected browser, expected identity and verification evidence in goal state.

If the identity is uncertain or wrong, resolve it within existing permissions or ask the user when needed. Never substitute an account or transfer credentials. Verify Git, CLI and API authentication separately.

Keep user-confirmed mappings in project memory and update them when the user changes them. Keep local profile, account and tenant details out of shared guidance.
