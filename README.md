# Tera Health · clickable prototype

Static site: `index.html` + `hero.jpg`. No build step.

## Deploy to Vercel

Option A, command line (from this folder):

    npx vercel --prod

Accept the defaults when asked (no framework, no build command, output directory `.`).

Option B, GitHub: push this folder to a new repo, then in Vercel choose "Add New → Project", import the repo, and deploy with the default settings ("Other" framework, no build command).

## What's inside

1. Apple Watch: meal detection and symptom check-in (both clickable)
2. Patient app: Today, Log, Insights, Ask tabs
3. Clinician app: review list and evidence for one patient
4. Clinician dashboard: review queue, patient detail, study view
5. Visit summary: one page for the doctor to read before a visit, with a sign-off plan, a copyable chart note and a print layout

All names and numbers are sample data.
