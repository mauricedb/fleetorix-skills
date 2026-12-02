# CookieYes

Read this file when step 1 finds CookieYes's markup or CookieYes's own tag.

## Markers

- `data-cookieyes="cookieyes-<category>"`: CookieYes's category, one per script, on a script with a `src`. The script has no `type="text/plain"`: CookieYes's own script holds it back.
- CookieYes's own tag: `cdn-cookieyes.com`, such as `<script id="cookieyes" src="https://cdn-cookieyes.com/client_data/…/script.js"></script>`.
- Inline scripts in a listener on `cookieyes_banner_load` or `cookieyes_consent_update`: see **Not handled**.

CookieYes's automatic blocking is set in its account, so the source can't show whether it was on. Always add to **Check these** in the report: when automatic blocking was on, CookieYes may have held unmarked third-party tags back, and those now load without consent until they are gated.

## Mapping

Read the category from `data-cookieyes` and look it up:

| CookieYes | Fleetorix |
| --- | --- |
| `data-cookieyes="cookieyes-functional"` | `data-fleetorix-category="functional"` |
| `data-cookieyes="cookieyes-analytics"` | `data-fleetorix-category="analytics"` |
| `data-cookieyes="cookieyes-performance"` | `data-fleetorix-category="analytics"`, the closest: Fleetorix has no category of that name |
| `data-cookieyes="cookieyes-advertisement"` | `data-fleetorix-category="marketing"`, flag it in the report: no CookieYes doc shows this value |
| A script in CookieYes’s uncategorised category | Unknown, you choose: ask the developer in step 3 |

`cookieyes-advertisement` follows the pattern of CookieYes's other values, but no CookieYes doc shows it as one. Map it to `marketing` and flag it in **Check these** as an undocumented value for the developer to check.

## Converting

Convert as **Converting a consent tool's markup** in `SKILL.md` says, with these CookieYes details:

- Replace `data-cookieyes` with `data-fleetorix-category`.
- Add `type="text/plain"` and move `src` to `data-src`. A runnable `type`, such as `module`, moves to `data-type`; `text/javascript` can simply go. Keep `async` as it is.

Done when no `data-cookieyes` is left in the source.

## Not handled

Also search for `cookieyes_banner_load` and `cookieyes_consent_update`, and list each hit with its pointer:

- **Inline scripts in a `cookieyes_banner_load` or `cookieyes_consent_update` listener:** Fleetorix offers no consent API to page code, and the listener may test one specific category. Take the script out of the listener and mark it as an inline Gated Script of the matching Cookie Category.
- **A Script URL Pattern set in CookieYes's dashboard:** outside the repository, and Fleetorix has no replacement. Mark the script itself.
- **GTM triggers on `cookie_consent_update` or the `cookieyes-consent` cookie:** they no longer fire. Check the container's triggers.
