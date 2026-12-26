<h1 align="center">Dross</h1>
<p align="center">
  <img src="assets/banner.svg" alt="Dross banner: a small URL shortener built with Express, EJS, and MongoDB, with reCAPTCHA and click stats" width="100%">
</p>
<p align="center">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-server-3C873A?style=for-the-badge&logo=nodedotjs&logoColor=white">
  <img alt="Express 4.17" src="https://img.shields.io/badge/Express-4.17-000000?style=for-the-badge&logo=express&logoColor=white">
  <img alt="Mongoose 5.10" src="https://img.shields.io/badge/Mongoose-5.10-47A248?style=for-the-badge&logo=mongodb&logoColor=white">
  <img alt="EJS" src="https://img.shields.io/badge/EJS-templates-8B5CF6?style=for-the-badge">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge"></a>
</p>

Dross is a small URL shortener built with Express, EJS, and MongoDB. It accepts a long URL with an optional custom slug, verifies Google reCAPTCHA, stores the pair in MongoDB, redirects short links, and shows click counts on a stats page.

## 🧭 How it works

<p align="center">
  <img src="assets/flow.svg" alt="Flow: POST /shorten validates a URL and reCAPTCHA, stores the link in MongoDB, then GET /:slug redirects and increments clicks; /stats/:slug shows the count." width="100%">
</p>

## ✨ Features

- **Create short links** — `POST /shorten` accepts `long` and optional `short` fields plus a reCAPTCHA response.
- **Generated or custom slugs** — a valid custom slug is kept; otherwise the code uses the first 7 characters of a SHA-256 hash of the long URL.
- **Rate limits** — the `/shorten` route is limited to 10 requests per minute per IP.
- **Click tracking** — `GET /:slug` increments the stored click count and sends a 301 redirect.
- **Stats page** — `GET /stats/:slug` renders the click count for a stored short link.
- **MongoDB model** — stores `long`, `short`, `type`, and `clicks` fields through Mongoose.

## 🚀 Run locally

```sh
npm install
```

Copy `.env.example` to `.env` and set:

```env
DB_URI=your_mongodb_connection_string
SECRET_KEY=your_recaptcha_secret_key
```

Then start the app:

```sh
npm start
```

Open `http://localhost:3000`. Windows users can run [`install.bat`](install.bat) and [`start.bat`](start.bat) instead.

- [`server.js`](server.js) listens on port 3000 and currently builds displayed short links with the `dross.herokuapp.com` host; update that if you deploy elsewhere.
- [`models/short.js`](models/short.js) defines the Mongoose model.
- [`.env.example`](.env.example) lists the two required environment keys.
- [`package.json`](package.json) lists dependencies and the `npm start` script.

## 📝 License note

[`LICENSE`](LICENSE) is MIT. `package.json` currently reports `ISC`; this README does not change the metadata. The package metadata points at the upstream Dross repository, while this checkout lives at [Lebyy/dross-url-shortener](https://github.com/Lebyy/dross-url-shortener).
