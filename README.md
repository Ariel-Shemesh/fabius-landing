![Fabius Web — beetles follow a luminous green path across a landscape of paper bridges](.github/assets/cover.jpg)

# Fabius Web · Interactive skill map

[Explore the site](https://fabius-landing.vercel.app) · [Skill guide](https://fabius-landing.vercel.app/skills) · [Get the Fabius plugin](https://github.com/Ariel-Shemesh/fabius)

Choose a beetle on the map to explore its skill. Then follow a request through the router and Parcus to the two specialists chosen for the task. The site explains how Fabius makes that choice and gives visitors installation steps for Claude Code, Codex and Grok Build.

<p>
  <img src=".github/assets/tech-javascript.svg" alt="JavaScript" height="30" />
  <img src=".github/assets/tech-html5.svg" alt="HTML5" height="30" />
  <img src=".github/assets/tech-css.svg" alt="CSS" height="30" />
</p>

## Three routes through the same map

| Sample request | Specialist pair |
| --- | --- |
| Design an uploader that can resume after an outage | Disciplina and Machina |
| Check the chance of rolling a six in three attempts | Scientia and Disciplina |
| Compare studies of training data quality | Scientia and Doctrina |

The prompts and routes live in [app.js](assets/landing/v3/app.js). The browser plays them locally without calling a model. The [skill guide](skills.html) follows a mobile form repair and describes all fifteen skills.

## Implementation

HTML carries the examples and installation instructions. CSS adapts the layout, and JavaScript draws the beetle network with the Canvas 2D API. Explore the map by pointer, touch or arrow keys. The animation responds to reduced-motion preferences.

The site requires no application build or sign-in. Node.js runs the repository checks. Vercel routing and response settings live in [vercel.json](vercel.json). Provider logos identify tools discussed on the site. They imply no partnership.

## Run locally

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

Open `http://127.0.0.1:8080`.

The static server previews files directly. For the skill guide, open `/skills.html` locally. Clean routes such as `/skills` rely on the hosting configuration.

## Source guide

| File | Purpose |
| --- | --- |
| [index.html](index.html) | Product page, routing examples, research and installation panels |
| [layout.css](assets/landing/v3/layout.css) and [showcase.css](assets/landing/v3/showcase.css) | Typography, responsive sections and motion |
| [network.js](assets/landing/v3/network.js) | Beetle map, task diagrams and closing illustration |
| [showcase.js](assets/landing/v3/showcase.js) | Scrollable model carousel |
| [styles.css](styles.css) and [skills.css](skills.css) | Shared page styles and the skill directory |
| [Privacy](privacy.html), [terms](terms.html) and [support](support.html) | Public information and setup help |

[DESIGN.md](DESIGN.md) records the visual direction. Keep product claims and paper references aligned with the source Fabius repository.

## Verification

```sh
node --test _checks/*.test.mjs
PROTECTION_BASE_URL=https://fabius-landing.vercel.app node --test _checks/protection.test.mjs
```

The first command runs offline. The second checks the deployed site, including search and retrieval access. Verify both Vercel project routes and `vercel.json` when changing crawler rules. An older project route can override the allow rules advertised by `robots.txt`.

Keep CSS and script cache keys in sync across pages. The preload for `network.js` must exactly match its deferred script URL. Refresh the content keys in `index.html` when editing files under `assets/landing/v3/` because the asset directory uses immutable caching. Rubik uses a Latin subset for the English pages and the original family for other scripts. Both files use the license in `assets/fonts/rubik/OFL.txt`.

Also inspect navigation, responsive layouts, keyboard access, reduced-motion behavior and public links in a browser. The automated protection checks do not verify that the website's demonstrations execute real agent tasks.

Original artwork and third-party materials retain their respective rights.
