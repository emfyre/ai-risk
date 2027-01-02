# AI risk and cyber watch

A dashboard of significant AI-related cyber cases made public since January 2026, plus notable government and regulator actions on AI risk.

This repository is a snapshot of the live dashboard, taken on 2 January 2027. Later updates to the live dashboard reach this repository only when a new snapshot is pushed.

## What it covers

- **168 cases**, in three groups:
  - **AI-assisted attacks:** attackers used AI, for example AI-written phishing or malware, deepfake or voice-clone fraud, or AI agents carrying out intrusions.
  - **Rogue, hijacked or breached AI:** AI systems that acted beyond their instructions or were turned against the organisation running them, for example through prompt injection, a poisoned AI supply chain, or data leaking through an AI tool, or AI companies and services that were broken into, including theft of their models or code.
  - **AI technical failures:** AI outages, harmful or wrong output, and AI agents that deleted data.
- **53 government and regulator actions:** laws and rules, guidance, investigations, security advisories, warnings to financial firms, government plans and international statements.

Coverage: cases and actions made public since 1 January 2026, with news checked up to 2 January 2027. Every case and action was rechecked against its sources on 29 December 2026, and new cases and actions were added on 30 and 31 December 2026 and 2 January 2027.

## How cases were chosen and labelled

- This is a sourced selection of significant cases, not a full count. Every case and action links to at least one named source.
- Significant means at least one of these: a named organisation was hit, money was lost, data was exposed or deleted, a public service was disrupted, a regulator or police acted, or a security firm or AI company reported a new kind of AI attack with real victims or a working tool. Research demos and product flaws found before anyone was harmed are left out.
- **Status:** *Confirmed* means the organisation, a regulator, police or a government confirmed the incident. *Reported* means it appears in the press or a security firm's report without such a statement. *Claim only* means a self-report or criminal claim that could not be checked.
- **How sure is the AI link?** *Confirmed by victim or authority*, *Named by a security firm or AI company*, *Suspected or claimed*, or *AI was the target* (AI was what the attackers reached or stole, and no source says AI was used in the attack). Suspected and claimed AI links are labelled as such.
- Summaries are written in our own words. Check the linked sources before relying on a case.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | Standalone dashboard. Open it in a browser, or serve it with GitHub Pages. It has the data and the d3 chart library built in, and works offline. |
| `data/incidents.json` | The 168 cases. |
| `data/measures.json` | The 53 government and regulator actions. |
| `dashboard/page.html` | The page code of the live dashboard. It runs on Claude's dashboard framework, so it does not open as a working page on its own. |

### Case fields

`id`, `date`, `date_approx` (true when only the month is known), `month`, `month_num`, `org`, `country`, `region`, `sector`, `category`, `type`, `impact`, `status`, `ai_link`, `actor`, `summary`, `records`, and up to two sources (`s1`/`u1`, `s2`/`u2`). Fields that can hold several values (`country`, `region`, `sector`) separate them with `; `.

### Government action fields

`id`, `date`, `date_approx`, `month`, `month_num`, `body`, `title`, `country`, `region`, `kind`, `topic`, `status`, `summary`, and up to two sources (`s1`/`u1`, `s2`/`u2`).

## Using the dashboard

Filters can be combined. Pressing a bar in a chart filters the list to that value, and pressing it again clears it. The page opens in dark mode, with one button at the top to switch between dark and light.

## Third-party code

`index.html` bundles [d3](https://d3js.org) v7.9.2, Copyright 2010-2026 Mike Bostock, under the ISC licence. The licence text is in a comment at the top of the file.
