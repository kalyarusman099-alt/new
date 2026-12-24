# Squichy Free — Web Pair + Custom Code

## Added features

1. **Website Pair Dashboard** → open `http://YOUR_IP:PORT/`
2. **Custom Pair Code** → set your name/prefix in `.env`

## Setup

```bash
npm install
```

Edit `.env`:

```env
PORT=3000
HOST_IP=your.server.ip
PAIR_CODE_PREFIX=SQUICHY
```

Change `PAIR_CODE_PREFIX` to your name (max 8 characters, A–Z / 0–9 only).

Examples:
- `PAIR_CODE_PREFIX=AMMAR`
- `PAIR_CODE_PREFIX=ZARAAIGF`
- `PAIR_CODE_PREFIX=SQUICHY`

```bash
npm start
```

Open browser: `http://YOUR_IP:3000/`

Enter number with country code → Get Pairing Code → enter code in WhatsApp.

## API

- `POST /api/pair` body: `{"number":"923001234567"}`
- `GET /api/code/:numero` — current code / status
- Existing worker API `/api/generate-pair` still works (needs `x-worker-secret` header)

All original bot features (squichy.js commands, multi-session, etc.) are unchanged.
