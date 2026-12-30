# Website API

Express and PostgreSQL API for leads and administrators. Part of [Perimo](../../README.md).

> **Structure only.** The source code is private. Source files here are intentionally empty so you can see how the project is organized. Commands describe the private codebase.

## Responsibilities

- Lead registration with validation and rate limits
- Administrator accounts with argon2id and TOTP
- Server-side sessions and audit log
- Command-line tools to create an administrator or reset two-factor authentication

## Main dependencies

`argon2`, `compression`, `cookie-parser`, `cors`, `dotenv`, `express`, `express-rate-limit`, `helmet`, `hpp`, `joi`, `pg`, `pg-hstore`, `qrcode-terminal`, `sequelize`, `sequelize-cli`, `winston`

## Structure

```text
src/                              3 files
src/config/                       4 files
src/database/                     3 files
src/middlewares/                  8 files
src/modules/                      16 files
src/scripts/                      3 files
src/utils/                        5 files
tests/                            4 files
```

## Commands

```bash
npm install
npm run migrate
npm run admin:create
npm run dev
npm test
```
