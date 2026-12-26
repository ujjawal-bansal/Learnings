# Restaurant browser

A React 19 exercise in state, effects and routing. [App.jsx](src/App.jsx) defines a shared layout with routes for the restaurant list, About, Contact and `/restaurant/:id`.

## Run with Parcel

From this directory, with Node.js and npm installed, run

```bash
npm ci
npm start
```

- `npm start` and `npm run start` both run the local script `parcel index.html --open`.
- `npm run build` builds the site into `dist/`.
- `npx parcel index.html` invokes the Parcel executable directly. Unlike `npm run`, `npx` can fetch a missing package. `npx start` does not run this project's start script.
- The test script is a placeholder that exits with an error.

## Follow the data

[Body.jsx](src/components/Body.jsx) fetches a Swiggy restaurant list and filters names locally. The list depends on the external service allowing the browser request and returning the expected response shape.

[RestaurantMenu.jsx](src/components/RestaurantMenu.jsx) reads the ID from the route and looks it up in TheMealDB. The two services use independent IDs, so a detail page can show an unrelated meal or no result.

## Development notes

- Split components by responsibility. For example, keep filtering in the list and presentation in the restaurant card.
- Babel can transform JavaScript for a target environment. Installing a plugin alone does not enable it.
- Keep source files and the lockfile under version control. Generated dependencies, caches and builds can be recreated. Adding a path to `.gitignore` does not untrack files already committed.
