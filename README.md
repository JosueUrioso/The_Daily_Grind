# The Daily Grind

**A community hub for your local coffee shop.**

> Live demo: [josueurioso.github.io/theDailygrind](https://josueurioso.github.io/theDailygrind)

---

## The Vision

Coffee shops have always been more than a place to get a drink. They are where neighbors meet, ideas form, study sessions happen, and local culture lives. But that community energy disappears the moment you walk out the door.

**The Daily Grind** brings it online — a digital extension of your coffee shop's physical community, built for the regulars who make it special.

---

## What It Does

### Bulletin Board
A living community board where anyone at the shop can pin a note. Post an event, share a discovery, leave a lost-and-found notice, or just say something worth saying. The board captures the texture of real community — imperfect, handwritten, alive.

### Shop Chat
A live chat channel tied to your specific location. Strike up a conversation with the person across the room, find a study partner, or ask who has the charger. Real connection, no algorithms.

### Vault
A loyalty rewards system that actually feels personal. Earn points for every visit, watch your progress fill up, and redeem a free coffee when you're ready. Built into the same place you already use — no separate app, no punch card to lose.

---

## The Problem We're Solving

Local coffee shops are struggling to compete with chains that have massive loyalty apps and digital infrastructure. Meanwhile, the regulars who love these places have no way to stay connected between visits.

We give independent shops a community layer — something the big chains cannot replicate, because it is built around the people who actually belong there.

---

## Tech Stack

| Layer | Tool |
|---|---|
| Frontend | React 18 |
| Styling | Tailwind CSS + custom design tokens |
| Typography | Noto Serif · Work Sans · Space Grotesk |
| Icons | Material Symbols Outlined |
| Build | Vite |
| Deployment | GitHub Pages |

---

## Running Locally

Open `index.html` directly in any browser — no install, no build step required.

Or run the full Vite dev server:

```bash
cd coffee-community
npm install
npm run dev
```

---

## Deployment

The app is deployed as a static site via GitHub Pages from the `index.html` file at the root of this repository.

To rebuild from the Vite project:

```bash
cd coffee-community
npm run build
# copy contents of dist/ to repo root
```

---

## The Bigger Picture

This is version one. The vision is a network of neighborhood coffee shops, each with their own community board, their own regulars, their own culture — all connected through a single lightweight platform that stays out of the way and lets community happen.

Every city has a Daily Grind. We're building the place where it lives.

---

*Built at the Pursuit Hackathon · 2026*
