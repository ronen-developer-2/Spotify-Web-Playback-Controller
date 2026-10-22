# Privacy Policy — Spotify-Web Playback Controller

**Last Updated**: October 2026

Spotify-Web Playback Controller ("we", "our", or "the Extension") is committed to protecting your privacy. This Privacy Policy explains our data collection and handling practices in compliance with the **Google Chrome Web Store User Data Policy**.

---

## 1. Single Purpose & Data Minimization

The Extension operates with a single purpose: to allow users to control playback on the Spotify Web Player (`open.spotify.com`) via global shortcuts, a popup mini-player, speed controller, sleep timer, and focus productivity analytics.

---

## 2. Information We DO NOT Collect (Zero PII)

We adhere to strict privacy standards:
- **No Spotify Credentials or Account Tokens**: We never access, capture, or store your Spotify passwords, login sessions, or OAuth tokens.
- **No Personal Identifiable Information (PII)**: We do not collect names, email addresses, IP addresses, or browsing history.
- **No Browsing History Access**: We adhere strictly to the Principle of Least Privilege and do not request the `tabs` permission. We cannot read your browsing history.
- **Incognito Mode Strictly Honored**: If you use the extension in Incognito mode, playback history, track titles, artists, and listening durations are **strictly never saved or tracked**.
- **No Listening History Tracking to Remote Servers**: All listening analytics (focus minutes, streak days, top artists) are computed and stored **100% locally** in your browser's `chrome.storage.local`.

---

## 3. Diagnostic & Error Telemetry (Optional & Anonymized)

To ensure extension stability and proactively identify bugs across browser updates, the Extension includes an optional diagnostic reporting mechanism:

### What Is Collected in Diagnostics:
- **Sanitized Error Stack Traces**: Error name and message (with user directory paths, emails, and tokens automatically redacted).
- **Technical Context**: Extension version, Chrome browser version, and OS platform (e.g., `Windows`, `macOS`, `Linux`).
- **Timestamp**: Date and time of the runtime error.

### How It Works:
- **Local Ring Buffer**: Errors are stored in a small FIFO buffer in your local browser storage (limited to a maximum of 50 entries).
- **Weekly Batch Dispatch**: Once every 7 days (via `chrome.alarms`), the buffered diagnostic summary is sent to our error monitoring endpoint only if enabled. Once dispatched, the local buffer is cleared.
- **Optional Permission**: Network communication to the diagnostic endpoint is governed under Chrome's `optional_host_permissions`. The extension requests permission only if and when you toggle diagnostic reporting on.

### User Control & Opt-Out:
- You have full control. You can enable or disable anonymous crash and error reporting at any time from the **Dashboard** (`dashboard.html`).
- If disabled, zero telemetry network requests are made.

---

## 4. Permissions Explanation

| Permission | Type | Purpose |
| :--- | :--- | :--- |
| `https://open.spotify.com/*` | Host Permission | Required to interact with the Spotify Web Player tab to control playback and sync player state. |
| `scripting` | API Permission | Injects media controls and MutationObserver into the Spotify Web Player tab. |
| `storage` | API Permission | Saves user preferences (theme, shortcut profile, playback speed) and local focus analytics locally. |
| `alarms` | API Permission | Triggers background Sleep Timer auto-pause and the weekly telemetry batch schedule. |
| `https://script.google.com/*` | Optional Host | Optional; requested only if the user explicitly enables anonymous diagnostic error reporting in Dashboard settings. |

---

## 5. Uninstallation Feedback Survey

Upon removing the Extension, Chrome opens an optional feedback survey page (`https://lumie.click/extensions/uninstall_spotify_extension`) to help us understand why you uninstalled and how we can improve the experience. Participating in this survey is completely voluntary. No personal data or user identifiers are transmitted automatically upon uninstallation.

---

## 6. Contact & Inquiries

For questions, feedback, or data privacy inquiries:
- **Developer Email**: `ronen.developer.2@gmail.com`

