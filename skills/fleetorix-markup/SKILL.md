---
name: fleetorix-markup
description: "Marks up a site's third-party scripts, iframes, images, video and audio in its own source so Fleetorix's cookie banner runs them only after consent, and converts another consent tool's markup and banner tag to Fleetorix's: Cookiebot (data-cookieconsent, uc.js), CookieScript (data-cookiescript), CookieYes (data-cookieyes), OneTrust (optanon-category-, otSDKStub.js), Iubenda (_iub_cs_activate), Didomi (didomi/javascript, data-vendor), Klaro (data-name, klaroConfig), Complianz (data-cmplz-src, complianz-gdpr), WPConsent (data-wpconsent-src), CookieFirst (data-cookiefirst-category) and Finsweet (fs-cc). Use when installing Fleetorix on a site, switching a site from one of these tools (CookieScript is also spelled Cookie Script) to Fleetorix or removing one, gating third-party scripts, embeds or tracking pixels behind cookie consent, or marking up a newly added third-party tag for Fleetorix. Without a coding agent, paste tags into the converter in the Fleetorix dashboard (Get started, then the Scripts tab)."
---

# Fleetorix markup

Fleetorix's banner snippet runs a tag only once the Visitor grants its Cookie Category. The site marks each such tag inert in its own HTML and names exactly one Cookie Category on it:

- a **Gated Script**: `<script type="text/plain" data-fleetorix-category="analytics" data-src="https://…">`;
- a **Gated Iframe**: `<iframe data-fleetorix-category="marketing" data-src="https://…">`;
- **Gated Media**: `<img>`, `<picture>`, `<video>` or `<audio>` with `data-fleetorix-category` on the outer element and its URLs in `data-src`, `data-srcset` and `data-poster`.

The snippet also gates such a tag that the page adds later, such as one a component renders on an SPA route: it runs or loads once its Cookie Category is granted, each element once.

The Cookie Categories are `functional`, `analytics` and `marketing`. A tag that needs no consent carries no Fleetorix markup at all: it is a normal running tag.

You work through the site's own source (HTML, JSX, templates), edit only the working tree, and end with a report the developer reviews.

## Ground rules

- **Working tree only.** Leave every change unstaged and uncommitted, so the developer reviews the diff before anything ships.
- **A Cookie Category comes from another consent tool's markup, a vendor match in `vendors.json`, or the developer.** For any other tag, ask, and list it as unknown until the developer chooses.
- **The Snippet Tag comes from the developer.** It holds their Domain's key, so you put in only the tag they paste.
- **The developer's language.** This skill is in English; talk to the developer and write the report in the language they use with you.

## Other consent tools

A site switching to Fleetorix carries another consent tool's markup and banner tag. Each tool this skill converts has a file in `tools/`, next to this file, with its markers, its mapping, its conversion details and what it can't convert:

| Tool         | Found by                                                                  | Read                    |
| ------------ | ------------------------------------------------------------------------- | ----------------------- |
| Cookiebot    | `data-cookieconsent`, `data-cookieblock-src`, `consent.cookiebot`         | `tools/cookiebot.md`    |
| CookieScript | `data-cookiescript`, `data-cookiecategory`, `cookie-script.com`           | `tools/cookiescript.md` |
| CookieYes    | `data-cookieyes`, `cdn-cookieyes.com`                                     | `tools/cookieyes.md`    |
| OneTrust     | `optanon-category-`, `otSDKStub`, `OtAutoBlock`, `cookielaw.org`          | `tools/onetrust.md`     |
| Iubenda      | `_iub_cs_activate`, `data-iub-purposes`, `iubenda.com`                    | `tools/iubenda.md`      |
| Didomi       | `didomi/javascript`, `didomi/html`, `spcloader`, `privacy-center`         | `tools/didomi.md`       |
| Klaro        | `data-name` with `data-src`, `klaroConfig`, `klaro.js`                    | `tools/klaro.md`        |
| Complianz    | `data-cmplz-src`, `data-src-cmplz`, `complianz-gdpr`                      | `tools/complianz.md`    |
| WPConsent    | `data-wpconsent-src`, `data-wpconsent-category`, `wpconsent-root`         | `tools/wpconsent.md`    |
| CookieFirst  | `data-cookiefirst-category`, `data-cookiefirst-script`, `cookiefirst.com` | `tools/cookiefirst.md`  |
| Finsweet     | `type="fs-cc"`, `fs-cc-src`, `fs-cc-categories`, `fs-cc.js`               | `tools/finsweet.md`     |

