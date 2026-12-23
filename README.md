# Kura

蔵 (kura) means storehouse. Kura is a monorepo of small open-source apps, each doing one thing well, all sharing one design language.

It is a personal project: the apps are built for my own daily use, and to learn and practise modern full-stack tooling. Anyone is welcome to look around and try the demos.

## Apps

| App             | What it does                                                                                                                                                               | Status      |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| **Kagami** (鏡) | A collection of small browser-only developer tools. Starts with a JSON explorer: text view and collapsible tree view, large files parsed in a Web Worker, command palette. | In progress |
| **Hondana**     | Reading tracker. Imports Goodreads CSV and Kindle highlights (`My Clippings.txt`).                                                                                         | Planned     |
| **Garō** (画廊) | Anime illustration gallery. Public to view, only the owner can add images, every image credits its source.                                                                 | Planned     |
| **Shiori**      | Bookmarks for developer resources.                                                                                                                                         | Planned     |
| **Miru**        | Anime watchlist.                                                                                                                                                           | Planned     |

Each app lives in `apps/<name>` and deploys on its own.

## Design

One look across every app, kept in `packages/ui`: warm paper and ink neutrals with a matcha green accent, serif page titles, and light and dark themes. Components come from [shadcn/ui](https://ui.shadcn.com/).

## Stack

- [React](https://react.dev), TanStack [Start](https://tanstack.com/start/latest), [Router](https://tanstack.com/router/latest) and [Query](https://tanstack.com/query/latest)
- [Tailwind CSS](https://tailwindcss.com/) and [shadcn/ui](https://ui.shadcn.com/) on [Base UI](https://base-ui.com/)
- [Drizzle ORM](https://orm.drizzle.team/) and PostgreSQL, [Better Auth](https://better-auth.com/)
- [Vite Plus](https://viteplus.dev/) (`vp`), [Nitro](https://nitro.build/), Vitest, Playwright
- [Varlock](https://varlock.dev/) for environment variables, [evlog](https://www.evlog.dev/) for logging

```
├── apps
│    └── kagami      # Developer tools (TanStack Start)
├── packages
│    ├── auth        # Better Auth
│    ├── db          # Drizzle ORM, Drizzle Kit, PostgreSQL
│    ├── logger      # Shared logging and structured errors
│    └── ui          # shadcn/ui components and shared styles
└── tools
     └── tsconfig    # Shared TypeScript config
```

## Getting started

Requires [Node.js](https://nodejs.org/en/download) 26 or newer (see `.nvmrc`), [pnpm](https://pnpm.io/installation) 12 and [Vite Plus](https://viteplus.dev/guide/#install-vp).

```sh
pnpm install
```

1. Create `apps/kagami/.env.local` from [`.env.schema`](./apps/kagami/.env.schema), then check it:

   ```sh
   vpr env:load
   ```

2. Apply the database migrations (needs a running PostgreSQL):

   ```sh
   vpr db migrate
   ```

3. Start the dev server at [http://localhost:3000](http://localhost:3000):

   ```sh
   vpr dev
   ```

To also start a local PostgreSQL with Docker Compose, use `./dev.sh` (or `./dev.sh kagami` for one app).

## Scripts

| Command                  | What it does                  |
| ------------------------ | ----------------------------- |
| `vpr dev`                | Run all apps in dev mode      |
| `vpr lint`               | Oxlint with type checks       |
| `vpr format`             | Format with Oxfmt             |
| `vpr test`               | Unit tests (Vitest)           |
| `vpr test:e2e`           | End-to-end tests (Playwright) |
| `vpr ui add <component>` | Add a shadcn/ui component     |
| `vpr fallow`             | Find dead code                |

CI runs format, lint, tests and build on every pull request.

## Deploying

Nitro builds for many hosts. Each app is deployed separately, for example Kagami to Vercel with its root directory set to `apps/kagami`.

## Credits

Started from the [Cove Stack](https://github.com/mugnavo/cove-monorepo) monorepo template. Design inspiration for the gallery's reposting page comes from [joulev.dev/apps/irasuto](https://joulev.dev/apps/irasuto).

## License

Add a `LICENSE` file (MIT is the usual choice for a personal open-source project) and name it here.# Kura

蔵 (kura) means storehouse. Kura is a monorepo of small open-source apps, each doing one thing well, all sharing one design language.

It is a personal project: the apps are built for my own daily use, and to learn and practise modern full-stack tooling. Anyone is welcome to look around and try the demos.

## Apps

| App             | What it does                                                                                                                                                               | Status      |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| **Kagami** (鏡) | A collection of small browser-only developer tools. Starts with a JSON explorer: text view and collapsible tree view, large files parsed in a Web Worker, command palette. | In progress |
| **Hondana**     | Reading tracker. Imports Goodreads CSV and Kindle highlights (`My Clippings.txt`).                                                                                         | Planned     |
| **Garō** (画廊) | Anime illustration gallery. Public to view, only the owner can add images, every image credits its source.                                                                 | Planned     |
| **Shiori**      | Bookmarks for developer resources.                                                                                                                                         | Planned     |
| **Miru**        | Anime watchlist.                                                                                                                                                           | Planned     |

Each app lives in `apps/<name>` and deploys on its own.

## Design

One look across every app, kept in `packages/ui`: warm paper and ink neutrals with a matcha green accent, serif page titles, and light and dark themes. Components come from [shadcn/ui](https://ui.shadcn.com/).

## Stack

- [React](https://react.dev), TanStack [Start](https://tanstack.com/start/latest), [Router](https://tanstack.com/router/latest) and [Query](https://tanstack.com/query/latest)
- [Tailwind CSS](https://tailwindcss.com/) and [shadcn/ui](https://ui.shadcn.com/) on [Base UI](https://base-ui.com/)
- [Drizzle ORM](https://orm.drizzle.team/) and PostgreSQL, [Better Auth](https://better-auth.com/)
- [Vite Plus](https://viteplus.dev/) (`vp`), [Nitro](https://nitro.build/), Vitest, Playwright
- [Varlock](https://varlock.dev/) for environment variables, [evlog](https://www.evlog.dev/) for logging

```
├── apps
│    └── kagami      # Developer tools (TanStack Start)
├── packages
│    ├── auth        # Better Auth
│    ├── db          # Drizzle ORM, Drizzle Kit, PostgreSQL
│    ├── logger      # Shared logging and structured errors
│    └── ui          # shadcn/ui components and shared styles
└── tools
     └── tsconfig    # Shared TypeScript config
```

## Getting started

Requires [Node.js](https://nodejs.org/en/download) 26 or newer (see `.nvmrc`), [pnpm](https://pnpm.io/installation) 12 and [Vite Plus](https://viteplus.dev/guide/#install-vp).

```sh
pnpm install
```

1. Create `apps/kagami/.env.local` from [`.env.schema`](./apps/kagami/.env.schema), then check it:

   ```sh
   vpr env:load
   ```

2. Apply the database migrations (needs a running PostgreSQL):

   ```sh
   vpr db migrate
   ```

3. Start the dev server at [http://localhost:3000](http://localhost:3000):

   ```sh
   vpr dev
   ```

To also start a local PostgreSQL with Docker Compose, use `./dev.sh` (or `./dev.sh kagami` for one app).

## Scripts

| Command                  | What it does                  |
| ------------------------ | ----------------------------- |
| `vpr dev`                | Run all apps in dev mode      |
| `vpr lint`               | Oxlint with type checks       |
| `vpr format`             | Format with Oxfmt             |
| `vpr test`               | Unit tests (Vitest)           |
| `vpr test:e2e`           | End-to-end tests (Playwright) |
| `vpr ui add <component>` | Add a shadcn/ui component     |
| `vpr fallow`             | Find dead code                |

CI runs format, lint, tests and build on every pull request.

## Deploying

Nitro builds for many hosts. Each app is deployed separately, for example Kagami to Vercel with its root directory set to `apps/kagami`.

## Credits

Started from the [Cove Stack](https://github.com/mugnavo/cove-monorepo) monorepo template. Design inspiration for the gallery's reposting page comes from [joulev.dev/apps/irasuto](https://joulev.dev/apps/irasuto).

## License

Add a `LICENSE` file (MIT is the usual choice for a personal open-source project) and name it here.
