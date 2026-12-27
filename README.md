<p align="center">
  <img src="./assets/profile.svg" width="100%" alt="Sofiane Belhia — Full-stack developer">
</p>

<p align="center">
  <strong>Open to remote roles and freelance projects</strong> · Algeria (UTC+1)
</p>

<p align="center">
  I build scheduling tools, dashboards and multilingual websites with React, Next.js and Supabase.
</p>

<p align="center">
  <a href="mailto:sofianemekkibelhia@gmail.com">Email me</a> ·
  <a href="https://www.linkedin.com/in/sofiane-belhia/">LinkedIn</a> ·
  <a href="https://hybridemotiondz.netlify.app/clients">Live feedback dashboard</a> ·
  <a href="https://toji-coaching.netlify.app/">Live coaching site</a>
</p>

## Tech stack

<p align="center">
  <img src="./assets/frontend.svg" alt="React, TypeScript, JavaScript, Tailwind CSS and Next.js">
  <img src="./assets/tools.svg" alt="Node.js, Supabase, PostgreSQL, Vite and Git">
</p>

## Selected work

### [Dental clinic dashboard](https://github.com/BelhiaSofiane/Dentist-Clinic)

As a registered nurse, I’m often away from the screen mid-shift. I designed the waiting room view so staff can see at a glance who’s in consultation and who’s next. [Supabase Realtime updates the queue](https://github.com/BelhiaSofiane/Dentist-Clinic/blob/main/src/pages/WaitingRoom.jsx#L15-L36) when staff change a booking or mark a no-show.

### [HybridEmotion DZ](https://github.com/BelhiaSofiane/hybridemotiondz)

A review like *“Service mli7, mais la livraison était en retard”* praises the service and flags a late delivery. Algerian businesses can upload a CSV of reviews in Darija, French and Arabic to see recurring themes and delivery complaints. My [serverless function](https://github.com/BelhiaSofiane/hybridemotiondz/blob/main/netlify/functions/analyzeClients.js) processes comments in batches and validates OpenAI responses with Zod.

### [Toji Coaching](https://github.com/BelhiaSofiane/Toji-Coaching)

Visitors can compare four coaching plans, check monthly prices and contact the coach on WhatsApp. I built the site in French and English and added a right-to-left layout for Arabic.

## Engineering notes

- **[MediGuide](https://github.com/BelhiaSofiane/MediGuide#architecture)** is a simulated symptom log. I used PostgreSQL row-level security to limit each user to their own records. The [React client](https://github.com/BelhiaSofiane/MediGuide/blob/main/frontend/src/App.jsx#L46-L87) also ignores late responses from the previous session.
- **[Infinity Store](https://github.com/BelhiaSofiane/infinity-store-be)** is a bilingual storefront preview built with Next.js and TypeScript. I wrote [catalog checks](https://github.com/BelhiaSofiane/infinity-store-be/blob/main/scripts/validation.mjs#L6-L21) that flag missing prices, incomplete translations and expired approvals.

## Work with me

**Hiring for a remote team?** I’d love to hear about the role and what I’d be building.

**Planning a freelance project?** Tell me who it’s for, what they need to do and your target date.

[sofianemekkibelhia@gmail.com](mailto:sofianemekkibelhia@gmail.com)
