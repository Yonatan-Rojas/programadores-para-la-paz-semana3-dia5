# Programadores para la Paz — Semana 3 Día 5

A basic Node.js HTTP server demonstrating GET and POST requests as part of a community participation platform exercise.

## Run & Operate

- **Start server:** `npm start` (runs `node servidor.js` on port 5000)
- **Send POST:** `npm run post` (runs `node cliente-post.js`)
- No environment variables required.

## Stack

- **Runtime:** Node.js (built-in `http` module only, no external dependencies)
- **Package manager:** npm

## Where things live

- `servidor.js` — HTTP server with GET `/`, GET `/propuestas`, POST `/propuestas`
- `cliente-post.js` — HTTP client that sends a POST request to the server
- `instrucciones/` — Assignment instructions
- `semana3/` — Conceptual notes and reflection templates

## Architecture decisions

- Uses only Node's built-in `http` module — no Express or other frameworks
- Server binds to `0.0.0.0` and port `5000` for Replit compatibility
- Simple in-memory request/response with no database persistence

## Product

- GET `/` — Welcome message for the community platform
- GET `/propuestas` — Lists initial community proposals
- POST `/propuestas` — Accepts and echoes back a new proposal

## User preferences

_Populate as you build_

## Gotchas

- Run `npm start` before `npm run post` — the client requires the server to be up
- Port changed from 3000 to 5000 for Replit environment

## Pointers

- [Node.js http module docs](https://nodejs.org/api/http.html)
