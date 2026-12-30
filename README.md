# Lukenya Springs Schools website

Responsive Vue 3, Vite, and Tailwind CSS website for Lukenya Springs Schools.

## Run locally

```sh
npm ci
npm run dev
```

Use Node.js 22 (see `.nvmrc`); the build requires Node.js 22.12 or newer.

## Deploy on Netlify

The root `netlify.toml` sets the build command to `npm run build` and the publish directory to `dist`. Leave Netlify's base directory empty for this repository. Netlify reads `.nvmrc` to select Node.js 22 and installs the dependencies from `package.json` and `package-lock.json` before building.

Commit and push the deployment fixes, including the removal of `node_modules/` and `dist/` from Git tracking. These folders remain available locally and are now ignored. Netlify must install its own Linux dependencies instead of using files installed on Windows; the committed Windows Vite launcher caused `sh: 1: vite: Permission denied`.

For the first deployment after this fix, retry the deploy with Netlify's build cache cleared so the old dependencies are not reused. Check that the deploy log loads `netlify.toml`, installs dependencies, and builds both `dist/index.html` and `dist/gallery.html`.

To verify the production build locally:

```sh
npm ci
npm run build
npm run preview
```

Open the preview URL and `/gallery.html`. This is a two-page static website with section anchors, so it does not need a catch-all SPA rewrite. No environment variables or backend are required for the current site.

## Admissions enquiry

The admissions form prepares a WhatsApp message for **254724977266**. A parent reviews and sends the message from WhatsApp; the website does not submit a formal application or promise admission.

## Content to confirm before public launch

- School address and visit instructions
- Any additional contact numbers
- Fees, admission requirements, dates, and school services
- School-approved descriptions of curriculum, teaching approach, facilities, and activities

The website uses original generated images to establish the visual direction. Replace them with school-approved photographs when available.

## Principal, values, and school community

The home page includes a full welcome written for **Madam Doris Charles**, five proposed school values, a learning approach, two illustrative parent stories, and three sample school milestones. This is editable creative copy for the preview; the principal’s name was supplied by the school.

Edit `src/schoolStory.js` to revise this copy and add an optional principal portrait. Testimonials and milestones have visible illustrative labels controlled by `testimonialsAreIllustrative` and `achievementsAreIllustrative`. Replace these samples with real parent feedback and confirmed achievements before removing their labels. No examination results, rankings, or awards have been invented.

## Gallery and footer

The Gallery navigation item opens the separate `/gallery.html` page. Both HTML pages are included in `npm run build`; the home page keeps its existing sections.

The shared footer includes **lukenyaspringsschool@gmail.com**, telephone **+254 724 977 266**, and an embedded Google Map. The map uses the exact pin resolved from the supplied share link, https://maps.app.goo.gl/zF8Yzv5VmnFEuWz57.

Contact details, map URLs, and future official Facebook/TikTok URLs are configured in `src/siteConfig.js`. Social platform names display without links or status labels until account URLs are supplied. The footer credit reads “Developed by Quantum Ripple”.

The gallery currently displays “No current photos yet” and “No current videos yet”. Photos and videos can be added when supplied by the school.
