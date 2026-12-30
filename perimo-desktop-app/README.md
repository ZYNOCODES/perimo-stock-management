# Desktop application

Offline Electron application with a local API and database. Part of [Perimo](../README.md).

> **Structure only.** The source code is private. Source files here are intentionally empty so you can see how the project is organized. Commands describe the private codebase.

## Responsibilities

- Products, entries, lots, deliveries, adjustments and movements
- FEFO suggestion that stays editable
- Expiry engine and email queue with retries
- 3D storage room and rack placement
- USB and serial barcode readers, GS1 / UDI codes
- Main and client stations on the local network
- Windows installer, AppImage and Debian package

## Screenshots

| Dashboard | Stock by product and lot |
| --- | --- |
| ![Dashboard](../docs/screenshots/dashboard.png) | ![Stock by product and lot](../docs/screenshots/stock.png) |
| **Delivery with FEFO split** | **Stock entry** |
| ![Delivery with FEFO split](../docs/screenshots/new-delivery.png) | ![Stock entry](../docs/screenshots/new-entry.png) |
| **3D storage room** | **Rack, front view** |
| ![3D storage room](../docs/screenshots/storage-3d.png) | ![Rack, front view](../docs/screenshots/rack-front.png) |
| **Expiry alerts** | **Global search** |
| ![Expiry alerts](../docs/screenshots/notifications.png) | ![Global search](../docs/screenshots/search.png) |
| **Barcode reader** | **Stock adjustment** |
| ![Barcode reader](../docs/screenshots/barcode-reader.png) | ![Stock adjustment](../docs/screenshots/adjustment.png) |
| **Excel import** | **Main or client station** |
| ![Excel import](../docs/screenshots/excel-import.png) | ![Main or client station](../docs/screenshots/station-role.png) |

## Main dependencies

`argon2`, `auto-launch`, `cors`, `dayjs`, `express`, `express-rate-limit`, `file-type`, `helmet`, `hpp`, `joi`, `jsonwebtoken`, `multer`, `nodemailer`, `selfsigned`, `sequelize`, `serialport`, `sqlite3`, `umzug`, `uuid`, `xlsx`, `electron`, `electron-builder`, `react`, `react-dom`, `@tanstack/react-query`, `@tanstack/react-router`, `three`, `@react-three/fiber`, `@react-three/drei`, `@dnd-kit/core`, `radix-ui`, `recharts`, `tailwindcss`, `vite`, `vitest`, `@playwright/test`

## Structure

```text
build/                            9 files
docs/                             26 files
electron/                         19 files
references/                       6 files
renderer/                         2 files
renderer/src/                     2 files
renderer/src/components/          26 files
renderer/src/features/            70 files
renderer/src/lib/                 9 files
renderer/src/routes/              25 files
renderer/src/styles/              1 file
scripts/                          8 files
server/                           3 files
server/controllers/               9 files
server/db/                        33 files
server/engines/                   2 files
server/middlewares/               7 files
server/network/                   6 files
server/routes/                    1 file
server/services/                  19 files
server/templates/                 8 files
server/utils/                     4 files
server/validators/                9 files
shared/                           4 files
tests/                            1 file
tests/api/                        11 files
tests/e2e/                        6 files
tests/unit/                       5 files
```

## Commands

```bash
npm install
npm run seed
npm run dev
npm test
npm run e2e
npm run dist:win
npm run dist:linux
```
