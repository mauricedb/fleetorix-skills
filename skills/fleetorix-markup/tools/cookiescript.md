# CookieScript

Read this file when step 1 finds CookieScript's markup or CookieScript's own tag. Its own pages spell it CookieScript; "Cookie Script" and "Cookie-Script" are the same product, at cookie-script.com.

## Markers

- `data-cookiescript="accepted"`: CookieScript holds the tag back.
- `data-cookiecategory`: CookieScript's categories, a space-separated list. It is optional.
- `type="text/plain"` on a script with `data-cookiescript`: the script is inert. Its URL stays in `src`.
- `data-src` on an iframe or image with `data-cookiescript`: its URL.
- CookieScript's own tag: `cdn.cookie-script.com/s/<id>.js`, such as `<script type="text/javascript" charset="UTF-8" src="//cdn.cookie-script.com/s/….js"></script>`. A paid plan can host a copy on the site itself; you still find CookieScript by its markup.

CookieScript's automatic blocking is off by default and set in its account, so the source can't show whether it was on. Always add to **Check these** in the report: when automatic blocking was on, CookieScript may have held unmarked third-party tags back, and those now load without consent until they are gated.

## Mapping

Read the categories from `data-cookiecategory` and look them up:

| CookieScript | Fleetorix |
| --- | --- |
| `data-cookiecategory="functionality"` | `data-fleetorix-category="functional"` |
| `data-cookiecategory="performance"` | `data-fleetorix-category="analytics"`, the closest: Fleetorix has no category of that name |
| `data-cookiecategory="targeting"` | `data-fleetorix-category="marketing"` |
| `data-cookiecategory="targeting functionality"` | `data-fleetorix-category="marketing"`, the strictest of them: flag it in the report |
| `data-cookiecategory="strict"` | No category: a normal running tag with a source comment |
| `data-cookiecategory="unclassified"` | Unknown, you choose: ask the developer in step 3 |
| `data-cookiescript="accepted"` | Unknown, you choose (it names no category): ask the developer in step 3 |

**Several categories need every one granted.** CookieScript runs a tag with `data-cookiecategory="targeting functionality"` only once the Visitor grants _all_ of them. Fleetorix gates a tag on one Cookie Category, so it gets the strictest. Flag the tag in **Check these**: the original needed all the listed categories, so with one category a Visitor who grants Marketing but not Functional now gets it. Suggest splitting the tag. When the list holds `unclassified`, the whole tag is unknown instead: the developer chooses.

## Converting

Convert as **Converting a consent tool's markup** in `SKILL.md` says, with these CookieScript details:

- Remove `data-cookiescript` and `data-cookiecategory`, and add `data-fleetorix-category` to a tag that gets a Cookie Category.
- A script: `type="text/plain"` stays, and `src` moves to `data-src`.
- An iframe or image: its `data-src` stays where it is.
- A tag that runs without consent (`strict`): drop `type="text/plain"`, and move an iframe's or image's `data-src` back to `src`. Its source comment reads, for example, `<!-- CookieScript marked this tag "strict": it runs without consent. -->`.

Done when no `data-cookiescript` or `data-cookiecategory` is left on a converted tag.

## Not handled

Also search for `CookieScript` in scripts (its events and `CookieScript.instance`), and list each hit with its pointer:

- **`<embed>`, `<object>` and `<link data-href>` held back by CookieScript:** Fleetorix doesn't gate these tags. Leave them, and list them.
- **CookieScript's events** (`CookieScriptAccept`, `CookieScriptAcceptAll`, `CookieScriptReject`, `CookieScriptLoaded`, `CookieScriptCategory-…`): Fleetorix offers no consent API to page code. Take the script out of the listener and mark it as a Gated Script of the matching Cookie Category.
- **CookieScript's functions** (`CookieScript.instance`, such as `acceptAction`, `currentState` and `show`): Fleetorix offers no consent API to page code. A "cookie settings" link that calls `show()` can open Fleetorix's banner again with a `data-fleetorix-open` attribute on the link instead; code that reads or sets consent has no replacement.
- **The CookieScript template in Google Tag Manager, and its Google Consent Mode setting:** outside the repository. Remove both; the Snippet Tag sets the Consent Mode default.
