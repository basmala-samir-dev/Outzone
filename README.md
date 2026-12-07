# Outzone: Egypt Adventure Tours Landing Page

A single-page landing site for an Egypt adventure-tours concept. A full-screen desert photograph sits behind the whole page, with a dark blurred navbar and three glassmorphism trip cards floating on top of it.

**Live demo:** https://outzone-omega.vercel.app

## What's on the page
- Full-bleed background photo (Wadi El Rayan) fixed behind every section
- Dark translucent navbar with a blur effect and the OUTZONE wordmark in gold
- Centred headline: "Discover Egypt's Hidden Adventures"
- Three trip cards, each with trip name, price, activity badge, location, duration and a "Book Now" button:
  - Wadi El Rayan | Desert Safari | Fayoum, Egypt | 1 Day | $70
  - Blue Hole, Dahab | Free Diving | Dahab, South Sinai | 2 Days, 1 Night | $100
  - Mount Moses | Night Hiking | Saint Catherine, South Sinai | 1 Night | $120

## Tech stack
- HTML5 (one index.html)
- CSS3: fixed background-size cover, backdrop-filter blur, rgba transparency, border-radius, box-shadow
- No JavaScript, no framework, no dependencies, no build step

## Run locally
git clone https://github.com/basmala-samir-dev/Outzone.git
cd Outzone

Then open index.html in a browser, or serve it with: python3 -m http.server 8000
and visit http://localhost:8000

## Project structure
Outzone/
- index.html
- css/style.css
- images/nature.jpeg
- README.md

## Known limits
- The "Book Now" buttons are visual only; there is no booking flow and no JavaScript behind them.
- The cards use fixed 300x380px sizing and there are no media queries.
- Trip data is hard-coded in the HTML.
