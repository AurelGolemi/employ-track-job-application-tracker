# EmployTrack
 
A full-stack job application tracker built to manage the job search process end-to-end. Track every application through its lifecycle, prepare for interviews with company-specific notes, and get help from an AI Copilot, all behind secure authentication.
 
**[Live Demo](https://employ-track.vercel.app/)** · **[Repository](https://github.com/AurelGolemi/employ-track-job-application-tracker)**
 
---
 
## Table of Contents
 
- [Overview](#overview)
- [Features](#features)
  - [Home Page](#home-page)
  - [Job Tracker](#job-tracker)
  - [Interview Prep](#interview-prep)
  - [Login and Authentication](#login-and-authentication)
  - [Profile and Settings](#profile-and-settings)
  - [AI Copilot](#ai-copilot)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Database Schema](#database-schema)
- [Design System](#design-system)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Deployment](#deployment)
- [Roadmap](#roadmap)
- [License](#license)
 
---
 
## Overview
 
Searching for a job means juggling dozens of companies, roles, deadlines and interview rounds. EmployTrack puts all of it in one place:
 
1. **Track** each application and move it through its own statuses.
2. **Prepare** for interviews with notes saved per company.
3. **Ask** the AI Copilot to find information and get guidance without leaving the app.
 
The app is built with Next.js and TypeScript, backed by a PostgreSQL database on Neon, and deployed on Vercel.
 
---
 
## Features
 
### Home Page
 
The home page is the public entry point of the app. It introduces EmployTrack, explains what it does, and sends visitors to sign in or create an account.
 
- Clear value proposition and a primary call-to-action (`rounded-full` button)
- Responsive layout across mobile, tablet and desktop
- Full light and dark mode support
- Signed-in users are taken straight to their dashboard instead of seeing the marketing view
 
### Job Tracker
 
The core of the app. Users record every company they apply to and manage each application through a pipeline of statuses.
 
**Application statuses**
 
| Status | Meaning |
| --- | --- |
| **Applied** | The application has been submitted |
| **Interview** | The company has invited you to interview |
| **Offered** | You received an offer |
| **Rejected** | The application was declined |
 
**What users can do**
 
- **Create** an application: company, role/position, status, and any other details they want to record
- **Read** all of their applications in a single overview
- **Update** an application, including moving it between statuses as the process advances
- **Delete** applications they no longer want to track
- **Set their own status** on each application, so the board always reflects where things really stand
- Every user sees only their own data
 
Data changes go through Next.js **server actions**, so mutations run on the server, are tied to the authenticated user, and keep the UI in sync after each change.
 
### Interview Prep
 
A dedicated section for getting ready for interviews, built around the idea that preparation is specific to each company.
 
- Save **company-specific notes** for each employer you are interviewing with
- Keep everything you need in one place: what the company does, questions to expect, points to bring up, and questions to ask
- Return to your notes before each round instead of searching through scattered documents
- Notes are private to the signed-in user
 
### Login and Authentication
 
Authentication is handled with **Neon Auth** (powered by Better Auth), integrated directly with the Neon Postgres database.
 
- Sign up and sign in flow with a dedicated login page
- Secure session handling
- Protected routes: the tracker, interview prep and profile pages require a signed-in user
- Data is scoped per user, so one account can never read another account's applications or notes
- Auth configuration is provided through environment variables (see [Environment Variables](#environment-variables))
 
### Profile and Settings
 
- Profile page for viewing and managing account details
- Settings page for user preferences
- Theme control with light and dark mode
 
### AI Copilot
 
The Copilot is a built-in assistant that helps users get around the app and work faster. It is opened through a **command-palette style interface**.
 
**Current implementation**
 
- **FlexSearch** powers fast, client-friendly full-text search across the user's data
- A **deterministic rules engine** interprets what the user types and maps it to useful results and actions
- Runs without needing an LLM, which keeps responses instant, predictable and free of API cost
 
**AI chatbot with Google Gemini**
 
The Copilot is being extended with a conversational AI chatbot powered by the **Google Gemini API**:
 
- Users type a prompt and Gemini's **text-out models** generate a written response
- Gemini is called **server-side only**, so the API key is never exposed to the browser
- The API key is stored in an environment variable (`GEMINI_API_KEY`)
- Intended use cases include interview preparation help, answering questions about the job search, and guidance on applications
 
> The rules-engine Copilot and the Gemini chatbot are complementary: the rules engine handles quick, deterministic lookups and navigation, while Gemini handles open-ended questions that need generated text.
 
---
 
## Tech Stack
 
| Layer | Technology |
| --- | --- |
| Framework | Next.js (App Router) |
| Language | TypeScript |
| Runtime | Node.js |
| Styling | Tailwind CSS |
| Database | PostgreSQL on Neon |
| ORM | Drizzle ORM |
| Authentication | Neon Auth (Better Auth) |
| Search | FlexSearch |
| AI | Google Gemini API |
| Hosting | Vercel |
 
---
 
## Architecture
 
```
employ-track/
├── app/                  # Next.js App Router: pages, layouts, route handlers
│   ├── (public)/         # Home page and login
│   └── (app)/            # Protected pages: tracker, interview prep, profile, settings
├── components/           # Shared UI components used across all pages
├── db/                   # Drizzle schema and database client
├── drizzle/              # Generated SQL migrations
├── lib/                  # Helpers: auth, Copilot search and rules engine, Gemini client
├── drizzle.config.ts     # Drizzle Kit configuration (project root)
└── README.md
```
 
> Folder names above describe the general structure. Adjust them to match the actual repository layout.
 
**Key decisions**
 
- **Server actions for mutations**: create, update and delete operations run on the server and are tied to the authenticated user.
- **Shared component architecture**: common UI lives in reusable components, which keeps every page visually consistent.
- **Custom PostgreSQL schema and migrations**: the schema is defined in Drizzle and versioned through migrations.
- **Server-side AI calls**: the Gemini API key stays on the server.
 
---
 
## Database Schema
 
The schema is defined with Drizzle ORM and migrated to Neon PostgreSQL. At a high level it contains:
 
- **Users and sessions**: managed by Neon Auth
- **Applications**: company, role, status (`applied`, `interview`, `offered`, `rejected`), timestamps, and the owning user
- **Interview prep notes**: company-specific notes, linked to the owning user
 
Apply schema changes with:
 
```bash
npx drizzle-kit push
```
 
or generate and run migrations:
 
```bash
npx drizzle-kit generate
npx drizzle-kit migrate
```
 
---
 
## Design System
 
EmployTrack follows one consistent design system across every page, inspired by Vercel's visual language.
 
- **Palette**: black, white and neutral grays
- **Themes**: full light and dark mode
- **Buttons**: `rounded-full` call-to-action buttons
- **Interaction**: `cursor-pointer` on every clickable element
- **Contrast and alignment**: readable contrast in both themes, with no misaligned text or colors
- **Clean UI**: no redundant banners over self-evident features
 
---
 
## Getting Started
 
### Prerequisites
 
- Node.js 18 or later
- A [Neon](https://neon.tech) project (PostgreSQL database and Neon Auth)
- A [Google AI Studio](https://aistudio.google.com) API key for Gemini
 
### Installation
 
```bash
# 1. Clone the repository
git clone https://github.com/AurelGolemi/employ-track-job-application-tracker.git
cd employ-track-job-application-tracker
 
# 2. Install dependencies
npm install
 
# 3. Configure environment variables
cp .env.example .env.local
 
# 4. Push the database schema
npx drizzle-kit push
 
# 5. Start the development server
npm run dev
```
 
Open [http://localhost:3000](http://localhost:3000) in your browser.
 
---
 
## Environment Variables
 
Create a `.env.local` file in the project root:
 
```env
# Neon PostgreSQL connection string
DATABASE_URL=
 
# Neon Auth
NEON_AUTH_BASE_URL=
 
# Google Gemini API key (server-side only, never expose to the client)
GEMINI_API_KEY=
```
 
Never commit `.env.local` or any real keys to version control.
 
---
 
## Available Scripts
 
| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Run the production build |
| `npm run lint` | Run the linter |
| `npx drizzle-kit push` | Push the Drizzle schema to the database |
| `npx drizzle-kit generate` | Generate SQL migrations |
| `npx drizzle-kit migrate` | Apply migrations |
 
---
 
## Deployment
 
The app is deployed on **Vercel**.
 
1. Import the repository into Vercel.
2. Add `DATABASE_URL`, `NEON_AUTH_BASE_URL` and `GEMINI_API_KEY` in the project's environment variables.
3. Make sure the database schema has been pushed to Neon.
4. Deploy.
 
Common issues to check if a deployment fails:
 
- `NEON_AUTH_BASE_URL` missing or incorrect
- Database schema not pushed before first run
- `drizzle.config.ts` not located in the project root
 
---
 
## Roadmap
 
- [ ] Expand the Gemini chatbot with context from the user's own applications
- [ ] Application reminders and follow-up dates
- [ ] Analytics on application outcomes
- [ ] Export applications to CSV
 
---
 
## License
 
This project is open source. Add your preferred license here (for example MIT).
 
---
 
Built by [Aurel Golemi](https://github.com/AurelGolemi).
 