# Tools

Small pages for checking how things look and behave on real screens. Open one on the device you're testing.

Live at [tools.mclachlan.se](https://tools.mclachlan.se).

## The tools

| Tool | What it does |
| --- | --- |
| [Viewport reference](https://tools.mclachlan.se/viewport-reference/) | A kiosk shell that reads out viewport, screen size, pixel ratio and safe-area insets live, with touch-target sizes, breakpoints and a ready-made web manifest. |
| [Size box](https://tools.mclachlan.se/size-box/) | One big readout of the window's width and height, its orientation and pixel ratio. Updates as you resize or rotate. |
| [Portrait only](https://tools.mclachlan.se/portrait-only/) | A pattern for phone apps that only work upright. Turn a phone sideways and it swaps to a "please rotate" screen, while tablets stay untouched. |
| [Contrast checker](https://tools.mclachlan.se/contrast-checker/) | Pick a text colour and a background and see the WCAG contrast ratio, which levels it passes, and the nearest colour that would pass. |
| [Media features](https://tools.mclachlan.se/media-features/) | A live readout of what the device and its settings report to CSS: light or dark mode, reduced motion and transparency, contrast, forced colours, pointer and hover, colour gamut, HDR and display mode. |

## Other projects

| Project | What it does |
| --- | --- |
| [YAML Previewer](https://github.com/lasseitorp/YAMLPreviewer) | A macOS Quick Look extension for `.yaml` and `.yml` files. Select one in Finder and press Space to see it with syntax highlighting, in light or dark mode. Needs macOS 26.2 or later. |
| [Opening Hours](https://github.com/lasseitorp/opening_hours) | A Drupal module for a business's opening hours: a default week, date-range schedules for seasons, and single-day exceptions for holidays. Shows the week, today's hours or upcoming exceptions in blocks, in English or Swedish. Needs Drupal 11.4 or later. |

## How it's built

Each tool is a single self-contained HTML file with inline CSS and JavaScript. There are no dependencies and no build step.

```
.
├── index.html               # landing page
├── contrast-checker/index.html
├── media-features/index.html
├── portrait-only/index.html
├── size-box/index.html
├── viewport-reference/index.html
├── favicons/                # icons and web app manifest
├── LICENSE
├── README.md
├── robots.txt
└── sitemap.xml
```

## Run it locally

With [DDEV](https://ddev.com), start the site and open it in your browser:

```sh
ddev start
ddev launch
```

It runs at https://tools.ddev.site. To open a page directly, add its path, for example `ddev launch /size-box/`. Stop it with `ddev stop`.

Without DDEV, serve the folder with any static file server, then open http://localhost:8000:

```sh
python3 -m http.server 8000
```

Use a server rather than opening the HTML files directly: links such as `size-box/` and the icons in `/favicons/` only resolve through one. The Python server also lets you open the pages from a phone or tablet on the same network, at your computer's IP address.

## Add a tool

1. Create a folder with an `index.html`, for example `my-tool/index.html`.
2. Give it the same head tags as the other pages: a descriptive `<title>`, `description`, `robots`, `canonical`, Open Graph and Twitter tags. The canonical URL is `https://tools.mclachlan.se/my-tool/`.
3. Add a card for it in the tool list in `index.html`.
4. Add its URL to `sitemap.xml`.

## Contributing

Fixes and new tools are welcome. Fork the repo and open a pull request.

- **Open an issue first for a new tool,** so we can agree it fits before you build it. Small fixes can go straight to a pull request.
- **Keep each tool a single HTML file** with inline CSS and JavaScript: no dependencies, frameworks or build step.
- **Test on real devices.** These tools exist to show how pages behave on actual screens, so check your change on at least one phone as well as a desktop browser. Say in the pull request which devices and browsers you used.
- **Follow the steps in [Add a tool](#add-a-tool)** so a new page is linked from the landing page and indexed.

By contributing, you agree that your contribution is licensed under the [MIT licence](LICENSE).

## Licence

[MIT](LICENSE)
