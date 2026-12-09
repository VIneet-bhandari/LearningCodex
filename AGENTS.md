# Repository Guidelines

## Project Structure & Module Organization

`README.md` describes the planned Express.js backend and React frontend. The repository currently contains documentation only. When adding application code, keep the Express API and React UI in clearly identified directories. Document the chosen locations for source files, tests, and static assets in `README.md` when they are added.

## Build, Test, and Development Commands

Run npm commands from the directory containing the relevant `package.json`. The repository currently has no package manifest. Once the corresponding scripts are defined, use these commands:

- `npm install` installs the dependencies listed in the manifest.
- `npm run` lists available scripts. Use `npm run dev` if a development script is defined.
- `npm run build` creates the production build.
- `npm test` runs the test suite.

Record the exact commands in `README.md` when adding scripts, including how to start the frontend and backend together.

## Coding Style & Naming Conventions

Use two spaces for indentation in new JavaScript and JSX files. Use PascalCase for React components and camelCase for functions and variables. Follow any formatter or linter configuration added to the repository and document how to run it.

## Testing Guidelines

The repository has no test framework or coverage threshold yet. When adding tests, use names such as `health.test.js` for an Express route and `App.test.jsx` for a React component. Cover expected behavior and relevant error cases. Document the chosen framework and register the npm test script when introducing the suite.

## Commit & Pull Request Guidelines

Use short, imperative commit subjects, following the initial commit, `Add project README`. In pull requests, summarize what changed and how you verified it. Link related issues when available and include screenshots for visible UI changes.
