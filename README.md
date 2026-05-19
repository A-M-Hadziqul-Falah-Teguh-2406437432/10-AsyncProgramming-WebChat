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

## Experiment 3.2: Be Creative!

### Login screen

![Login screen](./images/image-1-tutor-3.2.jpg)

### Chat

![Chat](./images/image-2-tutor-3.2.jpg)

### What I changed and why

I rebranded the application from the generic *YewChat* into a more personal **"Hadziq's Hangout"**, giving the product its own identity instead of leaving the upstream defaults. On the login page I added a large bold heading with a waving-hand emoji and an italic tagline — *"Where your day gets a little less serious."* — placed above the existing form, plus I rewrote the input placeholder to *"Pick a nickname..."* and the call-to-action button to *"Let's hang!"* so the copy matches the friendlier vibe. The browser tab title in `static/index.html` was also updated so the new branding follows the user even when the tab is in the background.

The more substantial change is in the user sidebar on the chat page: in the original code every connected user displayed the hardcoded string `"Hi there!"` underneath their name, which conveyed no real information. I replaced that with a small derived-state computation that, for each user `u`, walks `self.messages.iter().rev()` and uses `Iterator::find` to grab that user's most recent message — falling back to the placeholder `"say hi 👋"` when they haven't spoken yet, and showing `"🎞️ sent a GIF"` when their last message is a GIF URL so the sidebar stays readable. I also added Tailwind's `truncate` utility (with `min-w-0` on the flex parent so truncation actually kicks in) to keep the preview on a single line.

Technically this fits cleanly into Yew's reactive model without changing the data flow: the `Chat` component is a `struct` component whose `view` function re-renders whenever `update` returns `true`, which already happens on every `MsgTypes::Users` and `MsgTypes::Message` event handled by the `EventBus` bridge. Because the last-message lookup runs inside `view`, it automatically stays in sync with `self.messages` and `self.users` without any new state, new messages, or any change to the WebSocket protocol — the `MessageData`, `WebSocketMessage`, and `UserProfile` types are untouched. The modifications are confined to the presentation layer: `src/components/login.rs`, `src/components/chat.rs`, and `static/index.html`, so the routing in `src/lib.rs` and the services in `src/services/` (`websocket.rs` and `event_bus.rs`) continue to work exactly as before.
