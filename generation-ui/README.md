# Generation UI

The Angular frontend for the BPMN Analyzer.

## Development server

Run `npm start` for a dev server at `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Build

Run `npm run build` to build the project with Angular's application builder (esbuild). The build artifacts are output directly to `server/src/main/resources/public/`, without a `browser/` subdirectory, so Spring Boot can serve them from the existing static resource location.

The migration is currently blocked by `bpmn-token@1.0.3`: its `assets/bt.css` imports `~diagram-js/assets/diagram-js.css` and `~bpmn-font/dist/css/bpmn.css`. These Webpack-only prefixes must be removed upstream or through an approved reproducible dependency patch before the application build can succeed.

## Running unit tests

Run `npm test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests

Run `npm run e2e` to execute the end-to-end tests via [Playwright](https://playwright.dev/).

## Code formatting

Run `npm run format` to auto-format with [Prettier](https://prettier.io/), or `npm run check` to verify formatting.

## Further help

See the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) for more information.
