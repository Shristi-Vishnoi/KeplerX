# 🪐 KeplerX

**An interactive 3D solar system simulator with live NASA data, built with Three.js.**

KeplerX lets you explore an accurately-scaled, animated solar system in the browser — orbit speeds and rotation periods are based on real astronomical data — while pulling in live data from four NASA public APIs: daily astronomy photos, tracked near-Earth asteroids, solar flare activity, and active natural events on Earth. It also includes a space trivia quiz, a favorites system, and a live space news feed.

## ✨ Features:-
### 3D Solar System Simulator
- All 8 planets orbiting the Sun with real relative orbital periods and rotation speeds
- Click any planet (or the Sun) to see facts, size, orbital period, temperature, and moon count
- Free-look camera — drag to rotate a full 360°, scroll or use the slider to zoom
- Adjustable animation speed (0x–5x), with play/pause
- Toggle orbit lines and planet labels on/off
- Dark/Light theme toggle
- Saturn's rings, Sun bloom/corona effect, and a 10,000-star animated starfield
![KeplerX Simulator](screenshots/simulation.png)

### ⭐ Favorites
- Star any planet from its detail panel to save it
- Dedicated Favorites page lists everything you've saved, with a one-click jump back into the simulator focused on that planet
![favorites](screenshots/favorites.png)

### 🧠 Space Quiz
- 10 randomized multiple-choice questions per playthrough, drawn from a 12-question bank covering real planet facts
- Instant right/wrong feedback per answer
- Tracks your best score and total attempts locally
![space Quiz](screenshots/spacequiz.png)

### 🛰️ NASA Live Data Panel
Pulls real, current data from NASA's open APIs — no static/fake content:

| Source | What it shows |
|--------|---------------|
| **APOD** | Astronomy Picture of the Day — today's image, title, and explanation |
![Astronomy Picture of the Day](screenshots/apod-view.png)
*Today's live APOD image, pulled directly from NASA's API*

| **NeoWs** | Near-Earth asteroids tracked today — size, hazard flag, miss distance; click any asteroid for full orbital detail (period, orbit class, next close approach) |
![Near-Earth Objects](screenshots/near-earth-objectview.png)
*Tracked asteroids for today — click any one for full orbital detail*

| **DONKI** | Solar flares from the last 7 days — class, peak time, source region; click for full flare detail |
![Solar Flares](screenshots/Solar-Activity.png)

| **EONET** | Active natural events on Earth right now (wildfires, storms, etc.) — click for category and data source |
![Active Earth Events](screenshots/ActiveEarthEvents.png)

### Account System
- Sign up / log in (client-side, `localStorage`-based)
- Stay logged in across visits — no repeated login prompts until you log out
- Profile page showing account info and join date
![Profile Page](screenshots/profile.png)
- Settings page for display preferences
- Help/FAQ page
![Help&FAQ Page](screenshots/Help&FAQS.png)

### Home Page
- Animated, ever-shifting nebula and starfield background — colors and star positions continuously drift and pulse using pure CSS, never static or repeating identically
- Live, scrolling space news feed (via the Spaceflight News API) with thumbnails, source, and date
![Home Page](screenshots/homepage.png)

---

## ⌨️ Keyboard Shortcuts (Simulator)

| Key | Action |
|-----|--------|
|`Space`| Play / Pause |
| `R` | Reset camera view |
| `O` | Toggle orbit lines |
| `L` | Toggle planet labels |
| `↑` / `↓` | Increase / decrease animation speed |
| `Esc` | Close planet detail panel |

---

## 🚀 Getting Started

### 1. Get a free NASA API key
Visit [api.nasa.gov](https://api.nasa.gov), sign up with your email — you'll get a key instantly (no approval wait). This unlocks 1,000 requests/hour, well above the shared `DEMO_KEY` limit (30/hour).

### 2. Add your key
In `index.html` and `simulation.html`, find:
```javascript
const NASA_API_KEY = 'DEMO_KEY';
```
and replace `'DEMO_KEY'` with your own key.

> Note: EONET (Earth events) and the space news feed don't require a key — only APOD, NeoWs, and DONKI do.

### 3. Run it
This is a static site — no build step, no dependencies to install.
- **Quickest:** open `simulation.html` directly in a browser
- **Recommended:** serve the folder with a local server (e.g. VS Code's "Live Server" extension) so relative links between pages resolve correctly

### 4. Try it out
1. Sign up for an account on `signup.html`
2. Log in — you'll stay logged in across visits until you log out
3. Click **Launch Simulation** to explore the solar system
4. Click the 🛰️ **NASA Live Data** button to see today's live data
5. Star a planet to save it to Favorites, or take the Space Quiz from the sidebar

---

## 📁 Project Structure

```
KeplerX/
├── index.html         # 3D solar system simulator + NASA data panel
├── simulation.html    # Home page — hero, live news, sidebar nav
├── profile.html        # User profile page
├── signup.html          # Signup form
├── favorites.html         # Saved/starred planets
├── help.html                # FAQ / help page
├── login.html                 # Login form
├── quiz.html                    # Space trivia quiz
├── settings.html                  # Display preferences
└── README.md
```

---

## 🛠️ Built With
- HTML5
- CSS
- [Three.js](https://threejs.org/) (r128) — 3D rendering
- Vanilla JavaScript — no frameworks, no build tools
- [NASA Open APIs](https://api.nasa.gov) — APOD, NeoWs, DONKI, EONET
- [Spaceflight News API](https://api.spaceflightnewsapi.net) — live space news
- Font Awesome — icons

---

## ⚠️ A Note on Authentication

The login/signup system uses `localStorage` for simplicity and is intended as a **client-side demo**, not production-grade security. Passwords are stored in plain text in the browser's local storage. This is fine for a portfolio project running entirely in the browser, but should not be used as-is for anything handling real user data.

---

## 🔭 Possible Future Improvements

- **Email OTP verification during signup** — in progress, not yet part of the live app
- Backend + database for real authentication
- Moons for planets that have them
- Achievements/badges system

---



