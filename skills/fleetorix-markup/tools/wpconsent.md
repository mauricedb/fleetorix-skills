# WPConsent

Read this file when step 1 finds WPConsent: its markup, the plugin, or its banner script. WPConsent is a WordPress plugin.

## Where its markup is

WPConsent's script blocker rewrites the page on the server, while WordPress serves it, and never in the browser. So in a theme's templates, the third-party tags it holds back look **unmarked**, and step 3 has to catch them. WPConsent markup in the repository is markup a developer wrote by hand, or a saved copy of a served page.

## Markers

- `data-wpconsent-name="<service>"` and `data-wpconsent-category="<category>"`: WPConsent holds the tag back until the Visitor accepts that category.
- A script: `type="text/plain"`, its URL in `data-wpconsent-src`. An inline script keeps its body. `data-wpconsent-element="1"` marks one held back only because content blocking covers its service.
- An iframe: its URL in `data-wpconsent-src` and no `src`, inside a `<div class="wpconsent-iframe-placeholder">` that also holds a thumbnail and an accept button. `data-wpconsent-always-block` can sit on the iframe.
- The plugin: a `wp-content/plugins/wpconsent-cookies-banner-privacy-suite/` or `wp-content/plugins/wpconsent-premium/` folder, or either name in `composer.json`. On a served page: its banner script `…/build/frontend.js` in one of those folders, a `<div id="wpconsent-root">`, and an inline `var wpconsent = {…}`.

WPConsent blocks known third-party tags by itself when its script blocking is on, but it leaves Google's tags alone while Google Consent Mode is on, and Microsoft Clarity while Clarity's consent mode is on. Always add to **Check these** in the report: once the plugin is gone, every tag it held back loads without consent until it is gated. A served page of the site, in the browser's view-source, shows which tags those were: they carry `data-wpconsent-src` or `data-wpconsent-name`.

## Mapping

Read the category from `data-wpconsent-category` and look it up:

| WPConsent | Fleetorix |
| --- | --- |
| `data-wpconsent-category="statistics"` | `data-fleetorix-category="analytics"` |
| `data-wpconsent-category="marketing"` | `data-fleetorix-category="marketing"` |
| `data-wpconsent-category="essential"` | No category: a normal running tag with a source comment |
| A category the site added itself, or a tag with `data-wpconsent-name` but no `data-wpconsent-category` | Unknown, you choose: ask the developer in step 3 |

A tag with `data-wpconsent-name` but no `data-wpconsent-category` names a service of the plugin's own list, never a category. Show its service name as a hint in step 3's batched question, and suggest no category. So does a category the site added itself: show its slug as the hint.

## Converting

Convert as **Converting a consent tool's markup** in `SKILL.md` says, with these WPConsent details:

- Remove every `data-wpconsent-*` attribute but `data-wpconsent-src`. Add `data-fleetorix-category` to a tag that gets a Cookie Category.
- A script: `type="text/plain"` stays, and `data-wpconsent-src` becomes `data-src`.
- An iframe: `data-wpconsent-src` becomes `data-src`. Take it out of its `wpconsent-iframe-placeholder` `<div>`, and remove that `<div>` with its thumbnail and button: Fleetorix shows its own placeholder.
- A tag that runs without consent (`essential`): drop `type="text/plain"`, and put its URL in `src`. Its source comment reads, for example, `<!-- WPConsent marked this tag "essential": it runs without consent. -->`.

Done when no `data-wpconsent-src`, `data-wpconsent-name` or `data-wpconsent-category` is left on a converted tag, and no `wpconsent-iframe-placeholder` `<div>` is left.

## WPConsent's own tag

The plugin adds its banner itself, so there is no tag in the templates to remove. In step 4, propose deactivating and removing the plugin once the Snippet Tag is in place: from WordPress's Plugins screen, or by removing it from `composer.json` or its plugin folder when the repository holds them. The developer does this; don't delete the plugin folder yourself.

## Not handled

Also search for `wpconsent` in the theme's PHP and JavaScript, and list each hit with its pointer:

- **Services and scripts in WPConsent's settings:** a site owner can add services and their scripts for WPConsent to block. They are saved in the WordPress database, not the repository. Ask the developer to copy each one into the theme as a Gated Script before removing the plugin.
- **The `wpconsent_blocked_scripts` filter** in a theme or plugin: it changes WPConsent's block list. Each tag it adds needs marking up instead.
- **The `wpconsent_skip_script_blocking` and `wpconsent_skip_iframe_blocking` filters**: they keep tags from being blocked. Check whether each such tag needs consent, and gate it if it does.
- **Calls to `window.WPConsent` and listeners for its events** (`wpconsent_consent_saved`, `wpconsent_consent_updated`, `wpconsent_consent_processed`, `wpconsent_banner_initialized`): Fleetorix offers no consent API to page code. Take the code that waits for consent out of the listener and put it in an inline Gated Script of the matching Cookie Category. A "manage consent" link with the `wpconsent-open-preferences` class can open Fleetorix's banner again with a `data-fleetorix-open` attribute instead.
- **WPConsent's cookie policy page:** a WordPress page with its shortcode. Leave it; the site owner replaces it.