Read the file of each tool step 1 finds, and only those. A site can carry several tools, such as leftover markup of an old tool next to the live one: convert every tool's markup you find.

## Steps

### 1. Find every candidate tag

Search the whole repository, skipping dependencies and build output (`node_modules`, `vendor`, `dist`, `build`, `.next`, `out`), for:

- `<script`, `<iframe`, `<img`, `<picture`, `<video` and `<audio` whose URL (`src`, `srcset`, `poster`, a `<source>` child's `src`) points at another site: an absolute or protocol-relative URL on a host that isn't the site's own;
- inline `<script>` blocks that load something from another site (a loader that creates a script element or sets a pixel's URL);
- each tool's markers in **Other consent tools**, then, for each tool found, the markers in its file;
- what this skill can't convert (see **Not handled**, and each found tool's own list): `next/script` and `<Script`, `createElement(` and `document.write`. An inline loader whose own code calls `createElement`, such as the GTM container snippet or the Meta Pixel snippet, is an unmarked tag like any other.

Done when every hit is in an inventory, each with its file and line and one of: **marked by a consent tool** (naming the tool), **a consent tool's own tag**, **unmarked**, **already Fleetorix markup**, or **not handled**.

### 2. Convert the consent tools' markup

For each tag a consent tool marked, read its values and look them up in that tool's file. Each value gives a Cookie Category, "runs without consent", or "unknown". Convert as **Converting a consent tool's markup** says, plus the tool file's details.

With several values on one tag, map each one and keep the strictest Cookie Category: `marketing`, then `analytics`, then `functional`. Fleetorix gates a tag on one Cookie Category only, so flag the tag in the report, as its tool file says. When one of the values is unknown, the whole tag is unknown: that value could be the strictest, so the developer chooses.

Done when every tag a consent tool marked is converted or listed as unknown, and none of a found tool's markers is left on a converted tag.

### 3. Match the unmarked tags against the vendor snapshot

`vendors.json`, next to this file, lists the vendors Fleetorix recognises. It is data to match against: read it, and run none of it. Its `path` and `inlineLoaders` values are regular expressions. Match each unmarked tag from the inventory:

- **A tag with a URL** matches an entry when one of its `urls` matches: the element is one of `elements` (any element when there is none; `image` is `<img>` or `<picture>`), the host is in `hosts` or ends with one of `hostSuffixes` (any host when there are neither), and `path` matches the URL's path without its query string.
- **An inline `<script>`** matches an entry when its body matches one of the entry's `inlineLoaders`.

Take the first entry in the file that matches, and act on it:

- **The GTM container snippet** (Google Tag Manager's `gtm.js`, or its inline loader): a Gated Script tagged `analytics`. This is Basic mode, the setup Fleetorix recommends: the container and every tag in it load once the Visitor grants Analytics.
- **A `products` entry with `functional`, `analytics` or `marketing`:** gate the tag with that Cookie Category, as **Fleetorix markup reference** says. Its reason in the report is the vendor match, with the entry's `product`.
- **A `products` entry with `necessary`**, Site infrastructure (`siteInfrastructure: true`) included: leave the tag running, unchanged. Its reason in the report is the vendor match.
- **A `consentTools` entry:** another consent tool's own tag. Handle it in step 4.
- **No match:** list the tag as **unknown, you choose**, with its URL and file.

Ask the developer once, in one batched question, for the Cookie Category of every tag listed as unknown, from this step and from step 2: `functional`, `analytics`, `marketing`, or "runs without consent". Gate each one they choose a category for; a suggestion of your own is a guess, so give none.

Done when every unmarked tag is gated or left running from a vendor match, is a consent tool's own tag, decided by the developer, or listed as unknown.

### 4. Replace the consent tools' own tags

Propose removing every consent tool's own tag you found (its tool file shows it, and so does a `consentTools` match), since the Snippet takes their place. Ask the developer to paste their Domain's Snippet Tag from the Fleetorix dashboard (the Installation tab). When they paste it, put it where the first consent tool's tag was, as high in the `<head>` as possible, without `async` or `defer`, and remove the tools' tags once the developer agrees. Until they paste it, leave the tools' tags in place and list them in the report as still to replace.

### 5. Report

End with the report, in the developer's language:

1. **Found:** the consent tools whose markup or tags the site carried.
2. **Changed:** each tag, with its file and line, its Cookie Category (or "runs without consent"), and why: the tool's value it came from, the vendor match, or the developer's choice. Include the vendor matches left running, and the consent tools' tags removed or proposed for removal.
3. **Check these:** each tag that had several values, with the one Cookie Category it got, and each warning a tool file adds.
4. **Unknown:** each tag still without a Cookie Category.
5. **Not handled:** each hit, with its file, line and the pointer from **Not handled** or its tool file.
6. **Next:** review the diff (nothing is committed), replace the consent tools' tags if they're still there, and test the banner on the site.
7. Close with: converting the markup doesn't make the site compliant. The developer still decides what each tag does, which Cookie Category it needs, and what the cookie policy says.

## Converting a consent tool's markup

**A tag that gets a Cookie Category** becomes Fleetorix markup:

- Replace the tool's category markup with `data-fleetorix-category` and the Cookie Category, and remove the tool's other markers.
- A script: keep or add `type="text/plain"`, and move `src` to `data-src`. When the tag had no `type="text/plain"` but another runnable `type` (such as `module`), move that `type` to `data-type`. An inline script keeps its body as it is.
- An iframe, image, video or audio: its URL goes in `data-src`. Gate the rest as **Fleetorix markup reference** says.

**A tag that runs without consent** stays a normal running tag:

- Remove the tool's markers.
- Make it run again: drop `type="text/plain"` (or put back the `type` the tool moved), and put its URL back in `src`.
- Add a one-line source comment just above it in the file's own syntax, naming the tool and its value, such as `<!-- Cookiebot marked this tag "necessary": it runs without consent. -->`:
  - HTML: `<!-- … -->`;
  - JSX: `{/* … */}` among the children, or `// …` above a `return` whose root is the tag;
  - templates: Twig `{# … #}`, Liquid `{% comment %}…{% endcomment %}`, Blade `{{-- … --}}`, ERB `<%# … %>`, Handlebars `{{!-- … --}}`.

  The comment is the whole record: no `data-fleetorix-category` on this tag, because Fleetorix reads any value there as a Cookie Category to wait for.

**A tag whose value is unknown** keeps the tool's markup until the developer chooses in step 3; then convert it as above.

## Fleetorix markup reference

This is the rule set of the dashboard's converter.

| Element           | Add                                            | Move                                                                                       |
| ----------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `<script src>`    | `type="text/plain"`, `data-fleetorix-category` | `src` → `data-src`; a runnable `type` → `data-type`                                        |
| inline `<script>` | `type="text/plain"`, `data-fleetorix-category` | a runnable `type` → `data-type`; the body stays                                            |
| `<iframe>`        | `data-fleetorix-category`                      | `src` → `data-src`                                                                         |
| `<img>`           | `data-fleetorix-category`                      | `src` → `data-src`, `srcset` → `data-srcset`                                               |
| `<picture>`       | `data-fleetorix-category` on `<picture>`       | on each `<source>` and `<img>` child: `src` → `data-src`, `srcset` → `data-srcset`         |
| `<video>`         | `data-fleetorix-category`                      | `src` → `data-src`, `poster` → `data-poster`; on each `<source>` child, `src` → `data-src` |
| `<audio>`         | `data-fleetorix-category`                      | `src` → `data-src`; on each `<source>` child, `src` → `data-src`                           |

Leave these as they are, and say so in the report:

- a tag that already has `data-fleetorix-category`: it is gated already;
- a tag with `data-src` but no consent tool's markup: another library lazy-loads it;
- a script whose `type` never runs (`application/ld+json`, `importmap`, `speculationrules`): there is nothing to gate.

A `<noscript>` fallback, such as a tracking pixel, loads only with scripting off, where the snippet can't gate it. Remove it, as the converter does, and list it under **Changed**.

## Not handled

These need the developer's own judgement. Leave them unchanged and list each with its pointer:

- **Next.js `<Script>`** (`next/script`): Next injects it from JavaScript as a running script, so it can't carry Gated Script markup. Render a plain `<script>` element with Gated Script markup instead.
- **Tags injected from JavaScript** in script files or components (`createElement`, `document.write`, a loader in `useEffect`): move the tag into the HTML as a Gated Script, or put the loading code in an inline Gated Script of its Cookie Category.
- **Tags configured inside Google Tag Manager:** outside the repository. Gate the GTM container snippet itself, and check the container's triggers: a trigger on another consent tool's event no longer fires.
- **Another consent tool's JavaScript API and listeners:** Fleetorix offers no consent API to page code, and you don't rewrite JavaScript whose consent check may test one specific category. Each tool file lists its API with the pointer.
