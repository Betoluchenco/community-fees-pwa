# Homeowners’ community · fee management PWA

**Portfolio:** [betoluchenco.es/home/en](https://betoluchenco.es/home/en/)

> 🔒 Source code is private. This repository is a case study: what the product does and how it was built.

Focused PWA for administrators of homeowners' communities. A single screen with a yearly table of 12 months × N residents: click a cell and the payment is recorded instantly. Partial payments with history, inline editing of name and phone, a persistent common fund and CSV export for accounting. Minimal stack, maximum reliability — no never-ending monthly licences and no learning curve.

| | | |
|---|---|---|
| ![Screenshot 1](img/01.webp) | ![Screenshot 2](img/02.webp) | ![Screenshot 3](img/03.webp) |

## Highlights

- **Interactive yearly table** — 12 months × N residents. Click a cell → payment dialog. Coloured by status: paid · partial · pending.
- **Partial payments** — Several payments per month with history, date, amount and notes. Automatic total per cell.
- **Inline editing** — Name and phone editable on click, without reloading. Direct UX, no side forms.
- **CSV export** — Download the whole year as a CSV that opens in Excel — for accounting, meetings and records.
- **Common fund** — Persistent fund balance, editable in one click. A single source of truth, no duplicate spreadsheets.
- **PWA + CSRF** — Installs as a mobile app. Service Worker with an app-shell cache. CSRF tokens on every change.

## Stack

PHP 8 · MariaDB · Bootstrap 5.3 · Service Workers · PWA · CSRF tokens · JSON API · Apache

<details>
<summary><strong>🇪🇸 Español</strong></summary>

PWA para administradores de comunidades de vecinos: tabla anual de 12 meses por vecino, pagos parciales con historial, fondo común y exportación CSV.

El código es privado: este repositorio es la ficha del proyecto.
</details>

---
Built end to end by [Alberto](https://github.com/Betoluchenco) · [LinkedIn](https://www.linkedin.com/in/betoluchenco/)
