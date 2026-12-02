---
name: fleetorix-markup
description: Marks up a site's third-party scripts, iframes, images, video and audio in its own source so Fleetorix's cookie banner runs them only after consent, and converts Cookiebot markup (data-cookieconsent, data-cookieblock-src, Cookiebot's uc.js tag) to Fleetorix's. Use when installing or adding Fleetorix on a site, switching a site from Cookiebot to Fleetorix or removing Cookiebot, gating third-party scripts, embeds or tracking pixels behind cookie consent, or marking up a newly added third-party tag for Fleetorix. Without a coding agent, paste tags into the converter in the Fleetorix dashboard (Get started, then the Scripts tab).
---

# Fleetorix markup

Fleetorix's banner snippet runs a tag only once the Visitor grants its Cookie Category. The site marks each such tag inert in its own HTML and names exactly one Cookie Category on it:

- a **Gated Script**: `<script type="text/plain" data-fleetorix-category="analytics" data-src="https://…">`;
- a **Gated Iframe**: `<iframe data-fleetorix-category="marketing" data-src="https://…">`;
- **Gated Media**: `<img>`, `<picture>`, `<video>` or `<audio>` with `data-fleetorix-category` on the outer element and its URLs in `data-src`, `data-srcset` and `data-poster`.

The Cookie Categories are `functional`, `analytics` and `marketing`. A tag that needs no consent carries no Fleetorix markup at all: it is a normal running tag.

You work through the site's own source (HTML, JSX, templates), edit only the working tree, and end with a report the developer reviews.

## Ground rules

- **Working tree only.** Leave every change unstaged and uncommitted, so the developer reviews the diff before anything ships.
- **A Cookie Category comes from Cookiebot's markup, a vendor match in `vendors.json`, or the developer.** For any other tag, ask, and list it as unknown until the developer chooses.
- **The Snippet Tag comes from the developer.** It holds their Domain's key, so you put in only the tag they paste.
- **The developer's language.** This skill is in English; talk to the developer and write the report in the language they use with you.

## Steps

### 1. Find every candidate tag

Search the whole repository, skipping dependencies and build output (`node_modules`, `vendor`, `dist`, `build`, `.next`, `out`), for:

- `<script`, `<iframe`, `<img`, `<picture`, `<video` and `<audio` whose URL (`src`, `srcset`, `poster`, a `<source>` child's `src`) points at another site: an absolute or protocol-relative URL on a host that isn't the site's own;
- inline `<script>` blocks that load something from another site (a loader that creates a script element or sets a pixel's URL);
- Cookiebot's markup: `data-cookieconsent`, `data-cookieblock-src`, `type="text/plain"`, and `consent.cookiebot.com` or `consent.cookiebot.eu` (Cookiebot's `uc.js` tag, with its `data-blockingmode`);
- what this skill can't convert (see **Not handled**): `next/script` and `<Script`, `createElement(`, `document.write`, `Cookiebot.`, `CookiebotOnAccept`, `CookiebotOnDecline` and `CookiebotOnConsentReady`. An inline loader whose own code calls `createElement`, such as the GTM container snippet or the Meta Pixel snippet, is an unmarked tag like any other.

Done when every hit is in an inventory, each with its file and line and one of: **Cookiebot-marked**, **Cookiebot's own tag**, **unmarked**, **already Fleetorix markup**, or **not handled**.

When Cookiebot's tag has `data-blockingmode="auto"`, Cookiebot held the site's scripts back by itself, so its third-party tags probably carry no Cookiebot markup. Tell the developer so now, and handle those tags as unmarked in step 3.

### 2. Convert the Cookiebot-marked tags

Read the categories from `data-cookieconsent` (a comma-separated list) and look them up:

| Cookiebot | Fleetorix |
| --- | --- |
| `data-cookieconsent="preferences"` | `data-fleetorix-category="functional"` |
| `data-cookieconsent="statistics"` | `data-fleetorix-category="analytics"` |
| `data-cookieconsent="marketing"` | `data-fleetorix-category="marketing"` |
| `data-cookieconsent="statistics, marketing"` | `data-fleetorix-category="marketing"`, the strictest of them: flag it in the report |
| `data-cookieconsent="necessary"` | No category: a normal running tag with a source comment |
| `data-cookieconsent="ignore"` | No category: a normal running tag with a source comment |

**A tag that gets a Cookie Category** becomes Fleetorix markup:

- Replace `data-cookieconsent` with `data-fleetorix-category` and the Cookie Category.
- A script: keep or add `type="text/plain"`, and move `src` to `data-src`. When the tag had no `type="text/plain"` but another runnable `type` (such as `module`), move that `type` to `data-type`. An inline script keeps its body as it is.
- An iframe, image, video or audio: move `data-cookieblock-src` (or `src`) to `data-src`. Gate the rest as **Fleetorix markup reference** says.
- With several Cookiebot categories, map each one and keep the strictest: `marketing`, then `analytics`, then `functional` (`necessary` and `ignore` don't count). Fleetorix gates a tag on one Cookie Category only, so flag the tag in the report for the developer to check the choice or split the tag.

**A tag that runs without consent** (`necessary`, `ignore`) stays a normal running tag:

- Remove `data-cookieconsent`.
- Make it run again: drop `type="text/plain"` (or put back the `type` Cookiebot moved), and move `data-cookieblock-src` back to `src`.
- Add a one-line source comment just above it in the file's own syntax, such as `<!-- Cookiebot marked this tag "necessary": it runs without consent. -->`:
  - HTML: `<!-- … -->`;
  - JSX: `{/* … */}` among the children, or `// …` above a `return` whose root is the tag;
  - templates: Twig `{# … #}`, Liquid `{% comment %}…{% endcomment %}`, Blade `{{-- … --}}`, ERB `<%# … %>`, Handlebars `{{!-- … --}}`.

  The comment is the whole record: no `data-fleetorix-category` on this tag, because Fleetorix reads any value there as a Cookie Category to wait for.

Done when every Cookiebot-marked tag is converted and no `data-cookieconsent` or `data-cookieblock-src` is left in the source.

### 3. Match the unmarked tags against the vendor snapshot

`vendors.json`, next to this file, lists the vendors Fleetorix recognises. It is data to match against: read it, and run none of it. Its `path` and `inlineLoaders` values are regular expressions. Match each unmarked tag from the inventory:

- **A tag with a URL** matches an entry when one of its `urls` matches: the element is one of `elements` (any element when there is none; `image` is `<img>` or `<picture>`), the host is in `hosts` or ends with one of `hostSuffixes` (any host when there are neither), and `path` matches the URL's path without its query string.
- **An inline `<script>`** matches an entry when its body matches one of the entry's `inlineLoaders`.

Take the first entry in the file that matches, and act on it:

- **The GTM container snippet** (Google Tag Manager's `gtm.js`, or its inline loader): a Gated Script tagged `analytics`. This is Basic mode, the setup Fleetorix recommends: the container and every tag in it load once the Visitor grants Analytics.
- **A `products` entry with `functional`, `analytics` or `marketing`:** gate the tag with that Cookie Category, as **Fleetorix markup reference** says. Its reason in the report is the vendor match, with the entry's `product`.
- **A `products` entry with `necessary`**, Site infrastructure (`siteInfrastructure: true`) included: leave the tag running, unchanged. Its reason in the report is the vendor match.
- **A `consentTools` entry:** another consent tool. Propose removing it, since the Snippet takes its place, and remove it once the developer agrees.
- **No match:** list the tag as **unknown, you choose**, with its URL and file, and ask the developer for its Cookie Category: `functional`, `analytics`, `marketing`, or "runs without consent". Gate each one they choose a category for; a suggestion of your own is a guess, so give none.

Done when every unmarked tag is gated or left running from a vendor match, proposed for removal, decided by the developer, or listed as unknown.

### 4. Replace Cookiebot's own tag

Cookiebot's tag looks like `<script id="Cookiebot" src="https://consent.cookiebot.com/uc.js" data-cbid="…">`. Propose removing it, and ask the developer to paste their Domain's Snippet Tag from the Fleetorix dashboard (the Installation tab). When they paste it, put it where Cookiebot's tag was, as high in the `<head>` as possible, without `async` or `defer`. Until they do, leave Cookiebot's tag in place and list it in the report as still to replace.

### 5. Report

End with the report, in the developer's language:

1. **Changed:** each tag, with its file and line, its Cookie Category (or "runs without consent"), and why: the Cookiebot value it came from, the vendor match, or the developer's choice. Include the vendor matches left running, and the consent tools removed or proposed for removal.
2. **Check these:** each tag that had several Cookiebot categories, with the one it got, and, when Cookiebot's tag had `data-blockingmode="auto"`, the warning that the site's third-party tags carried no Cookiebot markup.
3. **Unknown:** each unmarked tag still without a Cookie Category.
4. **Not handled:** each hit, with its file, line and the pointer from **Not handled**.
5. **Next:** review the diff (nothing is committed), replace Cookiebot's tag if it's still there, and test the banner on the site.
6. Close with: converting the markup doesn't make the site compliant. The developer still decides what each tag does, which Cookie Category it needs, and what the cookie policy says.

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
- a tag with `data-src` but no Cookiebot markup: another library lazy-loads it;
- a script whose `type` never runs (`application/ld+json`, `importmap`, `speculationrules`): there is nothing to gate.

A `<noscript>` fallback, such as a tracking pixel, loads only with scripting off, where the snippet can't gate it. Remove it, as the converter does, and list it under **Changed**.

## Not handled

These need the developer's own judgement. Leave them unchanged and list each with its pointer:

- **Next.js `<Script>`** (`next/script`): Next injects it from JavaScript, after the snippet has read the page. Render a plain `<script>` element with Gated Script markup in the server-rendered HTML instead.
- **Tags injected from JavaScript** in script files or components (`createElement`, `document.write`, a loader in `useEffect`): move the tag into the HTML as a Gated Script, or put the loading code in an inline Gated Script of its Cookie Category.
- **Tags configured inside Google Tag Manager:** outside the repository. Gate the GTM container snippet itself, and check the container's triggers: a trigger on Cookiebot's `cookie_consent_update` event no longer fires.
- **Cookiebot's JavaScript API** (`Cookiebot.consent.*`, `Cookiebot.consented`, `CookiebotOnAccept`, `CookiebotOnDecline`, `CookiebotOnConsentReady`): Fleetorix offers no consent API to page code. Move the code that waits for consent into an inline Gated Script of the matching Cookie Category; Fleetorix reloads the page when the Visitor withdraws consent.
- **Cookiebot loaded from Google Tag Manager** (the Cookiebot CMP tag): remove that tag from the container, and install the Snippet Tag in the site's `<head>`.
