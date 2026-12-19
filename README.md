<div align="center">
  <img src="docs/icon.svg" width="88" alt="express-mesto-gha icon">

# express-mesto-gha
**REST API backend for the Mesto photo-card app: users, cards, JWT auth.**

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)](https://expressjs.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)](https://www.mongodb.com)
[![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=flat)](https://mongoosejs.com)
[![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)](https://jwt.io)
[![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat&logo=eslint&logoColor=white)](https://eslint.org)

</div>

## About
The backend part of the Yandex Practicum "Mesto" course project (users and photo cards). It replaces the course's
shared API with an own Express + MongoDB server. It has no UI: the matching frontend lives in the other
repositories of the [Mesto series](#mesto-series).

## Features
- Sign up / sign in with email and password; passwords are hashed with bcrypt.
- JWT (7 days) stored in an `httpOnly`, `secure`, `SameSite=None` cookie named `jwt`.
- Auth middleware protecting all `/users` and `/cards` routes.
- Users: list, get by id, current user, update profile (name/about), update avatar.
- Cards: list, create, delete (owner only), like / dislike.
- Request validation with `celebrate` / `Joi` (and `validator` for URLs); Mongoose schema validation.
- Centralized error handling with custom error classes (400, 401, 403, 404, 409, 500).
- Request and error logging to JSON files via `winston` / `express-winston`.
- `helmet` security headers, `cors` with an allow-list of origins.

## API
All routes except `/signin` and `/signup` require the `jwt` cookie.

| Method | Path | Auth | Description |
| --- | --- | :---: | --- |
| POST | `/signup` | no | Create a user (`email`, `password` min 8; optional `name`, `about`, `avatar`) |
| POST | `/signin` | no | Log in, sets the `jwt` cookie |
| GET | `/users` | yes | List all users |
| GET | `/users/me` | yes | Current user |
| GET | `/users/:userId` | yes | User by id (24-char hex) |
| PATCH | `/users/me` | yes | Update `name`, `about` (2-30 chars) |
| PATCH | `/users/me/avatar` | yes | Update `avatar` (URL with protocol) |
| GET | `/cards` | yes | List all cards |
| POST | `/cards` | yes | Create a card (`name` 2-30 chars, `link` URL) |
| DELETE | `/cards/:cardId` | yes | Delete own card (403 for someone else's) |
| PUT | `/cards/:cardId/likes` | yes | Like a card |
| DELETE | `/cards/:cardId/likes` | yes | Remove the like |
| GET | `/crash-test` | no | Throws asynchronously to test process restart (course requirement) |

Unknown routes answer `404`.

### Request flow
```
request -> cors -> helmet -> json/cookie parsers -> requestLogger
        -> /signin, /signup (celebrate validation -> controller)
        -> auth (verify JWT cookie) -> /users | /cards (celebrate validation -> controller -> Mongoose)
        -> errorLogger -> celebrate errors() -> central error handler (JSON { message })
```

## Tech stack
- Node.js, Express 4
- MongoDB + Mongoose 8
- bcrypt, jsonwebtoken, cookie-parser, cors, helmet
- celebrate + Joi, validator
- winston + express-winston
- ESLint (airbnb-base), nodemon

## Project structure
```
app.js          # server setup, middleware order, DB connection, listen
routes/         # /users and /cards routers
controllers/    # request handlers for users and cards
models/         # Mongoose schemas: user, card
middlewares/    # auth (JWT), validation (celebrate), logger (winston)
errors/         # custom HTTP error classes
```

## Getting started
Requires Node.js and a running MongoDB.

```bash
npm install
npm run dev     # nodemon app.js
npm start       # same as dev (the script also uses nodemon)
npm run lint
```

Environment variables (optional, read from `.env` via `dotenv`):

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3000` | Port to listen on |
| `DB_URL` | `mongodb://127.0.0.1:27017/mestodb` | MongoDB connection string |
| `JWT_SECRET` | `dev-secret` | JWT signing secret (used when `NODE_ENV=production`; set your own) |

The CORS allow-list is hard-coded in `app.js`; edit it for your own frontend origin. Because the cookie is `secure`,
use HTTPS (or a browser that treats `localhost` as secure) when testing from a browser.

## Mesto series
| Repository | Stage |
| --- | --- |
| [mesto](https://github.com/Mea6ea6/mesto) | Vanilla JS (OOP) + Webpack frontend |
| [react-mesto](https://github.com/Mea6ea6/react-mesto) | Same frontend rewritten in React + Vite |
| **express-mesto-gha** | Express + MongoDB backend (this repo) |
| [react-mesto-api-full-gha](https://github.com/Mea6ea6/react-mesto-api-full-gha) | Full-stack monorepo: React frontend + Express backend |

## Notes
Educational project (Yandex Practicum).
