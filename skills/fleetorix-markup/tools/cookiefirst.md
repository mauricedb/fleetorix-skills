# CookieFirst

Read this file when step 1 finds CookieFirst's markup or CookieFirst's own tag.

## Markers

- `data-cookiefirst-category="<categories>"`: CookieFirst holds the tag back until the Visitor accepts its categories, a comma-separated list.
- `data-cookiefirst-script="<service key>"`: CookieFirst holds the tag back until the Visitor accepts that service, with service-based consent. The key is one of the account's services, never a category.
- A script: `type="text/plain"` with one of those attributes. Its URL is in `src` or in `data-src`, or it is inline. A script with them but without `type="text/plain"` is never held back: it runs at once.
- An iframe: its URL in `data-src` and no `src`, with `data-cookiefirst-category`. CookieFirst's docs put a `<div class="cookiefirst-disabled-resource">` just after it, with a text and a button that calls `CookieFirst.acceptCategory(…)`.
- CookieFirst's own tag: `consent.cookiefirst.com/sites/<domain>-<id>/consent.js` (or on `consent-eu.cookiefirst.com`), or the older `consent.cookiefirst.com/banner.js` with a `data-cookiefirst-key` attribute.

CookieFirst can also load scripts itself, from its account: "load with banner", and its autoblock, which holds back only the scripts listed in the account. Neither shows in the source. Always add to **Check these** in the report: once CookieFirst is gone, every tag it loaded or autoblocked from its account no longer loads, or loads without consent, until it is added to the site as a Gated Script.

## Mapping

Read the categories from `data-cookiefirst-category`, split them on commas, trim the spaces around each, and look each one up. CookieFirst matches them exactly, in lower case:

| CookieFirst | Fleetorix |
| --- | --- |
| `data-cookiefirst-category="functional"` | `data-fleetorix-category="functional"` |
| `data-cookiefirst-category="performance"` | `data-fleetorix-category="analytics"`, the closest: Fleetorix has no category of that name |
| `data-cookiefirst-category="advertising"` | `data-fleetorix-category="marketing"` |
| `data-cookiefirst-category="performance, advertising"` | `data-fleetorix-category="marketing"`, the strictest of them: flag it in the report, flag it in the report: no CookieFirst doc shows several values |
| `data-cookiefirst-category="necessary"` | No category: a normal running tag with a source comment |
| Any other `data-cookiefirst-category` value, or a tag with `data-cookiefirst-script` but no `data-cookiefirst-category` | Unknown, you choose: ask the developer in step 3 |

**Several categories need every one granted.** CookieFirst runs a tag with `data-cookiefirst-category="performance, advertising"` only once the Visitor grants _all_ of them; its code works this way, but no CookieFirst doc shows it. Fleetorix gates a tag on one Cookie Category, so it gets the strictest. Flag the tag in **Check these**: the original needed all the listed categories, so with one category a Visitor who grants Marketing but not Analytics now gets it. Suggest splitting the tag.

A tag with `data-cookiefirst-script` but no `data-cookiefirst-category` names a service of the account's own, never a category. Show its service key as a hint in step 3's batched question, and suggest no category.

## Converting

Convert as **Converting a consent tool's markup** in `SKILL.md` says, with these CookieFirst details:

- Remove `data-cookiefirst-category` and `data-cookiefirst-script`, and add `data-fleetorix-category` to a tag that gets a Cookie Category.
- A script: `type="text/plain"` stays. Its URL goes in `data-src`: move it from `src`, or leave it where it is when it is already in `data-src`.
- An iframe: its `data-src` stays where it is. Remove the `cookiefirst-disabled-resource` `<div>` after it, with its text and its button: Fleetorix shows its own placeholder.
- A tag that runs without consent (`necessary`): drop `type="text/plain"`, and put its URL in `src`. Its source comment reads, for example, `<!-- CookieFirst marked this tag "necessary": it runs without consent. -->`.

Done when no `data-cookiefirst-*` attribute is left on a converted tag, and no `cookiefirst-disabled-resource` element is left.

## CookieFirst's own tag

Remove its `consent.js` or `banner.js` tag in step 4, as `SKILL.md` says.

## Not handled

Also search for `CookieFirst` and `cf_` in scripts, and list each hit with its pointer:

- **Scripts in CookieFirst's account** ("load with banner", and the scripts its autoblock holds back): they are saved in the account, not the repository. Ask the developer to copy each one into the site as a Gated Script before removing CookieFirst.
- **Calls to `CookieFirst.*` and listeners for its events** (such as `cf_render_embeds` and `cf_consent`): Fleetorix offers no consent API to page code. Take the code that waits for consent out of the listener and put it in an inline Gated Script of the matching Cookie Category. A "manage cookies" link that calls `CookieFirst.openPanel()` can open Fleetorix's banner again with a `data-fleetorix-open` attribute instead; code that reads or sets consent has no replacement.
- **CookieFirst's template in Google Tag Manager:** outside the repository. Remove it; the Snippet Tag sets the Consent Mode default.
