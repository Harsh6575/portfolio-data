# portfolio-data

Content for [harshvansjaliya.com](https://harshvansjaliya.com). The site ([portfolio](https://github.com/Harsh6575/portfolio)) fetches these files from GitHub at request time, so content changes go live without redeploying the site.

## Layout

```
portfolio-data/
├── projects/        one Markdown file per project, read by the site
├── data/
│   └── skills.json  skills list (mirror of the site's constants, see below)
└── assets/
    └── Harsh_Vansjaliya_Resume.pdf   linked from the site as the resume
```

## How the site reads it

```mermaid
flowchart LR
    subgraph data["portfolio-data (this repo)"]
        P["projects/*.md"]
        R["assets/Harsh_Vansjaliya_Resume.pdf"]
        S["data/skills.json"]
    end
    subgraph site["portfolio (Next.js site)"]
        LP["lib/projects.ts"]
        CI["constants/info.ts"]
        CS["constants/skills.ts"]
    end
    P -- "GitHub API + raw files, cached 1h" --> LP --> PG["/projects pages"]
    R -- "raw URL link" --> CI --> RB["Resume link"]
    CS --> SK["Skills section"]
    S -. "not read, keep in sync by hand" .- CS
```

| File                                 | Read by             | How                                                                                                                                    |
| ------------------------------------ | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `projects/*.md`                      | `lib/projects.ts`   | Lists the folder through the GitHub contents API, fetches each file from `raw.githubusercontent.com`, and parses it with `gray-matter` |
| `assets/Harsh_Vansjaliya_Resume.pdf` | `constants/info.ts` | Linked directly by its raw URL                                                                                                         |
| `data/skills.json`                   | nothing             | The site renders skills from `constants/skills.ts`; keep the two in sync by hand                                                       |

Responses are cached for an hour (`revalidate: 3600`), so an update shows up on the site within about an hour of pushing to `main`.

## Project files

Each file in `projects/` is front matter followed by the long-form write-up shown on the project's page.

| Field          | Type                     | Notes                                                                                                                                        |
| -------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `title`        | string                   | Shown in the project list and as the page heading; text after `-` becomes the page subtitle                                                  |
| `slug`         | string                   | URL path (`/projects/<slug>`); defaults to the file name                                                                                     |
| `description`  | string                   | One short sentence, shown under the title in the project list                                                                                |
| `category`     | string                   | One of `Product`, `Professional`, `Backend`, `Early work`; shown only when `role` is missing                                                 |
| `role`         | string                   | What I owned, e.g. `Solo, independent product` or `Sole frontend developer, Algo Acharya`; shown in the project list and on the project page |
| `status`       | string                   | e.g. `Completed`, `In Progress`, `Professional Project`                                                                                      |
| `date`         | string                   | e.g. `"Nov 2025 - May 2026"`                                                                                                                 |
| `technologies` | string[]                 | Shown on the project page, grouped by layer (frontend, backend, data, infra)                                                                 |
| `features`     | string[]                 | Not shown on the site at the moment; keep for the write-up's own reference                                                                   |
| `links`        | `{ type, label, url }[]` | `type` is `github` or `live`; use `[]` for none                                                                                              |
| `order`        | number                   | Sort order, lowest first, on the homepage and `/projects`                                                                                    |
| `hidden`       | boolean                  | `true` keeps the file but removes the project from the lists, its page and the sitemap                                                       |

Body sections are up to each project. Most open with an intro paragraph followed by `## How It Works` and `## Tech Stack`; a longer story like Tailor Track uses its own headings (`## The problem`, one section per version, `## What's next`).

Diagrams go in fenced ` ```mermaid ` blocks. The site renders them with mermaid's dark theme, and so does GitHub. Each diagram follows the same rule as the text: draw only what the code does.

**Rule:** a project file only claims what that project's code does, so a reader can check it against the repo. Experience from jobs belongs on the site's experience section and in the skills list.

## Current projects

| File                              | Project                                   | Status               | Order  |
| --------------------------------- | ----------------------------------------- | -------------------- | ------ |
| `pump-inventory.md`               | Pump Inventory                            | In use               | 1      |
| `tailor-track.md`                 | Tailor Track                              | In Progress          | 2      |
| `algorithmic-trading-platform.md` | Algorithmic Trading Platform              | Professional Project | 3      |
| `margin.md`                       | Margin                                    | Completed            | 4      |
| `product-lab.md`                  | Product Lab                               | In Progress          | 5      |
| `shortify.md`                     | Shortify                                  | Completed            | 6      |
| `invoxa.md`                       | Invoxa                                    | In Progress          | hidden |
| `cooked.md`                       | cooked                                    | Completed            | hidden |
| `hotel-reservation-platform.md`   | Hotel Reservation Platform (Airbnb-style) | Completed            | hidden |
| `messenger-clone.md`              | Messenger Clone                           | Completed            | hidden |
| `spotify-clone.md`                | Spotify Clone                             | Completed            | hidden |

## Skills file

`data/skills.json` mirrors `constants/skills.ts`: `coreStack` is the short lines the skills section shows (`layer` and `items`), and `skills` is the full list behind its "Show the full list" toggle, each with `category`, `period`, `items` and `priority`. Plus `metadata.lastUpdated`.

## Adding or changing content

- **New project:** add `projects/<slug>.md` with the fields above and pick an `order`.
- **Hide a project:** set `hidden: true`. **Remove it:** delete the file.
- **Skills:** edit `constants/skills.ts` in the portfolio repo (that's what renders), then mirror the change here.
- **Resume:** replace the PDF and keep the same file name, or the site link breaks.

Commits follow `content(projects): ...`, `content(skills): ...` and `docs: ...`.
