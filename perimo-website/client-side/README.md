# Public website and demo

Next.js website with the real software running in the browser. Part of [Perimo](../../README.md).

> **Structure only.** The source code is private. Source files here are intentionally empty so you can see how the project is organized. Commands describe the private codebase.

## Responsibilities

- Presentation pages and lead form
- Desktop interface and business logic executed in the browser
- In-memory replacements for the database and server modules
- Limited number of creations per visitor
- Scripts that synchronize the demo with the desktop application

## Screenshots

| Website | Online demo access |
| --- | --- |
| ![Website](../../docs/screenshots/website-home.png) | ![Online demo access](../../docs/screenshots/website-demo.png) |

## Main dependencies

`@dnd-kit/core`, `@dnd-kit/utilities`, `@fontsource-variable/geist`, `@fontsource-variable/geist-mono`, `@hookform/resolvers`, `@react-three/drei`, `@react-three/fiber`, `@tanstack/query-sync-storage-persister`, `@tanstack/react-query`, `@tanstack/react-query-persist-client`, `@tanstack/react-router`, `axios`, `dayjs`, `events`, `joi`, `lucide-react`, `motion`, `next`, `radix-ui`, `react`, `react-dom`, `react-hook-form`, `recharts`, `sonner`, `three`, `uuid`, `xlsx`, `zod`

## Structure

```text
public/                           6 files
scripts/                          4 files
src/apis/                         1 file
src/app/                          19 files
src/components/                   9 files
src/config/                       1 file
src/constants/                    1 file
src/demo/                         239 files
src/schemas/                      1 file
src/services/                     1 file
```

## Commands

```bash
npm install
npm run dev
npm run build
npm run demo:sync
npm run demo:snapshot
npm run lint
```
