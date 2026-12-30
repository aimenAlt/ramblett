## Ramblett

Type or speak anything into one box. It is saved at once, and AI turns it into notes, to-dos and calendar events. iOS, Android and web from one codebase. Anyone can use it on the web at [ramblett.com](https://ramblett.com), and the iPhone and Android apps are in beta. The source is private; this page is a showcase.

<p align="center">
  <a href="https://ramblett.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/iphone-dark.webp">
      <img src="assets/iphone-light.webp" width="460" alt="Ramblett on iPhone: one sentence in the capture box, and the event, to-do, note and grocery item it became">
    </picture>
  </a>
</p>

## What I designed

A calm app with little text on screen, native-feeling on each platform. I judged it side by side against Apple's own apps.

## What I decided

- Privacy is the promise: phone numbers, emails and card numbers are masked before text reaches an AI model.
- A deliberately small product: one capture box, three views.
- Capture works offline and syncs later.

## What I built

- Expo / React Native on a Supabase (Postgres) backend, with 29 edge functions.
- Row-level security on every table, enforced by a database test.
- One schema-validated model call per capture, with a second provider as failover.
- Over 400 eval cases gate every model and prompt change.
- Over 5,000 database test assertions, about 2,700 test files, 164 browser specs and 67 on-device flows.

<p align="center">
  <a href="https://ramblett.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/home-dark-1440.png">
      <img src="assets/home-light-1440.png" width="720" alt="The same app on the web: one capture saved as an event, a to-do and a note, above a to-do list">
    </picture>
  </a>
</p>

## How I built it

I acted as CTO of a team of AI coding agents (Claude Code) under written rules:

- Agent roles from intern to senior, plus an independent read-only reviewer, each with its own model, tools and limits.
- A failing test before every fix, and independent review.
- A release gate that refuses a store build unless every device passed on that exact commit.
- A check that flags any change that loosens a test, and spending limits.

**The more that is at stake, the less I delegate to AI.**

[ramblett.com](https://ramblett.com) · [altaiyeb.info](https://altaiyeb.info) · [LinkedIn](https://linkedin.com/in/aimen-altaiyeb)
