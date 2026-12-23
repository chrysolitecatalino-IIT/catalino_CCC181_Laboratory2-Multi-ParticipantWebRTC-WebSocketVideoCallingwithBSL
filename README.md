# BSL_WebRTC — 5-Peer WebRTC Mesh Video Call

A multi-participant WebRTC video conferencing application powered by **Bonezegei Scripting Language (BSL)** over HTTPS and secure WebSockets (`wss://`). This project expands the baseline 2-peer signaling server and client into a full **5-participant mesh architecture** with live standby viewing, room chat, screen sharing, and a responsive dark-mode interface.

---

## 1. Project Overview & Group Members

### Project Overview
**BSL Mesh Studio (`BSL_WebRTC`)** demonstrates real-time peer-to-peer audio, video, and screen sharing for up to **5 simultaneous participants** using a custom BSL HTTP/WebSocket signaling server (`app.bzg`) and a single-page browser client (`public/index.html`).

Key capabilities implemented:
- **5-Peer Full-Mesh Signaling:** Slot-based peer tracking (`MAX_PEERS = 5`) with room capacity enforcement (`full` rejection) and live participant count broadcasting.
- **Standby & Active Call States:** Clients auto-connect on page load in standby mode to watch active callers before joining with their own camera and microphone.
- **Real-Time Media Controls:** Independent microphone mute, camera toggle with visual fallback overlay, and mid-call screen sharing via track replacement.
- **Integrated Room Chat:** Broadcast text messaging through the BSL WebSocket server with XSS-safe rendering.

### Group Members (Solo Project)

| Name | GitHub Username | Status | Specific Contributions |
| :--- | :--- | :--- | :--- |
| **Chrysolite M. Catalino** | [@IIT-cat](https://github.com/IIT-cat) | Solo | **EVERYTHING!!!** |

---

## 2. Setup & Installation Guide

### Prerequisites
- **Bonezegei (BSL) Runtime** `v1.3.4` (`bonezegei` / `bzg` CLI)
- **OpenSSL** (for generating local self-signed TLS certificates required by WebRTC `getUserMedia`)
- A modern WebRTC-compatible browser (Chrome, Edge, or Firefox)

### Step 1: Verify Bonezegei Installation
```bash
bonezegei --version
```

### Step 2: Install Dependencies
Clone or navigate into the project directory and install the required BSL libraries (`lib/http.bzg`):
```bash
bzg install
```

### Step 3: Generate SSL/TLS Certificates
WebRTC media APIs (`getUserMedia` / `getDisplayMedia`) require a secure HTTPS context, and `app.bzg` loads `cert/cert.pem` and `cert/key.pem` on port `443`. Generate a local self-signed certificate:

```bash
mkdir -p cert
openssl req -x509 -newkey rsa:2048 -keyout cert/key.pem -out cert/cert.pem -days 365 -nodes -subj "/CN=localhost"
```

### Step 4: Start the Server
```bash
bzg run
```
*(Note: On Linux/macOS, binding to port `443` may require elevated privileges such as `sudo bzg run`.)*

### Step 5: Open the Application
Navigate to:
```text
https://localhost
```
Accept the browser's self-signed certificate warning (e.g., **Advanced → Proceed to localhost**), then open up to 5 browser tabs or devices on the local network to test a multi-participant call.

---

## 3. WebRTC & WebSocket Implementation and UI Redesign

### A. Expanding `app.bzg` to Support 5 Participants

#### 1. Fixed-Slot Peer & Call-State Management
To support up to 5 concurrent peers reliably within BSL's runtime constraints, `app.bzg` defines `MAX_PEERS = 5` and maintains separate slot arrays via accessor functions for connected peer IDs (`p0`–`p4`) and active call status (`c0`–`c4`):

```javascript
var server = http(443);
var MAX_PEERS = 5;

var p0 = -1; var p1 = -1; var p2 = -1; var p3 = -1; var p4 = -1;
var c0 = 0;  var c1 = 0;  var c2 = 0;  var c3 = 0;  var c4 = 0;

function findEmptySlot() {
    for (var i = 0; i < MAX_PEERS; i++) {
        if (getPeer(i) == -1) {
            return i;
        }
    }
    return -1;
}
```

When a client connects to `/signal`, the server assigns an available slot or rejects the connection with `"full"` once all 5 slots are occupied, then synchronizes room state across all connected peers:

```javascript
server.onConnect = function (clientId, path) {
    if (path != "/signal") {
        server.send(clientId, "invalid-path");
        return;
    }

    var slot = findEmptySlot();
    if (slot == -1) {
        server.send(clientId, "full");
        return;
    }

    setPeer(slot, clientId);
    setInCall(slot, 0);

    server.send(clientId, buildStatePayload("welcome", clientId));
    broadcastExcept(clientId, buildStatePayload("peer-joined", clientId));
};
```

#### 2. Synchronized State Payloads & Targeted WebRTC Routing
Each room event (`welcome`, `peer-joined`, `call-joined`, `call-left`, `peer-left`) broadcasts a structured JSON snapshot containing both all connected `peers` and currently streaming `activePeers`:

```javascript
function buildStatePayload(eventType, clientId) {
    var total = countPeers();
    var allPeersJson = buildPeersArrayJson(-1);
    var activeJson = buildActivePeersJson();
    return "{\"type\":\"" + eventType + "\",\"peerId\":\"" + clientId + "\",\"peers\":" + allPeersJson + ",\"activePeers\":" + activeJson + ",\"count\":" + total + ",\"maxPeers\":" + MAX_PEERS + "}";
}
```

In `server.onData`, incoming messages are validated and routed safely. Two BSL-specific safeguards were added:
- `getField(obj, key)` checks for key presence with `regex(...)` before indexing to prevent BSL runtime errors on missing keys.
- `target.type != "null"` ensures client ID `"0"` is not skipped (since `"0" == null` evaluates to `true` in BSL).

```javascript
var target = getField(msg, "to");

// In BSL "0" == null is true, so test the type or member 0 is skipped
if (target.type != "null") {
    var targetStr = "" + target;
    var outJson = stringifyJSON(msg);
    for (var i = 0; i < MAX_PEERS; i++) {
        var peerId = getPeer(i);
        if (peerId != -1 && ("" + peerId) == targetStr) {
            server.send(peerId, outJson);
            return;
        }
    }
}
```

---

### B. Expanding `public/index.html` for a 5-Peer WebRTC Mesh

#### 1. Multi-Peer Connection & ICE Candidate Queuing
Instead of holding a single `RTCPeerConnection`, the client manages independent peer connections and per-peer ICE queues using JavaScript `Map` and `Set` structures:

```javascript
const MAX_PEERS = 5;
const rtcConfig = { iceServers: [{ urls: "stun:stun.l.google.com:19302" }] };

const roomPeers = new Set();         // All connected participant IDs (callers + standby)
const activePeers
```

---

## 4. Terminal Output Logs

#### verifying bonezegei --version (v1.3.4)
![Bonezegei version 1.3.4](Screenshots/Bonezegei%20version1.3.4.png)

#### bzg install
![bzg install screenshot](Screenshots/bzg%20install%20screenshot.png)

#### bzg run
![bzg run screenshot](Screenshots/bzg%20run%20screenshot.png)

---

## 5. Application Screenshots

![Redesigned UI](Screenshots/Redesigned%20UI.png)