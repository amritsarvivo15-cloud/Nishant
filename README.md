# Dr. Suraj Kataria · Forensic science portfolio

A single-page academic portfolio for a client. Visitors can browse professional experience, research, education, skills and contact information. Built with React 19, TypeScript, Vite and Lucide icons.

## Run locally

Use Node.js 24 and npm. The repository does not include a lockfile, so start with `npm install`. No Gemini API key is needed for the portfolio.

```sh
git clone https://github.com/amritsarvivo15-cloud/Nishant.git
cd Nishant
npm install
```

### Connect the React entry point

The current HTML declares a root element but omits the module that mounts React. A Vite build can succeed and still produce a blank page. In your local `index.html`, make sure these lines appear together just before the closing body tag. Add the script once and keep the existing root.

```html
<div id="root"></div>
<script type="module" src="/index.tsx"></script>
```

Run `npm run dev -- --host 127.0.0.1` and open the local URL Vite prints (normally port 3000). The page loads Tailwind CSS and Google Fonts remotely, so offline styling may differ.

## Update the portfolio

| File | What to change |
| --- | --- |
| [data.ts](./data.ts) | Experience, publications, education, skills and honors |
| [App.tsx](./App.tsx) | Introduction, section layout, navigation and contact links |
| [types.ts](./types.ts) | Type definitions for the content |
| [index.html](./index.html) | Page title, typography, external scripts and React entry point |
| [index.tsx](./index.tsx) | React mounting and strict mode |

Keep the section IDs in sync with the navigation. Confirm permission before publishing personal details or reusing the client's content. Keep secrets out of frontend code and Vite variable substitutions.

## Check a production build

```sh
npm run build
npm run preview -- --host 127.0.0.1
```

1. Confirm that `dist/assets/` contains a JavaScript bundle and that the preview displays the introduction.
2. Test About, Experience, Research, Skills and Contact at desktop and phone widths.
3. Verify publication links and email destinations without sending messages.
4. Deploy the contents of `dist/` to a static host after review. For hosting under a subdirectory, set the Vite base path to match before building.
