# Village Sports Association Website

A modern, responsive static website for a village sports association built with **React**, **Vite**, and **Tailwind CSS**.

## Features

- **Home** – Hero banner, welcome text, latest news, upcoming matches
- **About Us** – History, mission, vision
- **Sports** – Cricket, Football, Kabaddi, Volleyball, Kho-Kho with images
- **Tournaments** – Upcoming and past tournaments (date, venue, winners)
- **Gallery** – Photos and video placeholders with lightbox
- **Members** – Committee members with name, role, photo
- **Contact** – Contact form, phone, email, Google Map embed

## Design

- Clean, modern UI with sports theme (green, blue, orange)
- Fully responsive (mobile-friendly)
- Outfit + DM Sans fonts, Tailwind styling
- Navbar with “Join Our Sports Association” CTA, footer with links and contact

## Tech Stack

- React 18 + Vite
- React Router DOM
- Tailwind CSS
- No backend (static site); dummy data in `src/data/dummyData.js`

## Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

## Build for production

```bash
npm run build
```

Output is in the `dist` folder. Deploy to any static host (Netlify, Vercel, GitHub Pages, etc.).

## Customize

- **Content**: Edit `src/data/dummyData.js` for news, matches, sports, tournaments, members, contact info, and map embed URL.
- **Images**: Replace Unsplash URLs in `dummyData.js` with your own images or keep placeholders.
- **Map**: Replace `contactInfo.mapEmbed` with your village location’s Google Maps embed URL.
