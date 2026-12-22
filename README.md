# Fleetorix skills

Agent skills for [Fleetorix](https://www.fleetorix.com), the cookie banner for developers and agencies with several sites.

## fleetorix-markup

Your coding agent marks up the third-party scripts, iframes, images, video and audio in your site's own source (HTML, JSX, templates), so Fleetorix's banner runs them only after consent. Switching from Cookiebot, CookieScript, CookieYes, OneTrust, Iubenda, Didomi, Klaro, Complianz, WPConsent, CookieFirst or Finsweet Cookie Consent? It converts that tool's markup (such as Cookiebot's `data-cookieconsent`) to Fleetorix's and replaces its tag with your Fleetorix tag.

The agent leaves every change in your working tree for you to review, and ends with a report of what it changed, why, and what it couldn't handle. Converting the markup doesn't make a site compliant: you still decide what each tag does and which category it needs.

### When to use it

- **Installing Fleetorix on a site** whose HTML, JSX or templates load third-party scripts, iframes, images, video or audio: analytics, ad pixels, chat widgets, embedded videos and maps.
- **Switching a site from Cookiebot, CookieScript, CookieYes, OneTrust, Iubenda, Didomi, Klaro, Complianz, WPConsent, CookieFirst or Finsweet Cookie Consent to Fleetorix**: the agent converts the tool's markup tag by tag and swaps the tool's own tag for Fleetorix's. A site with leftover markup of an older tool too gets both converted.
- **Adding a new third-party tag later**: ask the agent to mark up just that tag, or to check the site for tags that still load without consent.

### Before you start

- The site's source in a repository your coding agent can read and edit. Commit or stash your own changes first, so the agent's diff stands on its own.
- Optional, for the last step: your Domain's Snippet Tag, from the Installation tab in the [Fleetorix dashboard](https://dashboard.fleetorix.com). Without it the agent does all the markup and leaves the old consent tool's tag in place, listed as still to replace.

### What happens

1. The agent searches the source for every third-party tag and every piece of another consent tool's markup, and lists them.
2. It converts the tags the other tool marked, mapping each of its categories to a Fleetorix Cookie Category (`functional`, `analytics` or `marketing`), leaving the tag running where the tool let it run without consent, or asking you where the tool's category names none.
3. It matches the remaining tags against Fleetorix's vendor list, and asks you for the category of each tag it doesn't recognise. It never guesses one.
4. It asks for your Snippet Tag and puts it where the old consent tool's tag was.
5. It reports what it changed and why, what to check, and what it couldn't handle. Nothing is committed.

### Example prompts

- "Switch this site from Cookiebot to Fleetorix."
- "We're moving from CookieScript to Fleetorix. Convert the markup."
- "Replace CookieYes with Fleetorix on this site."
- "We're on OneTrust. Switch the site to Fleetorix."
- "Mark up the third-party scripts and embeds in this site for Fleetorix."
- "I added a YouTube embed to the pricing page. Gate it with Fleetorix."
- "Find the tags in this site that still load before consent, and gate them with Fleetorix."

### When it won't help

The agent lists these in its report with a pointer, and leaves them for you:

- Tags that live outside the source, such as tags configured in Google Tag Manager or a CMS admin. Gate the GTM container snippet itself, and set the rest up where they live.
- Tags injected from JavaScript, including Next.js `<Script>`: they run as soon as they are injected, so they carry no Fleetorix markup.
- Code that calls another consent tool's JavaScript API or listens for its events (`Cookiebot.consent`, `CookieScript.instance` and the like): Fleetorix has no consent API for page code.

## Install

With the [skills CLI](https://skills.sh), for Claude Code, Cursor, Codex and other agents:

```sh
npx skills add mauricedb/fleetorix-skills
```

As a Claude Code plugin:

```text
/plugin marketplace add mauricedb/fleetorix-skills
/plugin install fleetorix-markup@fleetorix-skills
```

Then ask your agent, for example: "Switch this site from Cookiebot to Fleetorix."

## Without a coding agent

Paste your tags into the converter in the [Fleetorix dashboard](https://dashboard.fleetorix.com): Get started, then the Scripts tab.

## About this repository

The files here are generated and published by Fleetorix. Report a problem through [fleetorix.com](https://www.fleetorix.com/contact).

## Licence

[MIT](LICENSE)
