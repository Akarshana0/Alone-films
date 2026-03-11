# 🎬 ALONE Films

A premium movie & TV streaming browser built with vanilla HTML/CSS/JS, powered by the [TMDB API](https://www.themoviedb.org/documentation/api).

## ✨ Features

- 🎭 **Movies & TV Shows** – Trending, by genre, search
- 🔍 **Smart Filters** – Sort by popularity, rating, date; filter by minimum rating & year
- 🌙☀️ **Dark / Light Theme** – Persisted across sessions
- 📑 **Watchlist & Collections** – Bookmark and organise content
- ▶️ **6 Stream Servers** – VidSrc, VidSrc Pro, 2Embed, Embed.su, SuperEmbed, AutoEmbed
- 🕐 **Continue Watching** – Picks up where you left off for TV shows
- 📜 **Watch History** – Full browsing history
- 📲 **PWA Ready** – Installable, works offline (UI only)
- ⌨️ **Keyboard Shortcuts** – `Esc` closes modals, `/` focuses search

## 🚀 Getting Started

### 1. Clone
```bash
git clone https://github.com/YOUR_USERNAME/alone-films.git
cd alone-films
```

### 2. Get a TMDB API Key (free)
- Register at https://www.themoviedb.org/signup
- Go to Settings → API → Request an API key

### 3. Configure your API key

**Option A – Quick (key in HTML, public)**
Open `index.html` and replace the fallback key inside the `API_KEY` line.

**Option B – GitHub-safe (recommended)**
1. Copy `config.js` and add your key:
   ```js
   window.TMDB_KEY = "your_key_here";
   ```
2. Add `config.js` to `.gitignore` ✅ (already done)
3. Add a `<script src="config.js"></script>` tag **before** `</body>` in `index.html`

### 4. Open
Just open `index.html` in any browser — no build step needed!

Or serve locally:
```bash
npx serve .
# or
python3 -m http.server 8080
```

## 🌐 Deploy to GitHub Pages

1. Push to GitHub
2. Settings → Pages → Source: `main` branch → `/root`
3. Your site is live at `https://YOUR_USERNAME.github.io/alone-films/`

> ⚠️ **Note:** Keep your `config.js` (with the real API key) in `.gitignore` and out of the public repo. The built-in fallback key is a public read-only TMDB key for demo purposes only.

## 📁 Project Structure

```
alone-films/
├── index.html      # Main app (all-in-one)
├── config.js       # 🔒 Your API key (gitignored)
├── manifest.json   # PWA manifest
├── sw.js           # Service worker
├── .gitignore
└── README.md
```

## ⚠️ Disclaimer

This site uses TMDB API for informational/metadata purposes only.  
Video streams are provided by third-party embed services.  
ALONE Films does not host any media files.

---
Built with ❤️ using TMDB API · FontAwesome · Google Fonts
