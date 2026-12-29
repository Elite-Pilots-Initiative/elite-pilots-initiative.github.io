# EPI Operational Resources

Player-built tools and operational resources for Elite Dangerous from the Elite Pilots Initiative.

**[Visit the EPI Operational Resources site](https://elite-pilots-initiative.github.io/).**

The site is a lightweight static landing page for tools maintained in independent project repositories. The first tool is [Operations Megaship Maps](https://elite-pilots-initiative.github.io/Operations-Megaship-Maps/), which has its own [source repository and issue tracker](https://github.com/Elite-Pilots-Initiative/Operations-Megaship-Maps).

## Project stewardship

EPI Operational Resources brings together independently maintained projects. Each project's maintainers determine its direction, contribution practices, releases and ongoing development. The Elite Pilots Initiative provides shared visibility, infrastructure and coordination without assuming day-to-day control.

Projects may be hosted within the EPI GitHub organization or independently, with a link from the EPI site. For repositories hosted within EPI, organization owners retain administrative access for organizational continuity and security, not routine project governance.

## Maintaining the site

GitHub Pages publishes the root of the `main` branch. No build step, package installation, or external framework is required. To preview a working copy, run `python -m http.server 8000` from the repository directory and open `http://localhost:8000/`.

To add another tool:

1. Create and maintain its own repository, including its own contributors, issues, and deployment workflow.
2. Publish its web interface, for example as a GitHub Pages project site, and confirm the deployed URL works.
3. Add a tool card to the available tools section in `index.html`, with the project site as its prominent link and a concise, accurate description. Place its source repository link in the Developers & Collaborators section.
4. Test the links, assets, desktop and mobile layouts before opening a pull request. Keep the landing page useful even when a tool is maintained independently.

## Branding and asset provenance

The EPI logo files are resized copies of the existing Operations Megaship Maps viewer assets. The Command Deck preview is a PNG render of the original Command Deck SVG, not a new map or a replacement for the viewer. Maps by CMDR Indy Novascend; viewer by CMDRs Indy Novascend and Jules Vector.

Original assets and the upstream GPL-3.0 license are available in the [Operations Megaship Maps repository at the source revision](https://github.com/Elite-Pilots-Initiative/Operations-Megaship-Maps/tree/cc552e5c726169df62f9fdcf8ab7f093810f87aa). The original [map source](https://github.com/Elite-Pilots-Initiative/Operations-Megaship-Maps/blob/cc552e5c726169df62f9fdcf8ab7f093810f87aa/maps/megaships/decks/Ops-Megaship_Command.svg) and [branding assets](https://github.com/Elite-Pilots-Initiative/Operations-Megaship-Maps/tree/cc552e5c726169df62f9fdcf8ab7f093810f87aa/dist/assets/img) are retained there; the upstream license is reproduced in `assets/LICENSE` for these copied assets.

Elite Dangerous and its associated names, assets, and intellectual property belong to Frontier Developments plc and their respective rights holders. This is an unofficial fan-created project, not affiliated with or endorsed by Frontier Developments.
