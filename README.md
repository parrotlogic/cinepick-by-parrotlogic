# CinePick

An offline movie picker web app packaged as a single-file HTML build (`index.html`) with a built-in catalog.

## Features
- Works offline with no external API calls or API keys required
- Single-file setup (`index.html`)

## Usage
1. Download or clone `index.html`.
2. Open `index.html` in any web browser (or host it via GitHub Pages from the repository root).

## Optional: TMDB API Key Setup (For Live-API Forks)
The default `index.html` does **not** need an API key. Only follow this if you adapt a copy to fetch live TMDB data:

1. Create and verify an account on [TMDB](https://developer.themoviedb.org/docs/getting-started).
2. Go to **Settings > API** in your TMDB account, accept the terms, and request a developer/personal API key.
3. Copy your **API Key** or **API Read Access Token**.
4. Keep credentials out of Git: store them in local browser storage, a local `.env` file ignored by Git, or a backend/proxy—never hardcode them inside `index.html` or commit them to a repository.
