# LP Industry Reps

Website for a manufacturers’ representative firm serving the propane and gas industry.

<p align="center"><img src="docs/screenshot.png" width="760" alt="Home page of LP Industry Reps"></p>

## Run it

You need Node.js 18 or newer.

```bash
git clone https://github.com/grey-chair-dev/LP-industry-reps.git
cd LP-industry-reps
npm install
npm run dev
```

Open <http://localhost:3000>.

`npm run build` writes the static site to `dist/`, and `npm run preview` serves that build.

## What is in it

Pages: home, distributors, manufacturers, equipment and brands, about, contact.

Built with React, TypeScript and Vite.

## Before you publish

- **Forms do not send anything.** Submitting only updates the page. Connect them to a form service or a server first.
- Page addresses use `#/…` (hash routing).
