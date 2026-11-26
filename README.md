# WebRTC Video Broadcast

Peer-to-peer video and audio calling in the browser, built with **React**, **WebRTC** and a lightweight **Socket.IO** signaling server.

The media streams travel directly between browsers. The Node.js server only relays the signaling messages (SDP offers, answers and ICE candidates) that two peers need to find each other.

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)

## Features

- Start and stop a camera and microphone broadcast with `getUserMedia`
- Connect to another user by their socket ID and open an `RTCPeerConnection`
- Signaling over Socket.IO: offers, answers and ICE candidates are relayed to the intended peer only
- ICE candidates that arrive before the remote description are buffered and applied afterwards
- Multiple remote streams are rendered side by side

## How it works

```
 Browser A                    Signaling server                   Browser B
 ─────────                    (Express + Socket.IO)              ─────────
 getUserMedia()
 createOffer()  ── send-signal ──►  relay to B  ── receive-signal ──►  setRemoteDescription()
                                                                      createAnswer()
 setRemoteDescription() ◄─ receive-signal ── relay to A ◄── send-signal ──
 ICE candidates  ◄──────────────── relayed both ways ────────────────►  ICE candidates

 ◄════════════════════ direct peer-to-peer audio/video ═════════════════════►
```

## Project structure

```
websocket/
├── backend/
│   ├── server.js                 # Express + Socket.IO signaling server (port 5000)
│   └── package.json
└── frontend/web-socket/
    ├── src/
    │   ├── App.jsx
    │   └── components/
    │       └── WebSocketComponent.jsx   # WebRTC logic and video UI
    ├── index.html
    └── package.json
```

## Getting started

**Requirements:** Node.js 18 or later, and a browser with camera and microphone access.

### 1. Start the signaling server

```bash
cd backend
npm install
node server.js
```

The server listens on port `5000`.

### 2. Start the frontend

```bash
cd frontend/web-socket
npm install
npm run dev
```

Open the app in two browser windows (or on two devices on the same network).

### 3. Make a call

1. Click **Start Broadcast** in both windows and allow camera access.
2. Copy one user's socket ID (it is printed in the server console when they connect).
3. Paste it into **Recipient ID** in the other window and click **Connect to Recipient**.

> To test across devices, change the server URL in `src/components/WebSocketComponent.jsx` from `http://localhost:5000` to your machine's local IP address.

## Roadmap

- Show each user's own ID in the UI so it can be shared easily
- Add STUN/TURN server configuration for calls across different networks
- Add text chat alongside video

## Author

**Samson Debebe** · [@samsondebebe](https://github.com/samsondebebe)
