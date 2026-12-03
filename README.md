# Shri Durga Prasad Sarraf Mahavidyalaya — College Website

Three-page responsive static website for the college at Daboh, District Bhind, Madhya Pradesh.

## Pages
- `index.html` — Home, welcome, highlights and notice board
- `about.html` — About section and B.A./B.Sc. subjects
- `admissions.html` — Contact and admission enquiries

## Supplied college details included
- Location: Daboh, District Bhind, Madhya Pradesh, India
- Email: dpscollege529@gmail.com
- Phone: 9893866447
- B.A.: Hindi, English, Sociology, History, Sanskrit, Political Science, Military Science
- B.Sc.: Physics, Chemistry, Mathematics, Zoology, Botany, Computer Science
- A custom vector emblem is included at `assets/college-logo.svg`.

## Please verify before public launch
The college name, location, contact details and course/subject names above were supplied for this website. Please confirm the official spelling, course combinations, current subject availability, affiliation, eligibility, fees, admission process, notices, office hours and any institutional claims with the college before publishing. The emblem is a newly created illustrative mark, not an official registered college seal. Replace it if the college has an approved official logo.

## Preview locally
Open `index.html` in a browser, or run:
```bash
python -m http.server 8000
```
Then visit http://localhost:8000.

## Deploy free with GitHub + Cloudflare Pages
1. Create a GitHub repository, e.g. `sdp-sarraf-mahavidyalaya`.
2. Upload the contents of this folder to the repository root. Keep `index.html` at the root.
3. Sign in at https://dash.cloudflare.com/
4. Go to **Workers & Pages → Create → Pages → Connect to Git**.
5. Connect GitHub and select the repository.
6. Leave the build command blank. Set the build output directory to `/` (or `.` if a relative path is required).
7. Deploy. Cloudflare will provide a public `*.pages.dev` URL with HTTPS.
8. Future commits pushed to the connected branch trigger new deployments.

## Technical notes
Static HTML/CSS/JavaScript only. No backend, database, paid hosting or custom domain is needed. Email and telephone details are clickable. There is no enquiry form submission or admin panel.
