# Administration

Next.js back office for leads. Part of [Perimo](../../README.md).

> **Structure only.** The source code is private. Source files here are intentionally empty so you can see how the project is organized. Commands describe the private codebase.

## Responsibilities

- Sign in with password and authenticator code
- Lead list, follow-up and export
- Software requests sent from the demo

## Screenshots

![Admin sign in](../../docs/screenshots/admin-login.png)

## Main dependencies

`@fontsource-variable/geist`, `@hookform/resolvers`, `@tanstack/react-query`, `next`, `react`, `react-dom`, `react-hook-form`, `zod`

## Structure

```text
src/                              1 file
src/apis/                         3 files
src/app/                          7 files
src/components/                   5 files
src/constants/                    1 file
src/hooks/                        2 files
src/schemas/                      1 file
```

## Commands

```bash
npm install
npm run dev
npm run build
npm run lint
```
