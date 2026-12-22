# pptr.dev

This repository builds and deploys the Puppeteer documentation website (`https://pptr.dev`) using [Docusaurus 3](https://docusaurus.io/).

Documentation content (guides, API reference, and changelogs) lives in [github.com/puppeteer/puppeteer](https://github.com/puppeteer/puppeteer). The build script fetches that repository automatically.

> Looking for the legacy `pptr.dev` website (Puppeteer `<= 15.2.0`)? See the archived [puppeteer/pptr.dev-legacy](https://github.com/puppeteer/pptr.dev-legacy) repository.

## Installation

```bash
npm install
```

## Local Development

```bash
npm start
```

This command fetches the latest documentation from `puppeteer/puppeteer`, starts a local development server, and opens a browser window.

To preview documentation from a local Puppeteer checkout, set `PUPPETEER_REPO_DIR`:

```bash
PUPPETEER_REPO_DIR=/path/to/puppeteer npm start
```

## Build

```bash
npm run build
```

This command clones `main` from `puppeteer/puppeteer` for `next` documentation, fetches the latest `puppeteer-v*` tag for the released documentation, and generates static files in `build/`.

You can override the source repository or release ref with environment variables:

- `PUPPETEER_REPO_DIR`: path to a local `puppeteer/puppeteer` checkout.
- `PUPPETEER_REPO_URL`: Git URL to clone (default: `https://github.com/puppeteer/puppeteer.git`).
- `PUPPETEER_REPO_REF`: branch or ref to use for `next` docs (default: `main`).
- `DOCS_RELEASE_REF`: explicit Git ref for the released documentation.
- `DOCS_RELEASE_VERSION`: explicit version string when `DOCS_RELEASE_REF` is set.

Generated documentation inputs are ignored by Git.

## Tests

```bash
npm test
```

## Deployment

GitHub Actions deploys `pptr.dev` automatically on pushes to `main` and on an hourly schedule when `puppeteer/puppeteer` has new commits on `main` or a new `puppeteer-v*` release tag.
