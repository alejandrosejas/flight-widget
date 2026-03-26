# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Flight departure board widget that displays real-time flight departures from Toronto Pearson Airport. The UI mimics a physical airport flip-board with letter-by-letter animation.

## Architecture

- **Backend**: Express.js server (`server.js`) on port 8000. Single `/flights` endpoint proxies the RapidAPI Toronto Pearson Airport departures API, returning the first 6 results.
- **Frontend**: Vanilla JS/HTML/CSS in `client/`. `app.js` fetches from the backend and dynamically builds a table with flip-animation per character. Served as static files (open `client/index.html` directly in a browser).
- **API Key**: The backend reads `RAPID_API_KEY` from a `.env` file via dotenv.

## Commands

```bash
npm install          # Install dependencies
npm run start        # Start backend with nodemon (auto-reload on changes)
```

No test suite or linter is configured.

## Environment Setup

Create a `.env` file in the project root with:
```
RAPID_API_KEY=<your-rapidapi-key>
```
