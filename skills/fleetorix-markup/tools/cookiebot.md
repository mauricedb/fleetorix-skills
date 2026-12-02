# Cookiebot

Read this file when step 1 finds Cookiebot's markup or Cookiebot's own tag.

## Markers

- `data-cookieconsent`: Cookiebot's categories, a comma-separated list.
- `data-cookieblock-src`: the URL of an iframe, image, video or audio Cookiebot holds back.
- `type="text/plain"` on a script with `data-cookieconsent`: Cookiebot holds the script back.
- Cookiebot's own tag: `consent.cookiebot.com` or `consent.cookiebot.eu`, such as `<script id="Cookiebot" src="https://consent.cookiebot.com/uc.js" data-cbid="…">`, with its `data-blockingmode`.

When Cookiebot's tag has `data-blockingmode="auto"`, Cookiebot held the site's scripts back by itself, so its third-party tags probably carry no Cookiebot markup. Tell the developer so in step 1, handle those tags as unmarked in step 3, and add the warning to **Check these** in the report.

## Mapping

Read the categories from `data-cookieconsent` and look them up:

| Cookiebot | Fleetorix |
| --- | --- |
| `data-cookieconsent="preferences"` | `data-fleetorix-category="functional"` |
| `data-cookieconsent="statistics"` | `data-fleetorix-category="analytics"` |
| `data-cookieconsent="marketing"` | `data-fleetorix-category="marketing"` |
| `data-cookieconsent="statistics, marketing"` | `data-fleetorix-category="marketing"`, the strictest of them: flag it in the report |
| `data-cookieconsent="necessary"` | No category: a normal running tag with a source comment |
| `data-cookieconsent="ignore"` | No category: a normal running tag with a source comment |

With several Cookiebot categories (`necessary` and `ignore` don't count), Cookiebot doesn't document what the combination means. Flag the tag in the report for the developer to check the choice or split the tag.

## Converting

Convert as **Converting a consent tool's markup** in `SKILL.md` says, with these Cookiebot details:

- Replace `data-cookieconsent` with `data-fleetorix-category`, or remove it from a tag that runs without consent.
- An iframe, image, video or audio that gets a Cookie Category: move `data-cookieblock-src` (or `src`) to `data-src`.
- A tag that runs without consent: move `data-cookieblock-src` back to `src`. Its source comment reads, for example, `<!-- Cookiebot marked this tag "necessary": it runs without consent. -->`.

Done when no `data-cookieconsent` or `data-cookieblock-src` is left in the source.

## Not handled

Also search for `Cookiebot.`, `CookiebotOnAccept`, `CookiebotOnDecline` and `CookiebotOnConsentReady`, and list each hit with its pointer:

- **Cookiebot's JavaScript API** (`Cookiebot.consent.*`, `Cookiebot.consented`, `CookiebotOnAccept`, `CookiebotOnDecline`, `CookiebotOnConsentReady`): Fleetorix offers no consent API to page code. Move the code that waits for consent into an inline Gated Script of the matching Cookie Category; Fleetorix reloads the page when the Visitor withdraws consent.
- **Cookiebot loaded from Google Tag Manager** (the Cookiebot CMP tag): remove that tag from the container, and install the Snippet Tag in the site's `<head>`.
- **GTM triggers on Cookiebot's `cookie_consent_update` event:** they no longer fire. Check the container's triggers.
