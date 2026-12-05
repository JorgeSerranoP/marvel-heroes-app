<p align="center">
  <img src="src/assets/marvel.svg" alt="Marvel" width="180" />
</p>

<h1 align="center">Marvel Heroes</h1>

<p align="center">
  A table of Marvel heroes from a local JSON file.<br />
  Filters, a detail view, local edits, and charts.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-19-dd0031?style=flat-square&logo=angular&logoColor=white" alt="Angular 19" />
  <img src="https://img.shields.io/badge/TypeScript-5.7-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5.7" />
  <img src="https://img.shields.io/badge/Chart.js-4-ff6384?style=flat-square&logo=chartdotjs&logoColor=white" alt="Chart.js 4" />
  <img src="https://img.shields.io/badge/Node.js-18%20%7C%2020%20%7C%2022-3c873a?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 18, 20, or 22" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">April 2025 frontend challenge. Portfolio capsule, not in active development.</p>

This repository is the frontend challenge I submitted in April 2025 for the Celonis interview. The application code is that week's submission.

The data comes from a JSON file, not from the Marvel API. The interface is [Angular Material](https://material.angular.io/).

The original brief is in the repository root: [Frontend-challenge_marvel_wikipedia V2023_09.pdf](Frontend-challenge_marvel_wikipedia%20V2023_09.pdf).

![Heroes table with column charts, filters, and a create button](docs/heroes-table.png)

## What you can do

- Sort the hero table by column
- Filter names with Angular Material chips
- Open a detail modal from a row
- Create, edit, and delete heroes
- Read column charts for the same data
- Run the Jasmine unit tests for the hero service

Edits stay in the browser. [IndexedDB](https://developer.mozilla.org/docs/Web/API/IndexedDB_API) keeps them across reloads.

## How it's built

The client is an [Angular 19](https://angular.dev) single-page app: a lazy route, a hero service, and Angular Material. The table uses `MatTableDataSource` for sorting and filtering. Charts are [Chart.js 4](https://www.chartjs.org/) through `ng2-charts`. The hero list is loaded from `src/assets/wikipedia_marvel_data.json` and then stored with `idb-keyval`.

The [MIT License](LICENSE) covers the application code. Marvel character names and the hero dataset are not covered by that license.

The submission left a few things out: a real API, table pagination, and broader tests. They stay out. This page keeps the April 2025 code.

## Run it locally

You need [Node.js](https://nodejs.org/) `^18.19.1`, `^20.11.1`, or `>=22`. That is the range declared by Angular CLI 19.2.

```bash
git clone https://github.com/JorgeSerranoP/marvel-heroes-app.git
cd marvel-heroes-app
npm install
npm start
```

Then open [http://localhost:4200](http://localhost:4200).

`npm start` runs `ng serve`. `npm run build` writes the production build to `dist/marvel-heroes-app`.

## Scripts

| Command         | What it does                          |
| --------------- | ------------------------------------- |
| `npm start`     | Dev server at http://localhost:4200   |
| `npm run build` | Production build                      |
| `npm run watch` | Rebuild on change, development config |
| `npm test`      | Unit tests (Karma and Chrome)         |

## In the repo

```
src/app/core/       models and the hero service
src/app/features/   heroes page, table, filter, form, modal
src/app/shared/     column chart
src/assets/         hero JSON and the favicon
docs/               README screenshot
```

|                                                                                            |                                |
| ------------------------------------------------------------------------------------------ | ------------------------------ |
| [Frontend-challenge_marvel_wikipedia V2023_09.pdf](Frontend-challenge_marvel_wikipedia%20V2023_09.pdf) | Original brief                 |
| [LICENSE](./LICENSE)                                                                       | MIT, for the application code  |
