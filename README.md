# 10 - Async Programming: WebChat

Tutorial submission combining the WebSocket server and the Yew client into a single repository.

## Structure

- [`SimpleWebsocketServer/`](./SimpleWebsocketServer) — WebSocket server written in TypeScript.
- [`YewChat/`](./YewChat) — Chat client written in Rust + Yew (compiled to WebAssembly).

## Running the full system locally

Open two terminals.

**Terminal 1 — server:**
```bash
cd SimpleWebsocketServer
npm install
npm start
```

**Terminal 2 — client:**
```bash
cd YewChat
npm install
npm start
```

Then open the client URL printed in terminal 2 in your browser. The client connects to the server over WebSocket.

See each project's own `README.md` for more details.

## 3.1 Original Code

Screenshots of the original `websockets-part2` client running locally against the WebSocket server.

### Code

![Code](./images/image-1-tutor-3.1.jpg)

### Login screen

![Login screen](./images/image-2-tutor-3.1.jpg)

### Chat

![Chat](./images/image-3-tutor-3.1.jpg)
