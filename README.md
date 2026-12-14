# Multi-Step Form | React

A component-based form workflow built with React and Create React App.

## Highlights

- A central `MultiStepForm` component coordinates the form flow.
- Separate `Step1`, `Step2`, `Step3` and `Summary` components.
- Reusable form navigation and separate styles.
- Existing screenshots document the UI states.

## Run locally

Requirements: Node.js and npm.

```bash
npm install
npm start
```

Open the URL printed by Create React App, normally `http://localhost:3000`.

| Command | Purpose |
| --- | --- |
| `npm start` | Development server |
| `npm run build` | Production frontend bundle |
| `npm test` | Configured React test runner |

## Project structure

- `src/components/MultiStepForm.js` — form composition.
- `src/components/FormNavigation.js` — navigation controls.
- `src/components/Step1.js`, `Step2.js`, `Step3.js` — individual steps.
- `src/components/Summary.js` — summary view.
- `src/styles/` — component styling.
- [UI screenshots](screenshot%20for%20website/).

## Current scope

The repository contains a frontend workflow. There is no application backend, payment service or account system configured in its package manifest. Inspect the step components when extending validation or adding submission behavior.
