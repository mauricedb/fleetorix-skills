# Finsweet Cookie Consent

Read this file when step 1 finds Finsweet Cookie Consent's markup or its own tag.

## Markers

- `type="fs-cc"` on a script: Finsweet holds it back, and its script makes it run once the Visitor allows its categories. The script can be inline or have a `src`.
- `fs-cc-src="<URL>"` on an iframe, in place of `src`: Finsweet loads the iframe once the Visitor allows its categories.
- `fs-cc-categories="<categories>"` (or `fs-cc-category`) on such a tag: the categories it waits for, a comma-separated list. A tag without one is "uncategorized" in Finsweet's code.
- Finsweet's own tag: `cdn.jsdelivr.net/npm/@finsweet/cookie-consent@1/fs-cc.js`, with its options as `fs-cc-*` attributes such as `fs-cc-mode`.
- Its banner, preferences and manager components: elements with `fs-cc="banner"`, `fs-cc="preferences"` or `fs-cc="manager"`, and buttons with `fs-cc="allow"`, `fs-cc="deny"`, `fs-cc="open-preferences"` and the like. On a Webflow site they are built in the Designer.

Finsweet holds back only what this markup shows, so nothing extra goes in **Check these** for automatic blocking. But check `fs-cc-mode` on its tag: with `opt-out` or `informational`, every marked tag already runs before consent. Say so in **Check these**: after the switch, those tags wait for consent where they didn't before.

## Mapping

Read the categories from `fs-cc-categories` or `fs-cc-category`, split them on commas, trim the spaces around each, and look each one up:

| Finsweet Cookie Consent | Fleetorix |
| --- | --- |
| `type="fs-cc" fs-cc-categories="personalization"` | `data-fleetorix-category="functional"`, the closest: Fleetorix has no category of that name |
| `type="fs-cc" fs-cc-categories="analytics"` | `data-fleetorix-category="analytics"` |
| `type="fs-cc" fs-cc-categories="marketing"` | `data-fleetorix-category="marketing"` |
| `type="fs-cc" fs-cc-categories="marketing, analytics"` | `data-fleetorix-category="marketing"`, the strictest of them: flag it in the report |
| `type="fs-cc" fs-cc-categories="essential"` | No category: a normal running tag with a source comment |
| `type="fs-cc"` | Unknown, you choose (it names no category): ask the developer in step 3 |

**Several categories need every one allowed.** Finsweet runs a tag with `fs-cc-categories="marketing, analytics"` only once the Visitor allows _all_ of them. Fleetorix gates a tag on one Cookie Category, so it gets the strictest. Flag the tag in **Check these**: the original needed all the listed categories, so with one category a Visitor who allows Marketing but not Analytics now gets it. Suggest splitting the tag.

## Converting

Convert as **Converting a consent tool's markup** in `SKILL.md` says, with these Finsweet details:

- Remove `type="fs-cc"`, `fs-cc-categories` and `fs-cc-category`.
- A script that gets a Cookie Category: add `type="text/plain"` and `data-fleetorix-category`, and move `src` to `data-src`. An inline script keeps its body.
- An iframe that gets a Cookie Category: move `fs-cc-src` to `data-src`, and add `data-fleetorix-category`.
- A tag that runs without consent (`essential`): a plain `<script>` with its URL in `src`, or an iframe with its URL back in `src`. Its source comment reads, for example, `<!-- Finsweet Cookie Consent marked this tag "essential": it runs without consent. -->`.

Done when no `fs-cc` type, `fs-cc-src`, `fs-cc-categories` or `fs-cc-category` is left on a converted tag.

## Finsweet's own tag

In step 4, propose removing its `fs-cc.js` tag, as `SKILL.md` says, and the elements of its banner, preferences and manager components (every element with an `fs-cc` attribute): Fleetorix shows its own banner. A "cookie settings" link with `fs-cc="open-preferences"` can open Fleetorix's banner again with a `data-fleetorix-open` attribute instead.

## Not handled

Also search for `FsCC` and `-activated`, and list each hit with its pointer:

- **Code that uses `window.FsCC`** (its callbacks, such as `window.FsCC.push((FsCC) => …)`): Fleetorix offers no consent API to page code. Take the code that waits for consent out of the callback and put it in an inline Gated Script of the matching Cookie Category.
- **Finsweet in Google Tag Manager** (triggers on its `dataLayer` events `essential-activated`, `marketing-activated`, `analytics-activated`, `personalization-activated` and `uncategorized-activated`): outside the repository. Check the container's triggers: they no longer fire.
- **Components built in the Webflow Designer:** they live in the Webflow project, not in exported code. Remove them in the Designer.
