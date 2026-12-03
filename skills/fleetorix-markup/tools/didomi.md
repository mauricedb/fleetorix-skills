# Didomi

Read this file when step 1 finds Didomi's markup or Didomi's own tag.

## Markers

- `type="didomi/javascript"` on a script: Didomi holds it back, and its SDK makes it run once consent is given. The script can be inline or have a `src`.
- `data-vendor` (the vendor and its purposes), `data-vendor-raw` (the vendor only) and `data-purposes` (a comma-separated list, all of which must be granted) on such a script: the consent it waits for.
- `type="didomi/html"`: a block of HTML that Didomi turns into a `<div>` (see **Not handled**).
- Didomi's own tag: an inline loader that creates a script with the id `spcloader`, loading `sdk.privacy-center.org/<API key>/loader.js`.

Didomi has no automatic blocking, so nothing extra goes in **Check these** for it.

## Mapping

No Didomi value names a Cookie Category. Its vendor IDs are the account's own (`iab:755`, `didomi:google`, `c:my-vendor`, or one without a prefix), and its purposes can be the site's own:

| Didomi | Fleetorix |
| --- | --- |
| Any `data-vendor`, `data-vendor-raw` or `data-purposes` value: Didomi’s IDs name no category of their own | Unknown, you choose: ask the developer in step 3 |

So for each tag Didomi marked:

1. Match the tag against `vendors.json` as in step 3, by its `src` or its inline code. On a `products` match, it gets that entry's Cookie Category (or keeps running, for `necessary`), and its reason in the report is the vendor match.
2. Otherwise it is unknown. In step 3's batched question, show its `data-vendor` and `data-purposes` values as the hint they are, and suggest no category.

## Converting

Convert as **Converting a consent tool's markup** in `SKILL.md` says, with these Didomi details:

- Remove `type="didomi/javascript"`, `data-vendor`, `data-vendor-raw` and `data-purposes`.
- A tag that gets a Cookie Category: add `type="text/plain"` and `data-fleetorix-category`, and move `src` to `data-src`. An inline script keeps its body.
- A tag that runs without consent (a `necessary` vendor match, or the developer's choice): a plain `<script>`, its URL in `src`. Its source comment reads, for example, `<!-- Didomi held this tag back for vendor "stripe"; it is a necessary vendor and runs without consent. -->`.

Done when no `didomi/javascript` type, `data-vendor`, `data-vendor-raw` or `data-purposes` is left on a converted tag.

## Didomi's own tag

In step 4, propose removing the inline `spcloader` loader, and any inline script that holds only Didomi's settings. When such a script also holds code of the site's own, leave it and list it under **Not handled**.

## Not handled

Also search for `didomi/html`, `didomiOnReady` and `Didomi.`, and list each hit with its pointer:

- **`type="didomi/html"`:** Didomi turns the block into a `<div>` once consent is given; Fleetorix gates scripts, iframes and media, not blocks of HTML. Move the HTML's script, iframe or image out of the block and mark it.
- **`didomiOnReady` callbacks and `Didomi.` calls:** Fleetorix offers no consent API to page code, and the code may test one specific vendor or purpose. Take the script out of the callback and mark it as a Gated Script of the matching Cookie Category. A "cookie settings" link that opens Didomi's preferences can open Fleetorix's banner again with a `data-fleetorix-open` attribute on the link instead.
- **Didomi in Google Tag Manager** (triggers on `didomi-consent` and the like, or variables such as `didomiVendorsEnabled`): outside the repository. Check the container's triggers: they no longer fire.
