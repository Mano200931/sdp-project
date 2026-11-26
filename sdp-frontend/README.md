# SdP Project – Frontend Demo

A responsive, frontend-only prototype for the **AI-Powered Societal Problems & Solution Matchmaking Platform** described in the project presentation.

## Included
- Login screen with demo role selection (Citizen, Solution provider, Authority)
- Overview dashboard with report statistics and recent issues
- Explore problems with search and category/status filters
- Submit a community problem report
- Example solution-provider matches
- Browser `localStorage` persistence for the signed-in demo user and submitted reports

## Run locally

**Option 1 – simplest:**
1. Download and extract the project folder.
2. Open the folder in VS Code.
3. Open `index.html` in a browser.

**Option 2 – VS Code Live Server:**
1. Open the `sdp-frontend` folder in VS Code.
2. Install the **Live Server** extension if it is not already installed.
3. Right-click `index.html` → **Open with Live Server**.

You can also run a local server with Python from this folder:

```bash
python -m http.server 5500
```

Then open `http://localhost:5500`.

## Demo usage
- Enter any name and choose a role. No password is required in this prototype.
- Submit a problem from **My reports**.
- Your reports are stored in this browser using `localStorage`.
- Use **Explore problems** to search/filter sample and newly submitted reports.
- Use **Sign out** to return to login.

## Important: frontend-only limitations
This prototype does **not** include a Node.js backend, MySQL database, OpenAI integration, real authentication, real media upload, GPS/geotagging, verified providers, notifications, or live collaboration. AI labels, match scores and sample provider profiles are illustrative UI content. Those features need backend APIs and database integration before production use.

## Project structure

```text
sdp-frontend/
├── index.html   # Login and dashboard structure
├── style.css    # Responsive styling
├── app.js       # Navigation, demo data and browser-side interactions
└── README.md    # Setup and run instructions
```
