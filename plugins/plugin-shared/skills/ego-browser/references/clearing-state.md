# Clearing cookies, cache, and storage

A Space separates tabs. Its profile holds the website data shared by the
user and other Spaces. Closing a task does not sign the user out, and
selecting a Page as the target of a CDP command does not restrict every
command to that Page.

## Keep sign-ins intact

When a site asks for login or verification, call `await task.handOff()` and
let the user complete it in the same Space. Never request passwords, codes
or session data in chat. Avoid reading or exporting the profile's cookies.

For stale content, try reloading just the affected page.

```js
await page.cdp("Page.reload", { ignoreCache: true });
```

## Limit a requested reset to its intended scope

- Confirm the site, profile and kind of data the user wants cleared. Use the
  browser's per-site controls when practical.
- To reset an origin, `Storage.clearDataForOrigin` accepts an exact origin
  and specific storage types. Verify the current origin before using it.
  Clearing site data may remove unsaved work or require sign-in again.
- `Network.clearBrowserCookies`, `Network.clearBrowserCache` and
  `Storage.clearCookies` without a browser context can affect the whole
  profile. Calling them through `page.cdp()` does not narrow their scope.
  Explain the impact and obtain specific authorization for a profile-wide
  reset. Cookie deletion can sign people out of unrelated sites and Spaces.
