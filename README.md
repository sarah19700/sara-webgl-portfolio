# Sara Douifi — WebGL Portfolio

A responsive personal portfolio built with Vite and Three.js. The hero background is a real-time WebGL scene with a rotating wireframe object, orbiting elements, and a particle field.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Before publishing

Search the project for:
- `YOUR_EMAIL@example.com`
- `YOUR-LINKEDIN`
- `YOUR-GITHUB`

Replace those placeholders with the public contact links you want to show. Review every project description and skill so it accurately reflects your experience. Add project repositories or case-study links when you have them.

## Build

```bash
npm run build
```

The production site is generated in `dist/`.

## Publish with GitHub Pages

1. Create a GitHub repository named `sara-portfolio` (or another name you prefer).
2. Upload the project files to the repository.
3. In the repository, open **Settings → Pages**.
4. Choose **GitHub Actions** as the build and deployment source.
5. Add a workflow, or use the included `deploy.yml` workflow below.

The included workflow builds the Vite app and publishes `dist/` to GitHub Pages.
