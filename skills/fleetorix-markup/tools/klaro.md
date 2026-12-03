# Klaro

Read this file when step 1 finds Klaro's markup, its configuration or its own tag. Klaro is open source (by KIProtect), and sites often host a copy of it themselves.

## Markers

- `data-name="<service>"` with `data-src` (the held-back URL) or with `type="text/plain"`: Klaro holds the tag back until the Visitor accepts that service. `data-name` alone is any site's attribute, not Klaro's.
- `data-type` on such a script: the script's own `type`.
- Scripts, iframes and images: a script has `type="text/plain"`; an iframe or image has no `type`, just `data-src`.
- `<link data-name="…" data-href="…">`: a held-back stylesheet (see **Not handled**).
- The configuration: `klaroConfig` (or the name in the loader tag's `data-config`), with a `services` list (`apps` in older versions). It is often its own file, such as `config.js` or `klaro-config.js`.
- Klaro's own tag: `klaro.js` or `klaro-no-css.js`, from `cdn.kiprotect.com/klaro/<version>/`, `api.kiprotect.com/v1/privacy-managers/<id>/klaro.js` or a copy on the site itself.

Klaro has no automatic blocking, so nothing extra goes in **Check these** for it.

## Mapping

A tag's `data-name` names a service, never a category. Find `klaroConfig` in the repository and, for each tag, the service whose `name` is its `data-name`. Then:

1. A service with `required: true` or `optOut: true` runs without consent, whatever its purposes.
2. Otherwise, look up each of its `purposes`:

| Klaro | Fleetorix |
| --- | --- |
| `purposes: ['functional']` | `data-fleetorix-category="functional"` |
| `purposes: ['analytics']` | `data-fleetorix-category="analytics"` |
| `purposes: ['marketing']` | `data-fleetorix-category="marketing"` |
| `purposes: ['analytics', 'marketing']` | `data-fleetorix-category="marketing"`, the strictest of them: flag it in the report |
| A service with `required: true` | No category: a normal running tag with a source comment |
| A service with `optOut: true` | No category: a normal running tag with a source comment |
| Any other purpose key, such as `advertising` or `livechat` | Unknown, you choose: ask the developer in step 3 |

Only a purpose key that is exactly one of Fleetorix's Cookie Category names maps to it. For any other key, the site chose its own name, so show its title from the config's `translations` (`purposes`) as a hint in step 3's batched question, and suggest no category.

**No configuration in the repository** (a privacy manager hosted at `api.kiprotect.com`, or one the site loads from elsewhere): every Klaro tag is unknown. Say so in **Check these**.

**Several purposes:** a service with `purposes: ['analytics', 'marketing']` gets the strictest. Flag it in **Check these**. Klaro asks for consent per service, not per purpose, so there is nothing to split.

## Converting

Convert as **Converting a consent tool's markup** in `SKILL.md` says, with these Klaro details:

- Remove `data-name`, and add `data-fleetorix-category` to a tag that gets a Cookie Category.
- A script: `type="text/plain"` and `data-src` stay. A `data-type` of `text/javascript` can go; another one, such as `module`, stays as `data-type`.
- An iframe or image: its `data-src` stays where it is.
- A tag that runs without consent: drop `type="text/plain"`, move `data-src` back to `src` and `data-type` back to `type`. Its source comment reads, for example, `<!-- Klaro marked this tag as the required service "stripe": it runs without consent. -->`.

Done when no `data-name` is left on a converted tag.

## Klaro's own tag

In step 4, propose removing the `klaro.js` tag and the `klaroConfig` script or file. When a service in the configuration has a `callback` with code of the site's own, leave the configuration and list it under **Not handled** instead.

## Not handled

Also search for `callback` in the configuration, `klaro.` in scripts and `<link` with `data-href`, and list each hit with its pointer:

- **A service's `callback`:** Fleetorix offers no consent API to page code. Take the code out of the callback and put it in an inline Gated Script of the service's Cookie Category.
- **`<link data-name data-href>` stylesheets:** Fleetorix doesn't gate stylesheets. Leave them, and list them.
- **Calls to Klaro's JavaScript API** (`klaro.` in scripts): Fleetorix offers no consent API to page code. A "cookie settings" link that opens Klaro's dialog can open Fleetorix's banner again with a `data-fleetorix-open` attribute on the link instead.
