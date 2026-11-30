# CTU Connect — V1 demonstration

A modern, responsive digital workplace prototype for a Conference Technicians Unit.

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Features

- News-focused home and configurable quick links
- Operations overview and missions catalogue
- Training catalogue with demo enrolment
- Overtime availability (AM / PM, all seven days) and Planning Office weekly matrix
- **Actual PDF generation** (using jsPDF) for planning availability and technical reports
- Technical reporting editor with locally saved drafts
- Conference rooms and exhibition spaces directory
- Procedures, documentation, troubleshooting and digital toolbox
- People, CTU Life, Welcome Pack and onboarding checklists
- Demo administration for publishing news
- Mobile layout, dark mode, and local demo persistence

## Important limitations

This is an **independent demonstration**, not an official European Parliament service. All seeded content is fictitious and is clearly labelled as sample content. Personal changes are saved to **this browser only** (`localStorage`), not to a shared database. There is no SSO, access control, confidential documentation, shared submissions, mail service, or integration with Parliament systems. Do not enter personal, restricted or operationally sensitive data. Before real deployment, confirm institutional authorization, approved hosting, data classification and access controls. Publishing code to a public repository does not make this suitable for handling protected information.

## Deployment

Import the repository into Vercel as a Next.js project to run a **public demonstration using fictional data only**. The V1 prototype is intentionally independent of SharePoint / Teams / Outlook. No environment variables are needed for the demo.

## Next steps

- Institutional identity / SSO and user roles
- Approved persistence backend, audit trail, retention and privacy
- Validated mission / technical data and real scheduling rules
- Approved Microsoft Graph / SharePoint integration
- Notification and assignment workflows

## V4 — Behind Democracy
Conference-oriented homepage, animated microphone, interpretation signal flow and interactive visual faders. External illustrative conference photographs are not verified European Parliament photographs; replace with approved institutional photography before release. No live equipment connection.

## V5
European Parliament blue (#074992) and Welcome to the CTU World editorial introduction. Existing conference animations and modules retained.

## V7 — Contact actions
Replaces the hero Explore button with two mailto links for Planning and Administrator. No automatic email sending.

## V8 — Latest News
Five photo cards across on desktop, responsive layout, date frames, three-line titles, article preview and local publishing with cover URL. Demo articles only.

## V9
Quick access and calendar. Set four NEXT_PUBLIC URLs in Vercel. Calendar uses locally transcribed EP annual calendars 2026–27; not a live feed. OCD dates can be added to public/calendar-extra.json as [{"start":"YYYY-MM-DD","end":"YYYY-MM-DD","type":"OCD"}]. Countdown uses midnight on the opening date, not the sitting time. Replace public/strasbourg.jpg with a verified Strasbourg photo; current placeholder is the supplied background. Sources: https://www.europarl.europa.eu/cmsdata/298340/EP%20Calendar%202026_EN.pdf and https://vienna.europarl.europa.eu/files/live/sites/eplo-vienna/files/dossiers/publications/Calendar%202027_EN.pdf.

## V10 — Quick Access expanded
Six shortcuts, including EP Transfer and My PMO. Configure NEXT_PUBLIC_EP_TRANSFER_URL and NEXT_PUBLIC_MY_PMO_URL with approved internal URLs. Original-colour section background and supplied Strasbourg photograph; neutral dark overlays for legibility.

## V11 — Clean Editorial
Light neutral photographic background, blue headings, transparent calendar panel and uncolored days, accessible blue navigation and focus indicators. Dark photographic shortcuts and Strasbourg countdown retained.

## V12
Natural background with a localized white gradient; enlarged animated Strasbourg countdown. Reduced-motion support. Existing calendar and shortcuts unchanged.

## V13 — Balanced Layout
Desktop columns stretch to the same height; the six shortcuts fill three equal rows, aligned with the bottom of the Strasbourg countdown. Mobile layout remains stacked.

## V14
Current Brussels date outlined in parliamentary calendar. Home training section with three filtered catalogue links and four fictional December 2026 sessions. Registration toggles existing local demo enrolment state; no actual registration.

## V15 — Training visuals
Three photographic training links with rightward transparent fades. Parliament photo is local; two illustrative photos use Unsplash URLs.

## V17 Training Hover
Based on V15; synchronized blue date and registration button on row hover or keyboard focus.
