# Permanent Hosting Notes

This app now runs as a Node web server with WebSocket multiplayer and account-based saved progress.

## Run Locally

```bash
npm start
```

Open:

```text
http://localhost:3000?room=DREAMXI
```

## Make It Permanent

Deploy this folder to an always-on Node host. The host must support:

- Node.js
- WebSocket connections
- Persistent storage for the `data/` folder, or a database replacement

Start command:

```bash
npm start
```

Environment variables:

```text
PORT=3000
DATA_DIR=/path/to/persistent/storage
```

If the host gives you a dynamic port, leave `PORT` unset and use the platform-provided value if it injects one.

## Login And Saved Progress

Accounts are saved server-side in:

```text
data/app-data.json
```

Passwords are hashed with Node's built-in `crypto.scrypt`. Sessions use httpOnly cookies. If the server restarts, users may need to log in again, but their progress remains saved as long as the `data/` folder is persistent.

## Important

Temporary tunnels such as localtunnel/ngrok work for testing, but they are not permanent. For a permanent public URL, deploy to a cloud host or VPS and keep `DATA_DIR` on persistent storage.
