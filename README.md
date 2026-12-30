# Lukenya Springs Schools website

Responsive Vue 3, Vite, and Tailwind CSS website for Lukenya Springs Schools.

## Run locally

```sh
npm install
npm run dev
```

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
"# lss" 
