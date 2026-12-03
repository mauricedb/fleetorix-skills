# Iubenda

Read this file when step 1 finds Iubenda's markup or Iubenda's own tag. Iubenda writes its own name in lower case, "iubenda".

## Markers

- `class="_iub_cs_activate"`: Iubenda holds the tag back. The class can sit among the tag's other classes.
- `data-iub-purposes`: Iubenda's purposes, a comma-separated list of numbers. It is optional.
- `type="text/plain"` on a script with that class: the script is inert. Its URL is in `src`, `suppressedsrc` or `data-suppressedsrc`.
- An iframe or image with that class: its URL in `suppressedsrc` or `data-suppressedsrc`, with `src="about:blank"` as a placeholder.
- `suppressedtype` or `data-iub-type` (such as `module`): the script's own `type`.
- `class="_iub_cs_activate-inline"`: a script that calls `document.write` (see **Not handled**).
- `data-cmp-ab`: exempts a tag from Iubenda's automatic blocking, so the tag already runs.
- Iubenda's own tag: `cdn.iubenda.com/cs/iubenda_cs.js` (or `/cs/beta/`), with an inline script that sets `_iub.csConfiguration` just before it.

Iubenda's automatic blocking is set in its dashboard, so the source can't show whether it was on. Always add to **Check these** in the report: when automatic blocking was on, Iubenda may have held unmarked third-party tags back, and those now load without consent until they are gated.

## Mapping

Read the purposes from `data-iub-purposes` and look them up:

| Iubenda | Fleetorix |
| --- | --- |
| `data-iub-purposes="2"` | `data-fleetorix-category="functional"` |
| `data-iub-purposes="3"` | `data-fleetorix-category="functional"`, the closest: Fleetorix has no category of that name |
| `data-iub-purposes="4"` | `data-fleetorix-category="analytics"` |
| `data-iub-purposes="5"` | `data-fleetorix-category="marketing"` |
| `data-iub-purposes="4, 5"` | `data-fleetorix-category="marketing"`, the strictest of them: flag it in the report |
| `data-iub-purposes="1"` | No category: a normal running tag with a source comment |
| `class="_iub_cs_activate"` | Unknown, you choose (it names no category): ask the developer in step 3 |

**Several purposes need every one granted.** Iubenda runs a tag with `data-iub-purposes="4, 5"` only once the Visitor grants _all_ of them. Fleetorix gates a tag on one Cookie Category, so it gets the strictest. Flag the tag in **Check these**: the original needed all the listed purposes, so with one category a Visitor who grants Marketing but not Analytics now gets it. Suggest splitting the tag.

## Converting

Convert as **Converting a consent tool's markup** in `SKILL.md` says, with these Iubenda details:

- Remove the `_iub_cs_activate` class (keep the tag's other classes, and drop the `class` attribute when none is left) and `data-iub-purposes`. Add `data-fleetorix-category` to a tag that gets a Cookie Category.
- The URL: from `suppressedsrc` or `data-suppressedsrc`, or a script's `src`, into `data-src`. Drop the `src="about:blank"` placeholder.
- A script: `type="text/plain"` stays. A `suppressedtype` or `data-iub-type` becomes `data-type`.
- A tag that runs without consent (purpose `1`): drop `type="text/plain"` and the placeholder, and put its URL in `src`. Its source comment reads, for example, `<!-- Iubenda marked this tag with purpose 1 (Necessary): it runs without consent. -->`.
- A tag with `data-cmp-ab`: it already runs. Remove `data-cmp-ab` and add a source comment, such as `<!-- Iubenda exempted this tag from its automatic blocking: it runs without consent. -->`.

Done when no `_iub_cs_activate` class, `data-iub-purposes`, `suppressedsrc` or `data-suppressedsrc` is left on a converted tag.

## Iubenda's own tag

In step 4, propose removing the `iubenda_cs.js` tag and the inline `_iub.csConfiguration` script before it. When that configuration holds a `callback` with code of the site's own, leave it and list it under **Not handled** instead.

## Not handled

Also search for `_iub_cs_activate-inline`, `_iub.` and `callback`, and list each hit with its pointer:

- **`_iub_cs_activate-inline`:** the script calls `document.write`, which a Gated Script can't do once the page has loaded. Rewrite it without `document.write`, then mark it as a Gated Script.
- **Code in `_iub.csConfiguration.callback`** (`onConsentGiven`, `onActivationDone` and the like) or other `_iub.` calls: Fleetorix offers no consent API to page code, and the callback may test one specific purpose. Take the script out of the callback and mark it as a Gated Script of the matching Cookie Category.
- **Iubenda in Google Tag Manager:** outside the repository. Remove its template and check the container's triggers: a trigger on Iubenda's events no longer fires.
