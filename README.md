# Legal-Tech Hackathon Project 

🚧 **Hackathon project — early prototype, not production-ready.** 🚧

A web-based legal tech concept exploring how to make legal processes (case intake, understanding legal grounds, mediation) more accessible. Built quickly for a hackathon as a proof of concept.

## Status

This is a **prepping-stage / MVP build** — expect rough edges, hardcoded values, and incomplete features. The goal right now is demonstrating the idea, not shipping a finished product.

## What's here so far

- **Intake forms** (`intake.html`, `udc-intake.html`) – collecting case details from a user
- **Case view** (`case.html`) – viewing a single case
- **Dashboard** (`dashboard.html`) – overview of cases
- **Legal basis** (`legal-basis.html`) – surfacing relevant legal grounds
- **Mediation** (`mediation.html`) – dispute resolution flow
- **Safety info** (`safety.html`) – safety-related resources
- **Serverless functions** (`netlify/functions/`) – backend logic via Netlify

## Tech stack

- Static HTML/CSS/JS frontend
- Netlify Functions for backend
- [any APIs/libraries you're using — fill in]

## Running locally

    git clone https://github.com/zinslash/Legal-Tech.git
    cd Legal-Tech
    npm install
    netlify dev

Then open http://localhost:8888.

## Known gaps / TODO

- [ ] Flesh out X feature
- [ ] Connect Y to real data instead of placeholders
- [ ] Clean up styling
- [ ] Remove `.env` from version control (see note below)

## ⚠️ Note

A `.env` file is currently committed to this repo. If it contains real API keys, rotate them and remove it from tracking (`git rm --cached .env` + add to `.gitignore`) — even just for a hackathon demo, don't leave live keys exposed in a public repo.

## Disclaimer

This is a hackathon prototype for demonstration purposes only — not legal advice, not production software.
