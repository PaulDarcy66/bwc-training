# Portfolio v1

Personal portfolio website for Paul D'Arcy, covering AI training and consultancy for SMBs, aviation safety and compliance, and the Build Without Code programme. Built as a single-page static site and deployed via Netlify.

## Files

### index.html

The entire website in a single HTML file. Contains all markup, CSS, and JavaScript inline (no external dependencies). Includes:

- **Navigation** with a sticky top bar and hamburger menu for mobile
- **Home section** with headline and summary
- **About section** with three cards (AI Training & Consultancy, Aviation Safety, Build Without Code)
- **Contact section** with a simple form (client-side only, displays a confirmation message on submit)
- **Responsive design** that adapts to mobile screens via media queries

### .gitignore

Tells Git to ignore the `.netlify` folder so local Netlify config and build artifacts are not committed to the repository.

### .netlify/

Netlify deployment configuration:

- **state.json** stores the linked Netlify site ID so the CLI knows which site to deploy to.
- **netlify.toml** holds build and publish settings. The publish directory points to this project folder so Netlify serves `index.html` as the live site.
- **functions-internal/** and **v1/functions/** are placeholder directories created by the Netlify CLI for serverless functions (currently empty).

## Tech Stack

- Plain HTML, CSS, and vanilla JavaScript (no frameworks or build tools)
- Deployed with Netlify
- Version controlled with Git
