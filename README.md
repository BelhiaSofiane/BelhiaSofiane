<p align="center">
  <a href="https://sofiane-belhia.sofianebelhia150.workers.dev/"><img src="./assets/profile.svg" width="100%" alt="Sofiane Belhia — Full-stack developer. Open my portfolio"></a>
</p>

<p align="center">
  <a href="https://sofiane-belhia.sofianebelhia150.workers.dev/"><img src="./assets/portfolio.svg" width="256" height="52" alt="View my portfolio ↗"></a>
</p>

<p align="center">
  <strong>Open to remote roles and freelance projects</strong> · Algeria (UTC+1)
</p>

<p align="center">
  I build automation tools, dashboards and multilingual websites with Python, React and Next.js.
</p>

<p align="center">
  <a href="mailto:sofianemekkibelhia@gmail.com">Email me</a> ·
  <a href="https://www.linkedin.com/in/sofiane-belhia/">LinkedIn</a> ·
  <a href="https://playwright-lead-gen.sofianebelhia150.workers.dev/">Try Playwright Lead Gen</a> ·
  <a href="#live-demos">Explore 8 live demos ↓</a>
</p>

## Featured project

### Playwright Lead Gen · Real estate desktop app

I built a Windows app that helps Algerian real estate agents find people looking to rent, buy or sell homes in Facebook groups. It sorts posts by intent, flags possible duplicates and keeps call notes and reminders alongside each lead.

**Real estate agents tested the app and gave me positive feedback.** The interface supports French, Arabic and English.

**Python · Playwright · SQLite**

**[Try the interactive demo ↗](https://playwright-lead-gen.sofianebelhia150.workers.dev/)** · [Read the case study](https://github.com/BelhiaSofiane/BelhiaSofiane/blob/main/projects/playwright-lead-gen.md)

## Tech stack

<p align="center">
  <img src="./assets/frontend.svg" alt="React, TypeScript, JavaScript, Tailwind CSS and Next.js">
  <img src="./assets/tools.svg" alt="Node.js, Supabase, PostgreSQL, Vite and Git">
</p>

## Live demos

| Live demo ↗ | What to try | Code or case study |
| --- | --- | --- |
| **[Playwright Lead Gen](https://playwright-lead-gen.sofianebelhia150.workers.dev/)** | Simulate a scan, compare fictional posts and schedule a callback. | [Case study](https://github.com/BelhiaSofiane/BelhiaSofiane/blob/main/projects/playwright-lead-gen.md) |
| **[SmileCare · Dental clinic](https://dentist-clinic.sofianebelhia150.workers.dev/)** | Switch between admin and front desk, then follow the waiting room queue with fictional patients. | [React + Supabase](https://github.com/BelhiaSofiane/Dentist-Clinic) |
| **[HybridEmotion DZ](https://hybridemotiondz.sofianebelhia150.workers.dev/clients)** | Filter 12 sample reviews by city or sentiment and export a PDF report. | [React + Node.js](https://github.com/BelhiaSofiane/hybridemotiondz) |
| **[Toji Coaching](https://toji-coaching.sofianebelhia150.workers.dev/)** | Compare coaching plans in French, English or right-to-left Arabic. | [React + i18next](https://github.com/BelhiaSofiane/Toji-Coaching) |
| **[Sofiane Belhia Studio](https://website-template.sofianebelhia150.workers.dev/)** | Explore three website designs, from a landing page to a multi-page publication. | [React + GSAP](https://github.com/BelhiaSofiane/Website-Template) |
| **[Zakinus Store](https://infinity-store.sofianebelhia150.workers.dev/)** | Browse the French and English catalog and compare sample prices. Checkout is disabled. | [Next.js + TypeScript](https://github.com/BelhiaSofiane/infinity-store-be) |
| **[MediGuide](https://mediguide.sofianebelhia150.workers.dev/)** | Save a fictional checkup and review the sample history. Refresh to reset. | [React + Supabase](https://github.com/BelhiaSofiane/MediGuide) |
| **[Home Budget](https://budgeting-app.sofianebelhia150.workers.dev/)** | Set a budget, log an expense and see the balance update. Data stays in your browser. | [React Router](https://github.com/BelhiaSofiane/Budgeting-App) |

## Behind the projects

### [Dental clinic dashboard](https://github.com/BelhiaSofiane/Dentist-Clinic)

As a registered nurse, I’m often away from the screen mid-shift. I designed the waiting room view so staff can see at a glance who’s in consultation and who’s next. [Supabase Realtime updates the queue](https://github.com/BelhiaSofiane/Dentist-Clinic/blob/main/src/pages/WaitingRoom.jsx#L15-L36) when staff change a booking or mark a no-show.

### [HybridEmotion DZ](https://github.com/BelhiaSofiane/hybridemotiondz)

A review like *“Service mli7, mais la livraison était en retard”* praises the service and flags a late delivery. Algerian businesses can upload a CSV of reviews in Darija, French and Arabic to see recurring themes and delivery complaints. My [serverless function](https://github.com/BelhiaSofiane/hybridemotiondz/blob/main/netlify/functions/analyzeClients.js) processes comments in batches and validates OpenAI responses with Zod.

## Engineering notes

- **[MediGuide](https://github.com/BelhiaSofiane/MediGuide#architecture)** is a simulated symptom log. I used PostgreSQL row-level security to limit each user to their own records. The [React client](https://github.com/BelhiaSofiane/MediGuide/blob/main/frontend/src/App.jsx#L46-L87) also ignores late responses from the previous session.
- **[Infinity Store](https://github.com/BelhiaSofiane/infinity-store-be)** is a bilingual storefront preview built with Next.js and TypeScript. I wrote [catalog checks](https://github.com/BelhiaSofiane/infinity-store-be/blob/main/scripts/validation.mjs#L6-L21) that flag missing prices, incomplete translations and expired approvals.

## Work with me

**Hiring for a remote team?** I’d love to hear about the role and what I’d be building.

**Planning a freelance project?** Tell me who it’s for, what they need to do and your target date.

[sofianemekkibelhia@gmail.com](mailto:sofianemekkibelhia@gmail.com) · **[View my portfolio ↗](https://sofiane-belhia.sofianebelhia150.workers.dev/)**
