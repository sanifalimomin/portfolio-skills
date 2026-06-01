# sanif-skills

A Claude Code plugin marketplace by Sanif Ali Momin.

## Plugins

### portfolio-from-profiles
Build a modern, animated personal portfolio website from a user's GitHub and
LinkedIn profiles. Scaffolds a **React + Vite + Tailwind CSS v4 + Framer Motion**
single-page app with Hero, About, Skills, Experience, Hackathons, Projects,
Education, Recommendations, and Contact sections — plus scroll-triggered
animations, a dark theme, and live GitHub stats.

It also encodes the non-obvious gotchas that break naive attempts (lucide-react
brand icons, Tailwind v4 `@import` order, github-readme-stats rate limits,
LinkedIn bot-blocking, Framer Motion scroll-reveal patterns, and adapting
21st.dev components to JSX).

## Installation

In Claude Code:

```
/plugin marketplace add sanifalimomin/portfolio-skill
/plugin install portfolio-from-profiles@sanif-skills
```

> Replace `sanifalimomin/portfolio-skill` with your own `owner/repo` if you fork
> or rename the repository.

Once installed, the skill triggers on phrases like *"create a portfolio"*,
*"build a portfolio site"*, or *"make a personal website from my GitHub/LinkedIn"*.

## Usage

Provide your GitHub URL, LinkedIn URL, and target folder. Because LinkedIn blocks
automated scraping, paste your LinkedIn recommendations when asked. The skill
plans the design, scaffolds the app, builds every section from your scraped
profile data, verifies the build, and deploys to Vercel.

## What you get

- **Stack:** React + Vite + Tailwind CSS v4 + Framer Motion + lucide-react
- **Sections:** Navbar (scroll-spy + progress bar), Hero (rotating title,
  shimmer badge), About (live GitHub stats + spring counters), Skills,
  Experience (timeline), Hackathons, Projects, Education, Recommendations
  (draggable testimonial deck), Contact, Footer
- **Animations:** scroll-triggered reveals, staggered grids, springy hovers,
  blur-fade section intros, cursor-follow spotlight cards
- **Deploy:** `vercel.json` + a complete Vercel guide (CLI and GitHub routes)

## Skill reference files

| File | Purpose |
|------|---------|
| `SKILL.md` | Workflow, gotchas, example, publishing notes |
| `references/setup.md` | `vite.config.js`, `index.css`, `vercel.json` |
| `references/components.md` | Copy-paste code for every component |
| `references/gotchas.md` | 13 hard-won pitfalls + fixes |
| `references/verify.md` | Build gate + Playwright screenshot check |
| `references/deploy.md` | Full Vercel deployment (CLI + dashboard) |

## Repository layout

```
portfolio-skill/
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   └── portfolio-from-profiles/
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           └── portfolio-from-profiles/
│               ├── SKILL.md
│               └── references/
│                   ├── setup.md
│                   ├── components.md
│                   ├── gotchas.md
│                   ├── verify.md
│                   └── deploy.md
├── LICENSE
└── README.md
```

## License

MIT © Sanif Ali Momin
