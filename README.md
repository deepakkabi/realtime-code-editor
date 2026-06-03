### Demo

https://code-sync.codersgyan.com/

## Run on a specific IP and port

This project has a backend in `server.js` and a React frontend.

### 1) Backend (Socket.IO + Python/JS runner)
Run with Administrator privileges (required for port 21 on Windows).

In this repo folder:

```bat
set HOST=10.1.1.24
set PORT=21
npm run build
node server.js
```

The server will log something like:
- `Listening on http://10.1.1.24:21`

### 2) Frontend socket connection
The frontend uses `process.env.REACT_APP_BACKEND_URL` inside `src/socket.js`.
So during build you must set it:

```bat
set HOST=10.1.1.24
set PORT=21
set REACT_APP_BACKEND_URL=http://%HOST%:%PORT%
npm run build
node server.js
```

Then open the app in a browser at:
- `http://10.1.1.24:21`

