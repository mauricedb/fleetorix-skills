# Complianz

Read this file when step 1 finds Complianz: its markup, the plugin, or its banner script. Complianz is a WordPress plugin.

## Where its markup is

Complianz's cookie blocker writes its markup into the page while WordPress serves it. So in a theme's templates, the third-party tags it holds back usually look **unmarked**, and step 3 has to catch them. Complianz markup in the repository is markup a developer wrote by hand, or a saved copy of a served page.

## Markers

- `data-category="<category>"` together with `data-service="<service>"`: Complianz holds the tag back until the Visitor accepts that category. Either attribute alone is any site's attribute, not Complianz's.
- A script: `type="text/plain"`, its URL in `data-cmplz-src`. A module also has `data-script-type="module"`. An inline script keeps its body.
- An iframe or image: its URL in `data-src-cmplz`, with `src="about:blank"` as a placeholder. Complianz also adds `cmplz-*` classes, `data-cmplz-target`, `data-placeholder-image`, and `data-deferlazy` in place of `loading="lazy"`.
- `data-waitfor` on a script: it waits for another script to load first (see **Not handled**).
- `<link data-category="…" data-href="…">`: a held-back stylesheet (see **Not handled**).
- The plugin: a `wp-content/plugins/complianz-gdpr/` folder, or `complianz-gdpr` in `composer.json`. On a served page: its banner script `…/complianz-gdpr/cookiebanner/js/complianz.min.js` and `data-cmplz` on `<body>`.

Complianz blocks known third-party tags by itself when its cookie blocker is on. Always add to **Check these** in the report: once the plugin is gone, every tag it held back loads without consent until it is gated. A served page of the site, in the browser's view-source, shows which tags those were: they carry `data-cmplz-src` or `data-src-cmplz`.

## Mapping

Read the category from `data-category` and look it up:

| Complianz | Fleetorix |
| --- | --- |
| `data-category="preferences"` | `data-fleetorix-category="functional"`, the closest: Fleetorix has no category of that name |
| `data-category="statistics"` | `data-fleetorix-category="analytics"` |
| `data-category="marketing"` | `data-fleetorix-category="marketing"` |
| `data-category="functional"` | No category: a normal running tag with a source comment |
| Any other `data-category` value, or a tag with `data-service` but no `data-category` | Unknown, you choose: ask the developer in step 3 |

A tag with `data-service` but no `data-category` names a service of the plugin's own list, never a category. Show its service name as a hint in step 3's batched question, and suggest no category.

## Converting

Convert as **Converting a consent tool's markup** in `SKILL.md` says, with these Complianz details:

- Remove `data-category`, `data-service`, `data-cmplz-target`, `data-placeholder-image` and the `cmplz-*` classes (keep the tag's other classes, and drop the `class` attribute when none is left). Add `data-fleetorix-category` to a tag that gets a Cookie Category.
- A script: `type="text/plain"` stays, `data-cmplz-src` becomes `data-src`, and a `data-script-type` becomes `data-type`.
- An iframe or image: `data-src-cmplz` becomes `data-src`. Drop the `src="about:blank"` placeholder, and turn `data-deferlazy` back into `loading="lazy"`.
- A tag that runs without consent (`functional`): drop `type="text/plain"` and the placeholder, and put its URL in `src`. Its source comment reads, for example, `<!-- Complianz marked this tag "functional": it runs without consent. -->`.

Done when no `data-cmplz-src`, `data-src-cmplz`, or `data-category` with `data-service`, is left on a converted tag.

## Complianz's own tag

The plugin adds its banner itself, so there is no tag in the templates to remove. In step 4, propose deactivating and removing the plugin once the Snippet Tag is in place: from WordPress's Plugins screen, or by removing `complianz-gdpr` from `composer.json` or its plugin folder when the repository holds them. The developer does this; don't delete the plugin folder yourself.

## Not handled

Also search for `cmplz_` and `complianz` in the theme's PHP and JavaScript, and list each hit with its pointer:

- **Scripts in Complianz's settings:** a site owner can list scripts for Complianz to add once a category is accepted, and more to block. They are saved in the WordPress database, not the repository. Ask the developer to copy each one into the theme as a Gated Script before removing the plugin.
- **The `cmplz_known_script_tags` filter** in a theme or plugin: it adds tags to Complianz's block list. Each tag it names needs marking up instead.
- **`data-waitfor`:** Fleetorix has no dependency between Gated Scripts. Check that the script it waits for is gated in the same Cookie Category and comes before it.
- **`<link data-category data-href>` stylesheets:** Fleetorix doesn't gate stylesheets. Leave them, and list them.
- **Calls to Complianz's JavaScript API** (`cmplz_has_consent`, `cmplz_accept_all` and the like) **and listeners for its events** (`cmplz_status_change`, `cmplz_enable_category`, `cmplz_fire_categories`, `cmplz_revoke`): Fleetorix offers no consent API to page code. Take the code that waits for consent out of the listener and put it in an inline Gated Script of the matching Cookie Category. A "manage consent" link can open Fleetorix's banner again with a `data-fleetorix-open` attribute.
- **Complianz's cookie policy and privacy pages:** WordPress pages the plugin generated. Leave them; the site owner replaces them.
