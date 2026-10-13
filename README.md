# gmail-api

gmail api is an application containing JavaScript. The checked-in dependency manifests use Express, MongoDB via Mongoose. Source modules cover `authentication`, `user`.

## Repository layout

- `src/` — 5 tracked file(s); source examples: `src/config/keys.js`, `src/controllers/v1/user/authentication.js`.

## Local setup

Run each package setup block from the repository root. For workspace repositories, install dependencies at the root before running application-specific scripts.

Clone this repository and enter its directory:

```sh
git clone https://github.com/stanleyHayes/gmail-api.git
cd gmail-api
```

### Node package: `package.json`

Use Node.js and npm.

```sh
npm install
```

- `npm run dev` — runs the declared `dev` script (`nodemon src/index.js`).
- `npm run start` — runs the declared `start` script (`node src/index.js`).
- The package test script is a placeholder and exits with an error; it does not run an automated test suite.

## Configuration

The application declares `dotenv`. Review environment-variable references in the source and supply your own local values before starting it. Keep credentials out of Git; do not reuse committed credentials.

## Source entry points

- [src/config/keys.js](src/config/keys.js)
- [src/controllers/v1/user/authentication.js](src/controllers/v1/user/authentication.js)
- [src/index.js](src/index.js)
- [src/models/v1/user.js](src/models/v1/user.js)
- [src/routes/v1/user/authentication.js](src/routes/v1/user/authentication.js)

## Development notes

Commands above come from the tracked manifests and source layout. External services and runtime configuration may be required. Documentation updates do not establish that the application is deployed or that its tests pass.
