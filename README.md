# Official Website of Birendra Open Source Club

Made possible with the contributions of the BOSC community. 🚀

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command           | Action                                       |
| :---------------- | :------------------------------------------- |
| `npm install`     | Installs dependencies                        |
| `npm run dev`     | Starts local dev server at `localhost:4321`  |
| `npm run build`   | Build your production site to `./dist/`      |
| `npm run preview` | Preview your build locally, before deploying |

## 👀 Want to contribute?

Feel free to check [Contribution Methods](CONTRIBUTING.md) and follow [Code of Conduct](CODE_OF_CONDUCT.md) before contributing.

**Make sure that Prettier is installed in your text editor.** Prettier alone will not format Astro files correctly, so add this to your VS Code `settings.json` (the npm plugins are already handled by `devDependencies`):

```json
{
  "prettier.documentSelectors": ["**/*.astro"],
  "[astro]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

Also install the Astro extension by opening the VS Code command palette (`Ctrl+P`) and running:

```
ext install astro-build.astro-vscode
```

**Heads up for dev mode:** The search bar won’t magically work until you build the site first. Don’t worry `npm postinstall` takes care of an initial build right after installing. But if you add new content, you’ll need to run `npm run build` again so it gets indexed.
Want the geeky details? Check out [astro-pagefind](https://github.com/shishkin/astro-pagefind)

## Issues

If you do not find the issue you are looking for, please create a new [issue](https://github.com/b0sc/b0sc.github.io/issues/new?assignees=&labels=&projects=&template=custom.md&title=) after reviewing our [website](https://bosc.org.np/).

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details

## 🌟 Resources

- [Astro documentation](https://docs.astro.build).
  - `npm run astro ...` Run CLI commands like `astro add`, `astro check`
  - `npm run astro -- --help` Get help using the Astro CLI

## Project Structure

The site is built with [Astro](https://astro.build) and [Tailwind CSS](https://tailwindcss.com).

```text
.
├── .github/                  # Issue and pull request templates
├── public/                   # Static assets served as-is (images, icons, logos)
│   ├── brand/                # Logo variants and the downloadable brand kit
│   ├── blogs_assets/<post>/  # Images for a blog post; folder name matches the post's file name
│   ├── events/<id>/          # Event photos; <id> matches the event id in src/data/events.json
│   └── team/, mentors/, ...  # Profile pictures and other images
├── src/
│   ├── components/           # Reusable Astro components
│   │   ├── Cards/            # Card components (articles, events, members, ...)
│   │   ├── Icons/            # SVG icon components
│   │   └── TopEvent/         # Sections of the home page "events" block
│   ├── content/
│   │   ├── blog/             # Blog articles in Markdown
│   │   └── documents/        # Club documents (constitution)
│   ├── data/                 # JSON data (events, team, notes, opportunities, ...)
│   ├── layouts/
│   │   └── Layout.astro      # Base HTML layout used by every page
│   ├── pages/                # File-based routes (see below)
│   ├── styles/               # Global styles and theme tokens
│   ├── utils/                # Helper functions
│   └── content.config.ts     # Content collection schema for blog articles
├── astro.config.mjs
└── tailwind.config.mjs       # Brand colors, breakpoints and fonts
```

### Routes

| Route                         | Source                                             |
| :---------------------------- | :------------------------------------------------- |
| `/`                           | `src/pages/index.astro`                            |
| `/about`                      | `src/pages/about.astro`                            |
| `/explore`                    | Redirects to `/explore/articles`                   |
| `/explore/<section>`          | `src/pages/explore/*.astro` (sidebar: `src/components/ExploreNav.astro`) |
| `/explore/achievements`       | `src/data/achievements.json`                       |
| `/explore/alumni`             | `src/data/team.json` (`immediate-past` + `alumni`, grouped by tenure) |
| `/explore/article/<slug>`     | `src/content/blog/*.md`                            |
| `/explore/events/<id>`        | `src/data/events.json`                             |
| `/notes/<faculty>/<semester>` | `src/data/notes-<faculty>.json`                    |
| `/internships`                | `src/data/internships.json`                        |
| `/mentorship`                 | `src/pages/mentorship/`                            |
| `/brand`                      | `src/pages/brand.astro` (logos in `public/brand/`) |
| `/privacy`                    | `src/pages/privacy.astro`                          |
| `/terms`                      | `src/pages/terms.astro`                            |
| `/data-deletion`              | `src/pages/data-deletion.astro`                    |
| `/blogs/...`                  | Legacy URLs that redirect to `/explore/...`        |

### Adding content

- **Blog article:** add `src/content/blog/<slug>.md` using kebab-case for the file name. The frontmatter fields (`title`, `pubDate`, `author`, `authImage`, `coverImage`, `slug`, `summary`, `type`) are validated by `src/content.config.ts`. Put images in `public/blogs_assets/<slug>/` and reference them with site-absolute paths such as `/blogs_assets/<slug>/cover.png`. Do not prefix paths with `/public`.
- **Event:** add an entry to `src/data/events.json` and put its photos in `public/events/<id>/`.
- **Member, executive or alumni:** edit `src/data/team.json`. Write titles as `Role | YYYY-YYYY` (for example `President | 2025-2026`): the alumni page groups people by the tenure after the `|`. At each handover, move the outgoing committee's president and secretary into `immediate-past` (shown on the home page and the alumni page) and the previous `immediate-past` entries into `alumni`.
- **Achievement:** add an entry to `src/data/achievements.json` (`id`, `date` as `YYYY-MM-DD`, `title`, `event`, `category`, `team`, `summary`, optional `image`, and `links` to the official announcement and the code). The newest one is featured on the home page; all of them appear on `/explore/achievements`.
- **New `/explore` section:** add `src/pages/explore/<section>.astro` that renders `<ExploreNav />`, then add the link to `navLinks` in `src/components/ExploreNav.astro`. Add the section name to the `tabs` list in `src/pages/blogs/index.astro` so old `/blogs#<section>` links still land on it.
- **Opportunity:** add an entry to `src/data/opportunities.json`. Link only to the official page, describe only what that page says, and set `lastVerified` to the date you checked it. `deadline` (optional, `YYYY-MM-DD`) floats the card to the top until that date passes.
- **Notes:** each program has `src/data/notes-<program>.json` with its official `curriculum` link, `studySites` and per-course `pastQuestionsLink` / `notesLink`. Free courses and books are matched to courses by name through `src/data/learning-resources.json`, so add a topic and a `rules` pattern there instead of repeating links per course.
- **Constitution and other club documents:** edit the Markdown in `src/content/documents/`.

### Styling

- Use the brand colors from `tailwind.config.mjs`: `lime-500` for accents and `zinc-900` for primary buttons. They extend Tailwind's default palette, so standard utilities also work.
- Pages under `/explore` use the CSS theme tokens (`--text-color`, `--text-muted`, ...) defined in `src/styles/global.css`.

### Policy pages and the social media apps

`/privacy`, `/terms` and `/data-deletion` are the URLs registered with the club's Meta app (**BOSC Access**) and LinkedIn apps. Meta requires them for the app to stay in Live mode, so keep these URLs stable, and update the policy text and its "Last updated" date if the apps start doing anything new with data. The app icon uploaded to Meta is `public/brand/bosc-app-icon-1024.png`.
