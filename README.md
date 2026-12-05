# Marvel Wikipedia Challenge

## Description

This project is an Angular application that displays a table with information about Marvel superheroes, using data provided in a JSON file. The interface is built with Angular Material.

![Heroes table with column charts](docs/heroes-table.png)

## Context

This repository is the frontend challenge I submitted in April 2025 for the Celonis interview. The application code is the submission from that week. It is kept as a portfolio capsule, not as an actively maintained product.

The original brief is in the repository root: [Frontend-challenge_marvel_wikipedia V2023_09.pdf](Frontend-challenge_marvel_wikipedia%20V2023_09.pdf).

## Status

Finished in April 2025. Preserved as a portfolio capsule. Not under active maintenance.

## Stack

- Angular 19 and Angular Material 19
- TypeScript 5.7
- Chart.js 4
- IndexedDB via `idb-keyval`

## Implemented Features

- **Data visualization** in a table with sorting options.
- **Name filtering** using the Angular Material chips component.
- **Detail view** in a modal when clicking on a row.
- **Additional functionalities** such as creating, editing, and deleting heroes.
- **Graphs** to represent data metrics.
- **Unit tests with Jasmine.**

## Installation and Usage

Requires Node `^18.19.1`, `^20.11.1`, or `>=22` (the range declared by Angular CLI 19.2).

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm start
   ```
   `npm start` runs `ng serve`. Then open `http://localhost:4200/`.
3. Production build:
   ```bash
   npm run build
   ```

## Project Structure

```bash
src/
├── app/
│   ├── core/
│   │   ├── models/         # Data models and interfaces
│   │   ├── services/       # Services for data handling
│   ├── features/
│   │   ├── heroes/
│   │   │   ├── components/  # Hero-related components
│   │   │   ├── pages/       # Hero-related pages
│   ├── shared/
│   │   ├── components/      # Reusable components
│   ├── app.component.html
│   ├── app.component.scss
│   ├── app.component.ts
│   ├── app.config.ts
│   ├── app.routes.ts
├── assets/
```

## Testing

Unit tests can be executed with:

```bash
npm run test
```

## Technical Decisions

- **Angular Material** was used to facilitate design and accessibility.
- Data management is handled through an **Angular service**.
- The table uses `MatTableDataSource` for functionalities such as filtering and sorting.
- **Data persistence** using `indexedDB`.
- **Graph implementation** with `Chart.js`.

## License

The code in this repository is released under the [MIT License](LICENSE). Marvel character names and the hero dataset are not covered by that license and remain the property of their owners.

## Possible Improvements

- Integration with a real API instead of a JSON file.
- Implementation of table pagination.
- Implementation of more unit and integration tests.
