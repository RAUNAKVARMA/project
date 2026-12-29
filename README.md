# TalentBridge

**Where careers restart.** This repository is Milestone 1: a responsive, interactive frontend preview for the TalentBridge product brief.

## What is in this milestone

- Candidate workspace overview, opportunity discovery, application tracker, interview entry point, community preview, market signals methodology, and profile/visibility controls.
- Responsive navigation, role search, client-side opportunity filters, save interactions, and a sample career conversation flow.
- A GitHub Actions workflow that publishes this static frontend to GitHub Pages.

The candidate, employer, and company records shown in this preview are illustrative. The roles are not live vacancies. The career conversation uses sample prompts only; no AI service is connected and answers are not saved. Profile editing, account login, applications, employer verification, messaging, and visibility controls require the backend and authentication milestones. The market signals view intentionally shows no layoff figures because no source-verified data is connected.

## Run locally

Open `index.html` in a browser, or serve this directory with any static file server. No build step or package install is needed.

## Publish with GitHub Pages

1. Push the contents of this directory to a repository where you have write access.
2. In repository **Settings â†’ Pages â†’ Build and deployment**, choose **GitHub Actions**.
3. Push to `main`. The workflow in `.github/workflows/pages.yml` publishes the site and reports the URL in the Actions run summary.

The preview is published in [RAUNAKVARMA/project](https://github.com/RAUNAKVARMA/project). GitHub Pages publishes it from the `main` branch using the workflow above.

## Production architecture still required

This frontend preview is not the production platform described in the brief. Production work remains: Next.js and TypeScript application, FastAPI REST API, PostgreSQL schema and migrations, secure authentication and role checks, private resume storage, consent and audit records, employer verification, candidate-controlled introductions, real AI interview and extraction with validated output, explainable configurable matching, recruiter and placement workflows, moderated community, and verified layoff data. The production frontend should deploy to Vercel; API and managed PostgreSQL need separate hosting. Configure service credentials as server-side environment variables only.

