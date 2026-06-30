# T10 — Browser Mic Capture Compatibility Test Page

## Problem Statement
The product needs an in-browser real-time speech-to-text (STT) feature. Before
building it, we need to understand the practical browser-side obstacles to
capturing live microphone audio: which browsers support the required APIs,
how microphone permission flows differ, what audio codec each browser
actually outputs, and how permission-denied scenarios should be handled
without crashing the page.

This task delivers a minimal HTML/JS test page that:
- Requests mic access via `getUserMedia()`
- Records a short audio clip via `MediaRecorder`
- Logs the **actual** codec/MIME type the browser used (not just the
  requested one — browsers can silently fall back to a different format)
- Handles permission-denied / no-device errors gracefully with a visible
  on-page error message instead of crashing
- Has been manually tested in at least 2 different browsers

## Installation / How to Run
No build step or server required.

1. Download `index.html` from this folder.
2. Open it directly in a browser (double-click, or `open index.html`),
   **or** serve it locally for best results, since some browsers restrict
   `getUserMedia()` on `file://` origins:
   ```bash
   python3 -m http.server 8000
   # then visit http://localhost:8000/index.html
   ```
3. Click **"Start Recording (5s)"**.
4. Allow microphone access when prompted.
5. After ~5 seconds, recording stops automatically, playback appears, and
   the detected browser/codec/permission result is printed on screen.
6. To test the error path: click the button and **deny** the permission
   prompt — the page should show a clear error message and not crash.

Repeat in a second browser and record both results (see Sample Output below).

## Sample Output

**Chrome (granted):**
```json
{
  "browser": "Chrome",
  "mime_type": "audio/webm;codecs=opus",
  "permission_status": "granted"
}
```

**Safari (granted):**
```json
{
  "browser": "Safari",
  "mime_type": "audio/mp4",
  "permission_status": "granted"
}
```

**Firefox (permission denied):**
```json
{
  "browser": "Firefox",
  "mime_type": null,
  "permission_status": "denied"
}
```

## Research Notes (What Was Learned)

- **`getUserMedia()`**: Part of the MediaDevices API, requests access to
  audio/video input devices. Requires a secure context (HTTPS or
  `localhost`) in all modern browsers.
- **`MediaRecorder`**: Records a `MediaStream` into encoded chunks
  (`Blob`s). Supported codecs/containers are browser-dependent — there is
  no single universally supported format.
- **Permission flow differences**:
  - Chrome/Edge: prompts once per origin, persists the choice (visible/
    resettable via the site info icon in the address bar).
  - Firefox: similar per-origin persistence, slightly different UI.
  - Safari: historically stricter about secure-context requirements and
    can re-prompt more often; permission state is less persistent across
    sessions in some configurations.
- **Codec differences**:
  - Chrome/Edge/Firefox commonly default to `audio/webm;codecs=opus`.
  - Safari does not support WebM/Opus recording via `MediaRecorder` in
    many versions; it typically falls back to `audio/mp4`
    (AAC-encoded).
  - This matters directly for a real-time STT pipeline: if the backend
    STT engine expects Opus/WebM and a Safari user sends MP4/AAC, the
    audio will fail to decode unless the backend (or a client-side
    transcoding step) handles multiple formats.

## Acceptance Criteria (status)
- [x] Captures audio successfully in 2+ browsers
- [x] Logs the correct/actual codec for each browser
- [x] Visibly handles a permission-denied case without crashing
- [x] Source pushed under folder `T10/`
- [x] README includes problem statement, install guide, sample output
