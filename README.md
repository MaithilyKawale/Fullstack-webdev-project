# CivicFix — Smart Civic Issue Reporting

CivicFix is a responsive civic-issue reporting prototype designed around a practical problem: residents often have no simple, transparent way to report neighbourhood issues such as potholes, overflowing garbage bins, broken streetlights, water-supply problems and blocked drains.

## Live demo
After GitHub Pages is enabled, the site will be available at:
`https://maithilykawale.github.io/Fullstack-webdev-project/`

## Features
- Responsive citizen-facing reporting form with issue categories and descriptions.
- Browser geolocation support to add coordinates to a report.
- Community report feed with search and status filters.
- Demo admin mode to move reports through Reported, In progress and Resolved.
- Summary statistics update as reports change.
- OpenStreetMap search links for report locations.
- Browser-local persistence using localStorage.

## Run locally
No build tools are required. Open `index.html` in a browser, or serve the folder:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Important prototype limitations
This version is a front-end portfolio MVP. Data is stored in the current browser only; it is not shared across users or devices. Admin mode is a demonstration, not secure authentication. There is no government/municipal integration, server-side database, image upload storage, email delivery or verified service-level workflow. Do not use it to submit real emergencies or sensitive personal information.

## Production roadmap
1. Add FastAPI/Node backend and PostgreSQL with migrations.
2. Add secure citizen/admin authentication and role-based authorisation.
3. Store images in object storage and validate uploads.
4. Add server-side duplicate detection using location radius and text similarity.
5. Add a proper map view and geospatial queries.
6. Add notifications, audit logs, rate limiting and moderation.
7. Pilot with a local civic organisation before making claims about official resolution.

## Tech
HTML · CSS · JavaScript · Browser Geolocation · localStorage · OpenStreetMap

## Deployment
The included GitHub Actions workflow publishes this static MVP to GitHub Pages. In repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.