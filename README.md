# Blazing Sun HTTP/2 Server: Chat + Google Drive Uploader

A learning project: a Node.js HTTP/2 server built on the core `http2` module (no framework). It serves static files with HTTP/2 server push, runs a small real-time chat over Server-Sent Events, and includes a Google Drive file uploader that signs in with Google OAuth 2.0 in the browser.

![Screenshot](screenshot.png)

## Features

- HTTPS HTTP/2 server (`http2.createSecureServer`) on port 4000 (or `PORT`)
- HTTP/2 server push: CSS and JS are pushed together with `index.html` and the `/logged` page
- Static files preloaded at startup with file descriptors and MIME types (`mime-types`)
- Chat over Server-Sent Events:
  - `GET /register` opens the event stream and adds the user (taken from the `user` cookie)
  - `POST /message` broadcasts a message to every connected user
  - `GET /users` returns the list of online users
  - join/leave events are broadcast to everyone
- Google Drive uploader: OAuth 2.0 sign-in redirect, code-for-token exchange, then file upload to Drive (jQuery AJAX)

## Tech stack

- Node.js core `http2`, `fs`, `path`
- `cookie`, `mime-types`
- Front end: HTML, CSS, vanilla JavaScript, jQuery 3.5.1, `EventSource`
- Google OAuth 2.0 and Google Drive API

## Getting started

Requires Node.js.

```bash
npm install
npm start      # node server.js
# or, with nodemon installed globally:
npm run dev
```

The server listens on `https://127.0.0.1:4000`.

Before running it yourself:

- **TLS certificate:** the server loads `ssl/cert3.pem` and `ssl/key3.pem`. Generate your own certificate and key for your local hostname and put them there.
- **Google OAuth:** create an OAuth client in Google Cloud Console with the Drive scope, then set your own client ID, client secret and redirect URI (`https://<your-host>:4000/logged`) in `public/main.js`, `public/logged.js` and `public/logged.html`.

## Project structure

```
├── server.js          # HTTP/2 server, push, SSE chat endpoints, static file serving
├── src/helper.js      # loads public/ files with descriptors and headers
├── public/            # index.html, logged.html, chat + Drive upload scripts and styles
└── ssl/               # TLS certificate and key
```

## Credits

The chat part is based on [ebakhtarov/http2-chat-example](https://github.com/ebakhtarov/http2-chat-example).

## License

PolyForm Noncommercial License 1.0.0. See [LICENSE](LICENSE).
