<div align="center">

# 🤖 CaptchaRizz

**A CAPTCHA alternative that checks whether you're human with culture-savvy prompts (slang, meme logic, tiny expression tasks) instead of traffic lights.**

Built for the **UQIES Hackathon** (September 2025).

</div>

## The idea

Traffic-light CAPTCHAs are annoying for people and increasingly easy for bots. CaptchaRizz bets on the opposite: prompts that depend on current human culture, which are quick for people to answer and awkward for automated solvers.

1. **Enter the gate.** You hit a protected page and need to prove you're real.
2. **Pass the vibe check.** Answer one quick human-only prompt.
3. **You're in.** Humans get through and bots get blocked.

## What's built

- Animated landing page that pitches the product
- Waitlist sign-up, wired to the API with validation and duplicate checks
- Login page, plus sign-up and login endpoints with bcrypt-hashed passwords

> **Status:** hackathon prototype. The AI-generated challenges and the embeddable widget are the concept and aren't implemented yet. Accounts and waitlist entries are kept in memory, so they reset when the server restarts.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, Framer Motion, TanStack Query, Wouter |
| Backend | Node.js, Express, Zod, bcrypt |
| Data | In-memory store, with a Drizzle ORM schema ready for PostgreSQL |

## Running it locally

Needs Node.js 20+ on macOS, Linux or WSL. The dev server doesn't start on native Windows yet.

```bash
npm install
npm run dev
```

The app runs at `http://localhost:5000`.

## Project structure

```text
client/   React frontend (pages: home, login)
server/   Express API: auth and waitlist routes, storage layer
shared/   Drizzle schema and Zod types shared by client and server
```

## Team

| Name | Role |
|---|---|
| Euan Fraser | Frontend & integration |
| Ming Xuan (Ivan) Chong ([@ivan-chongmx](https://github.com/ivan-chongmx)) | Backend & database |
| Mo Alizadeh | Marketing & UI |
| Keith Arputham | Backend |
