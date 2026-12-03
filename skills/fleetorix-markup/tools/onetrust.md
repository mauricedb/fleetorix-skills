# OneTrust

Read this file when step 1 finds OneTrust's markup or OneTrust's own tag.

## Markers

- `class="optanon-category-<IDs>"`: OneTrust holds the tag back until its category groups are granted. The IDs are joined with hyphens, such as `optanon-category-C0002-C0004`. The class can sit among the tag's other classes.
- `type="text/plain"` on a script with that class: the script is inert. Its URL stays in `src`.
- `data-src` on an iframe with that class: its URL.
- OneTrust's own tag: the stub `otSDKStub.js` with a `data-domain-script` attribute, from `cdn.cookielaw.org/consent/<id>/otSDKStub.js`, `cdn.cookielaw.org/scripttemplates/otSDKStub.js` or a copy on the site itself, usually followed by an inline `function OptanonWrapper() { }`.
- OneTrust's automatic blocking: a separate script, `OtAutoBlock.js` (from `cdn.cookielaw.org/consent/<id>/`), above the stub.

When the source holds `OtAutoBlock.js`, OneTrust's automatic blocking was on. Add to **Check these** in the report: OneTrust may have held unmarked third-party tags back, and those now load without consent until they are gated.

## Mapping

Read the group IDs from the `optanon-category-` class (split them on the hyphens) and look them up:

| OneTrust | Fleetorix |
| --- | --- |
| `class="optanon-category-C0002"` | `data-fleetorix-category="analytics"`, the closest: Fleetorix has no category of that name |
| `class="optanon-category-C0003"` | `data-fleetorix-category="functional"` |
| `class="optanon-category-C0004"` | `data-fleetorix-category="marketing"` |
| `class="optanon-category-C0005"` | `data-fleetorix-category="marketing"`, the closest: Fleetorix has no category of that name, flag it in the report: no OneTrust doc shows this value |
| `class="optanon-category-C0002-C0004"` | `data-fleetorix-category="marketing"`, the strictest of them: flag it in the report |
| `class="optanon-category-C0001"` | No category: a normal running tag with a source comment |
| Any other group ID, such as a custom group of the account’s | Unknown, you choose: ask the developer in step 3 |

**These are OneTrust's default groups.** An account can rename its groups and add its own, so add one line to **Check these**, not one per tag: the mapping follows OneTrust's default group meanings, and the developer should check it against the categories in their OneTrust cookie list. `C0001` (Strictly Necessary) and `C0005` (Social Media) are the usual defaults, but no OneTrust page we could read shows them: flag a tag with either one.

**Several groups need every one granted.** OneTrust runs a tag with `optanon-category-C0002-C0004` only once the Visitor grants _all_ of them. Fleetorix gates a tag on one Cookie Category, so it gets the strictest. Flag the tag in **Check these**: the original needed all the listed groups, so with one category a Visitor who grants Marketing but not Analytics now gets it. Suggest splitting the tag. When one of the groups is unknown, the whole tag is unknown instead: the developer chooses.

## Converting

Convert as **Converting a consent tool's markup** in `SKILL.md` says, with these OneTrust details:

- Remove the `optanon-category-…` class, keep the tag's other classes, and drop the `class` attribute when none is left. Add `data-fleetorix-category` to a tag that gets a Cookie Category.
- A script: `type="text/plain"` stays, and `src` moves to `data-src`.
- An iframe: its `data-src` stays where it is.
- A tag that runs without consent (`C0001`): drop `type="text/plain"`, and move an iframe's `data-src` back to `src`. Its source comment reads, for example, `<!-- OneTrust marked this tag "C0001" (Strictly Necessary): it runs without consent. -->`.

Done when no `optanon-category-` class is left on a converted tag.

## OneTrust's own tag

In step 4, propose removing the `otSDKStub.js` tag, the inline `OptanonWrapper` function after it (unless it holds code of the site's own: then list it under **Not handled**), and `OtAutoBlock.js`.

## Not handled

Also search for `OptanonWrapper`, `OneTrust.`, `OnetrustActiveGroups` and `OptanonActiveGroups`, and list each hit with its pointer:

- **Code in `OptanonWrapper`, or a check on `OnetrustActiveGroups` or `OptanonActiveGroups`:** Fleetorix offers no consent API to page code, and the check may test one specific group. Take the script out of the check and mark it as a Gated Script of the matching Cookie Category.
- **OneTrust's functions** (`OneTrust.OnConsentChanged`, `OneTrust.IsAlertBoxClosed` and the like): Fleetorix offers no consent API to page code. A "cookie settings" link that calls a `OneTrust.` function to open OneTrust's preferences can open Fleetorix's banner again with a `data-fleetorix-open` attribute on the link instead; code that reads or sets consent has no replacement.
- **OneTrust in Google Tag Manager** (its template, or triggers on OneTrust's events): outside the repository. Remove the template and check the container's triggers: they no longer fire.
