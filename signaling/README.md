# WebSocket Signaling Server

The signaling server relays WebRTC SDP offers, answers, and ICE candidates between peers in the same room. This document describes the behaviour of `signaling/src/server.ts`.

## How it works

Zorv lets people edit a document together, with browsers connecting directly to each other using WebRTC. Before two browsers can connect, they need to exchange some connection details. The signaling server passes these messages between them. It does not carry document edits.

1. Each browser (a **peer**) connects to the server and joins a **room**.
2. One peer sends an **offer**, which describes how it wants to connect.
3. The other peer replies with an **answer**.
4. Both peers share **ICE candidates**, which are possible network routes to reach them.
5. WebRTC uses these details to establish a direct connection where possible.

## Connection and rooms

Start the server from `signaling/`:

```bash
npm ci
npm run build
npm start
```

Connect to `ws://localhost:8080` (or the port configured by `PORT`). The WebSocket server does not require a specific URL path.

Join a room before sending signals:

```json
{
  "type": "join-room",
  "roomId": "room-123",
  "peerId": "alice"
}
```

`roomId` and `peerId` must be nonempty strings of at most 128 characters. A connection belongs to one room at a time; joining another room leaves the previous room. Peer IDs must be unique within a room.

On joining, the client receives the existing peer IDs:

```json
{ "type": "room-peers", "roomId": "room-123", "peers": ["bob"] }
```

Existing peers receive `{"type":"peer-joined","roomId":"room-123","peerId":"alice"}`. When a peer leaves, remaining peers receive `{"type":"peer-left","roomId":"room-123","peerId":"alice"}`.

## Signaling messages

The server accepts `join-room` and `signal` as top-level client message types. Offers, answers, and ICE candidates are examples of objects carried in `signal.data`, not separate top-level message types.

The `to` field names the recipient, and `data` holds the connection details. `SDP` (Session Description Protocol) is the text format used in offers and answers. The values in `<...>` below are placeholders that the browser generates.

**Offer (Alice to Bob):**

```json
{
  "type": "signal",
  "to": "bob",
  "from": "alice",
  "data": { "sdp": { "type": "offer", "sdp": "<SDP offer>" } }
}
```

**Answer (Bob to Alice):**

```json
{
  "type": "signal",
  "to": "alice",
  "from": "bob",
  "data": { "sdp": { "type": "answer", "sdp": "<SDP answer>" } }
}
```

**ICE candidate (Alice to Bob):**

```json
{
  "type": "signal",
  "to": "bob",
  "from": "alice",
  "data": {
    "candidate": {
      "candidate": "<ICE candidate>",
      "sdpMid": "0",
      "sdpMLineIndex": 0
    }
  }
}
```

The server routes messages to `to` only when the sender has joined the same room as the recipient. It forwards the object as `{ "type": "signal", "from": "alice", "data": { ... } }`, setting `from` to the sender's joined `peerId` and omitting `to`.The server ignores the incoming `from` field and sets it to the sender's registered peerId when forwarding. `data` must be a non-null object; its inner SDP/ICE format is not validated by the relay. Invalid or undeliverable messages are silently ignored.

## Configuration

These optional settings change how the server behaves. The defaults work for local development.

| Environment variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `8080` | HTTP/WebSocket listening port |
| `AUTH_ENABLED` | `false` | Require room JWT when exactly `true` |
| `AUTH_SECRET` | unset | JWT verification secret; required when authentication is enabled |
| `ALLOWED_ORIGINS` | unset | Comma-separated allowed WebSocket origins; empty allows all |
| `RATE_LIMIT_WINDOW_MS` | `10000` | Rate-limit window (ms) |
| `RATE_LIMIT_MAX_MSGS` | `60` | Messages per connection per window |
| `RATE_LIMIT_IP_MAX_MSGS` | 5 × `RATE_LIMIT_MAX_MSGS` | Messages per IP per window |
| `MAX_CONNS_PER_IP` | `20` | Concurrent connections per IP |
| `MAX_ROOMS` | `500` | Active room limit |
| `MAX_PEERS_PER_ROOM` | `16` | Peers per room limit |

With authentication enabled, include `"token": "<JWT>"` in the `join-room` payload. The JWT must be HS256-signed with `AUTH_SECRET`, contain a numeric `exp` claim, and have a `roomId` claim matching the requested room.

The server limits WebSocket payloads to 64 KiB. Rate-limit violations and room or connection capacity limits may result in connection closure.

## Docker

Docker runs the server in a container, so you do not need to install Node.js yourself.

From `signaling/` (where the Dockerfile and package files live):

```bash
docker build -t zorv-signaling .
docker run --rm -p 8080:8080 zorv-signaling
```

To use a different port:

```bash
docker run --rm -p 9000:9000 -e PORT=9000 zorv-signaling
```