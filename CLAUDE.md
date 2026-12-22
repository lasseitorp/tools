# CLAUDE.md

Static site of small device-testing pages, live at https://tools.mclachlan.se. The README covers layout, running locally and the contributor rules; this file holds the conventions the pages follow that the README does not spell out.

## Shipping

- **A push to `main` deploys to production** (`.github/workflows/deploy.yml`). Work on a branch (`dev` by convention) and merge through a pull request.
- Commit messages: a short imperative summary ("Add the media features tool", "Contrast checker: stop iOS Safari zooming into the hex fields"), prefixed with the tool's name when the change touches one tool. For anything beyond a one-liner, add a body of `-` bullets saying what changed and why.
- **Every change to the site that reaches `main` gets a release tag.** A docs-only change, one that touches nothing but `README.md`, `CLAUDE.md` or `LICENSE`, ships without one, and its changes appear in no release notes. Once a change to the site is merged, bump from the latest tag (`git tag -l --sort=-v:refname | head -1`) using semver:
  - **minor** (`v1.3.0` → `v1.4.0`): a new tool, a new landing-page section, or a feature a visitor can see;
  - **patch** (`v1.3.0` → `v1.3.1`): fixes and small tweaks to existing pages;
  - **major**: only when existing URLs move or a tool is removed.

  Tag the commit on `main` that deploys it, with an annotated tag whose message is the tag name, then publish a GitHub release of the same name:

  ```sh
  git tag -a v1.4.0 -m v1.4.0 && git push origin v1.4.0
  gh release create v1.4.0 --title v1.4.0 --notes-file notes.md
  ```

  Release notes are for visitors, not developers. Open with `## New tool: <Name>` or `## Fixes since <previous version>`, then `-` bullets that lead with a bold phrase, naming the tool (`**Contrast checker:** …`) when there are several. Link a new tool's live URL. Put changes made on the server (outside this repo) in a closing line of their own. One release can cover several merged changes.

## Pages

- **One self-contained `index.html` per tool**, with inline CSS and JavaScript. No dependencies, frameworks, CDNs or build step.
- **Head tags**: copy the full set from an existing tool page, including the favicon and manifest links. The title reads `Tool name — what it does` with an em dash, and the same text goes in `og:title` and `twitter:title`; one description is reused in `description`, `og:description` and `twitter:description`. `og:locale` is `en_GB`. Canonical and `og:url` are `https://tools.mclachlan.se/<folder>/`.
- **Links**: tools are linked as folder URLs with a trailing slash (`size-box/`), the way home is `/`, and assets use root paths (`/favicons/...`). Pages therefore only work through a server (`ddev launch`, or `python3 -m http.server 8000`).
- **External links** open in a new window: `target="_blank" rel="noopener"`, plus `<span class="visually-hidden"> (opens in a new window)</span>` in the link text.
- **Back-to-tools button**: the `BACK TO TOOLS` CSS block (`.back-home`, `--bh-*`) is identical in every tool page. A change to it goes into every tool page. A page that needs it to differ adds an override after the block, as `size-box` does with `--bh-inset`; content that has to stay clear of the button uses `--bh-clear`.
- **Accessibility**: honour `prefers-reduced-motion` for any animation, keep visible `:focus-visible` rings, and give form fields a font size of at least 16px so iOS Safari does not zoom into them.
- **Copy** is in British English (colour, licence, centre), plain and short, in the voice of the existing card descriptions.

## Adding or changing a listed item

**The README's tables mirror the landing page's cards.** In the same commit that adds a card or link to `index.html`, whether a tool or another project, add its row to the matching README table, in the same order as the cards and with the card's description as the text. Before committing a change to `index.html`, check that each table lists exactly the cards in its section.

- **New tool**: follow README "Add a tool" (folder, head tags, card in `index.html`, `sitemap.xml`), and also add a row to the README's tools table.
- **Other projects** (things hosted elsewhere, such as GitHub repos): a card in the "Other projects" section of `index.html` and a row in the README's "Other projects" table. They do not go in `sitemap.xml`.
- When a tool's behaviour changes, update its description in all three places it appears: the page's head tags, its card in `index.html`, and its README row.

## Testing

Open the changed page through a server and check it at phone and desktop widths, in light and dark mode. Real-device testing is the point of the site: when a change affects layout, viewport or input, say in the pull request that it still needs checking on a phone, unless that was done.
