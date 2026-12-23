# Product plan

## What this is

Kura is a monorepo of small open-source apps for my own use. Each app does one thing well. All share one design language (`@repo/ui` plus shared tokens). I am a front-end engineer building these to learn and as portfolio pieces, so recruiters will view them, mostly on desktop. Keep the code clean and readable.

## Apps

Each app lives in `apps/<name>` and deploys on its own. Only Kagami exists so far.

- **Kagami** (`apps/kagami`): small browser-only developer tools. Static PWA, no database or auth. First tool is the JSON explorer (Text view plus collapsible Tree view, large files parsed in a Web Worker, virtualized tree, Ctrl+K command palette). One URL per tool. Other tools are shown as "Planned" until built.
- **Hondana**: reading tracker. Imports Goodreads CSV and Kindle `My Clippings.txt`.
- **Garō**: anime illustration gallery. Single user, only I can add images, public read-only. Always credit the source. Bilingual reposting page.
- **Shiori**: developer bookmarks.
- **Miru**: anime watchlist.
- Personal site: the homepage for everything. No separate suite hub.

Build order: Kagami first. Do not start the others unless I say so.

## Design

- Theme: "sumi and matcha". Warm paper and ink neutrals, matcha green primary, vermilion only for errors and destructive actions, indigo only for JSON keys.
- Light: bg `#FBFAF8`, card `#FFFFFF`, fg `#141311`, muted `#5C5951`, border `#D9D5CB`, primary `#3E6323` (white text), selection `#EAE7E0`, destructive `#C23B22`, code keys `#2F5778`.
- Dark: bg `#100F0E`, card `#1A1917`, fg `#F0EEE9`, muted `#A09B8F`, border `#33312D`, primary `#A8CB86` (text `#121110`), selection `#3A3834`, destructive `#E5533D`, code keys `#86AAC9`.
- Selection is neutral grey, never green or red. Success uses green, so always pair it with an icon.
- Page titles use a serif font. Logo is the plain kanji 鏡 plus the word "Kagami", with no background tile. Keep the English meaning out of the UI.
- Buttons, chips and inputs are pill-shaped; panels and cards use about 12px radius (`--radius: 0.75rem`).
- Use shadcn components from `@repo/ui` only. The Kagami shell is a shadcn `Sidebar` (`collapsible="icon"`) with a `SidebarTrigger`, plus a dark mode toggle.
- Set colors as tokens in `packages/ui/styles/base.css`, never hardcoded in components.

## How to work with me

- I write the app code myself. Default to explaining, answering questions and reviewing my changes. Write or change code only when I ask.
- When asked to review, list real problems first (bugs, risks), then small suggestions. Keep it short.
- Match the existing code style and the guidelines in `AGENTS.md`. Do not add dependencies without asking.
