# Ghost ActivityPub Feed Embedder

A zero-dependency vanilla JavaScript web component (`<ghost-activitypub-embed>`) designed to display the latest notes and posts from a Ghost blog's ActivityPub feed.

## Project Overview
- **Purpose**: Provides a portable, isolated way to embed Ghost social web notes on any website.
- **Technology Stack**:
  - **Language**: Vanilla JavaScript (ES6+).
  - **Architecture**: Web Components (Custom Elements) with Shadow DOM for style encapsulation.
  - **Data Source**: Ghost ActivityPub endpoints (`/.ghost/activitypub/`).
  - **Releases**: Automated via `semantic-release` and GitHub Actions.

## Key Files
- `ghap-embed.js`: The core implementation containing the `GhostActivityPubEmbed` class, internal CSS, and rendering logic.
- `index.html`: A local development and demonstration page.
- `package.json`: Defines development dependencies (mostly for release automation) and scripts.
- `README.md`: Comprehensive usage and styling documentation.

## Development Workflow

### Prerequisites
- Node.js and npm installed.

### Setup
```bash
npm install
```

### Running Locally
To start the development server and preview changes in `index.html`:
```bash
npm run dev
```
The server usually runs on `http://localhost:8000`.

### Testing
There is currently no automated test suite. Manual verification is performed via `index.html`.
- TODO: Implement unit tests for feed fetching and rendering logic.

## Engineering Standards & Conventions
- **Isolated Styling**: Styles are defined within `ghap-embed.js` using a template literal and applied via Shadow DOM.
- **Customization**:
  - **CSS Variables**: Uses `--ghap-*` prefix for theming (e.g., `--ghap-background-color`).
  - **CSS Parts**: Exposes internal elements (e.g., `container`, `header`, `feed-item`) via the `part` attribute for external styling.
- **Data Fetching**: Uses the native `fetch` API. Supports an optional `proxy` attribute to route requests and handle CORS if the component is hosted on a different domain than the Ghost blog.
- **Attributes**:
  - `url`: The base URL of the Ghost blog.
  - `include-posts`: Boolean attribute to include `Article` types in addition to `Note` types.
  - `proxy`: Optional proxy URL for ActivityPub requests.

## Release Process
This project uses `semantic-release`. Commits should follow the [Conventional Commits](https://www.conventionalcommits.org/) specification to trigger automated versioning and changelog generation.
- **Release Branch**: `main`
- **Automation**: GitHub Actions (see `.github/workflows/release.yml`).
