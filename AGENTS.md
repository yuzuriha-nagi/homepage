# Repository Guidelines

## Project Structure & Module Organization
Next.js App Router code resides in `app/`. `app/page.tsx` renders the landing view, while `app/layout.tsx` wires shared providers and metadata. Global styles live in `app/globals.css`; static assets (images, icons, fonts) belong in `public/`. Tooling and framework configurations stay at the repository root (`tsconfig.json`, `next.config.ts`, `postcss.config.mjs`, `eslint.config.mjs`). Add feature folders under `app/` and keep hooks or utilities beside the components they support.

## Build, Test, and Development Commands
- `npm run dev`: Starts the development server with Turbopack and watches for file changes.
- `npm run build`: Produces an optimized production build; run before publishing or opening a PR.
- `npm run start`: Serves the production build locally, mirroring deployment behavior.
- `npm run lint`: Runs ESLint with the `next/core-web-vitals` ruleset; fix all reported issues before committing.

## Coding Style & Naming Conventions
Write UI in TypeScript (`.tsx`) with functional components. Use PascalCase for components (`HeroSection`), camelCase for hooks and helpers (`useThemeToggle`), and kebab-case for asset filenames (`social-icon.svg`). Indent with two spaces and keep each module focused on a single concern. Tailwind CSS v4 is provided via `@tailwindcss/postcss`; prefer utility classes in JSX and limit bespoke CSS to `globals.css`. Run `npm run lint` after notable changes to catch style drift early.

## Testing Guidelines
No automated test suite exists yet. When adding tests, colocate them with the source using the `.test.tsx` suffix or a sibling `__tests__/` directory. Favor React Testing Library to verify component behavior and cover key interactions introduced by your change. Document any new test scripts in `package.json`, update this guide, and perform manual smoke tests in `npm run dev` before requesting review.

## Commit & Pull Request Guidelines
Write concise, imperative commit messages (`feat: add hero CTA`) and add a short body when context matters. Squash related commits before merging to keep history focused. Pull requests must include a summary of the change, linked issues or design references, screenshots or recordings for UI updates, and a quick note on how you tested (`npm run dev`, `npm run build`, manual QA). Confirm linting and any added tests succeed before requesting review.

## Environment & Deployment Tips
Place local secrets in `.env.local`, which remains untracked. Mirror production values there when validating integrations. Use `npm run build && npm run start` to spot production-only issues, and confirm new routes or assets resolve from `public/` before pushing to hosting platforms such as Vercel.
