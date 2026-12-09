# Express and React Project

This project uses React for the user interface and Express.js for the backend API. The React frontend sends HTTP requests to the Express server and uses the responses to update the interface.

## Getting started

You’ll need Node.js and npm. If the project specifies a Node.js version in `.nvmrc` or in the `engines` field of `package.json`, use that version.

From the directory containing `package.json`, install dependencies and list the available scripts.

```sh
npm install
npm run
```

If the frontend and backend each have their own `package.json`, run these commands in both directories.

## Run locally

1. If the project includes an `.env.example`, copy it to `.env` in the same directory and fill in the required values.
2. Run the backend script listed by `npm run`. If the project defines a `dev` script for the backend, use `npm run dev`.
3. In a second terminal, run the frontend script listed by `npm run`. If a root script starts both services, a single terminal is enough.
4. Open the local URL printed by the React development server. If the frontend requires an API URL, configure it to point to the running Express server.

## Build and test

If `package.json` defines a `build` script, run `npm run build` to create a production build. If it defines a `test` script, run `npm test` to execute the test suite. Run each command in the directory whose `package.json` defines it.
