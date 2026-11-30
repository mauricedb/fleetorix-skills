# Fleetorix skills

Agent skills for [Fleetorix](https://www.fleetorix.com), the cookie banner for developers and agencies with several sites.

## fleetorix-markup

Your coding agent marks up the third-party scripts, iframes, images, video and audio in your site's own source (HTML, JSX, templates), so Fleetorix's banner runs them only after consent. Switching from Cookiebot? It converts Cookiebot's markup (`data-cookieconsent`, `data-cookieblock-src`) to Fleetorix's and replaces Cookiebot's tag with your Fleetorix tag.

The agent leaves every change in your working tree for you to review, and ends with a report of what it changed, why, and what it couldn't handle. Converting the markup doesn't make a site compliant: you still decide what each tag does and which category it needs.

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
