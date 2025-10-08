# 🧭 Troubleshooting Guide (Safari & Firefox)

Quick fixes for **missing APIs** detected on the Join page.

---

## Support Matrix

| API | Firefox | Safari |
|---|---|---|
| **WebTransport** | ⚙️ `about:config` → `network.webtransport.enabled=true` | ⚙️ Develop → Feature Flags → **WebTransport** |
| **WebCodecs** | ⚙️ `about:config` → `dom.media.webcodecs.enabled=true`, `dom.media.webcodecs.encoder.enabled=true` | ⚙️ Develop → Feature Flags → **WebCodecs** |
| **AudioWorklet** | ✅ Supported (needs `AudioContext`) | ✅ Supported (use `AudioContext`/`webkitAudioContext`) |
| **ReadableStream** | ✅ | ✅ |
| **MediaStreamTrackProcessor** | ❗ Partial support | ❗ Partial support |
> Use the latest browser version.

---

## Critical vs Non-Critical Errors

### Critical (must fix to join)
Seen on the Join page or Console.

| Message / Symptom | Why it blocks | What to do |
|---|---|---|
| `WebTransport is not available` / `TypeError: WebTransport is not a constructor` | Transport cannot connect | **Firefox:** enable flag below. **Safari:** enable Feature Flag below or use Safari Technology Preview. |
| Video never starts and `VideoDecoder/VideoEncoder` is undefined | WebCodecs missing | Enable WebCodecs flag below. |
| `AudioWorklet` missing (after `AudioContext` exists) | Audio pipeline cannot initialize | Ensure `AudioContext` is available. Safari may use `webkitAudioContext`. |
| `ReadableStream` undefined | Stream plumbing fails | Update the browser. Both should have it. |

### Non-Critical (join works, features limited)
These do **not** block joining, but some functionality (like camera publishing) will be disabled.

| Message / Symptom | Effect | What to do |
|---|---|---|
| `MediaStreamTrackProcessor` missing | You can **join and view streams**, but **video publishing (camera/screen sharing)** will not work. | Supported in Chrome 94+, partially in Safari and Firefox. See compatibility: [Can I Use – MediaStreamTrackProcessor](https://caniuse.com/?search=MediaStreamTrackProcessor). |

---

## Enable WebTransport

### 🦊 Firefox
1. Open `about:config`  
2. Set: `network.webtransport.enabled = true`  
3. Restart

**Docs:**  
- MDN WebTransport: https://developer.mozilla.org/en-US/docs/Web/API/WebTransport

### 🍎 Safari
1. **Settings** → **Advanced** → enable **Show Develop menu in menu bar**  
2. **Develop** → **Feature Flags** → enable **WebTransport**  
3. Restart

**Refs:**  
- Safari Technology Preview notes: https://developer.apple.com/safari/technology-preview/release-notes/  
- Can I Use (WebTransport): https://caniuse.com/webtransport

> If your stable Safari lacks these flags, install **Safari Technology Preview**.

---

## Enable WebCodecs

### 🦊 Firefox
1. Open `about:config`  
2. Set:  
   - `dom.media.webcodecs.enabled = true`  
   - `dom.media.webcodecs.encoder.enabled = true`  
3. Restart

**Docs:**  
- MDN WebCodecs: https://developer.mozilla.org/en-US/docs/Web/API/WebCodecs_API

### 🍎 Safari
**Develop** → **Feature Flags** → enable **WebCodecs**. Restart.

---

## Report Issues

If you still encounter problems after enabling the required APIs, please open an issue here:  
➡️ [https://github.com/moqtail/demo-timetravel/issues](https://github.com/moqtail/demo-timetravel/issues)

When reporting, include the following details:

- **Browser + Version:**  
  Example: `Firefox 130.0.1`, `Safari Technology Preview 199`

- **Operating System:**  
  Example: `macOS 14.5`, `Windows 11`, `Ubuntu 22.04`

- **Exact Error Message:**  
  Copy the relevant message from the **Console tab** (F12 → Console).

- **Steps to Reproduce:**  
  Explain what you clicked or typed before the error occurred.

- **Network & Certificate Info:**  
  Indicate whether you used **HTTPS** and if your **localhost certificate** is trusted.

