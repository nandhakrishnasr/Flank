# Privacy Policy for Flank

**Effective Date:** December 31, 2026  
**Publisher:** Nandha Krishna  
**Repository:** https://github.com/nandhakrishnasr/Flank

Flank is a local-first Windows desktop dock and widget application. It does not operate any backend server and does not collect analytics, usage telemetry, advertising identifiers, or crash reports.

This Privacy Policy explains what data Flank accesses, stores locally on your device, protects, and transmits to external services when you use optional network-backed features.

---

## 1. Data Stored Locally (Persistence)

All user data created or captured by Flank is stored locally on your Windows device under `%APPDATA%\Flank\`:

- **Clipboard History (`clipboard.db`)**: When Flank is running, it monitors the Windows clipboard to store copied text and file-path entries, source application name, timestamps, and pinned status in a local SQLite database. Flank honors Windows clipboard privacy formats (`ExcludeClipboardContentFromMonitorProcessing`, `ClipboardViewerIgnore`, `Clipboard Viewer Ignore`, `CanIncludeInClipboardHistory`, `CanUploadToCloudClipboard`, and `PreventClipboardCloudAndHistory`) and skips private entries such as those marked by password managers.
- **Settings & Dock Configuration (`settings.json`, `config.json`)**: Stores your dock layout, theme selection, pinned apps and URLs, widget visibility, configured weather city, custom keyboard shortcuts, and (if configured) your encrypted GitHub Personal Access Token.
- **Widget Data (`scratchpad.json`, `tasks.json`, `world_clocks.json`, `colors.json`, `calendar_events.json`, `peripherals_state.json`)**: Stores your scratchpad notes, to-do tasks, world clock cities, picked screen colors, calendar items, and local peripheral/display state cache.
- **Icon Cache (`icons/`)**: Caches extracted application icons and downloaded website favicons for pinned dock items.
- **Local Diagnostic Log (`flank_debug.log`)**: Stores local troubleshooting logs on your PC. This file is never transmitted automatically.

System and hardware metrics displayed in Flank widgets (CPU, RAM, GPU, running processes, storage drives, battery, audio devices, display brightness, Bluetooth devices, active media sessions, and local network throughput/ports) are read locally through Windows APIs and are never sent off your device.

---

## 2. Credential Protection

If you optionally configure a GitHub Personal Access Token (PAT) for the GitHub widget:

- The token is encrypted before being written to disk using the **Windows Data Protection API (DPAPI)** (`CryptProtectData` / `CryptUnprotectData`), scoped to your current Windows user account.
- Any legacy plaintext token found in local settings is automatically migrated to DPAPI-encrypted storage.
- The decrypted token is kept only in memory when making direct HTTPS requests to the GitHub API (`https://api.github.com`) and is never logged or sent to any other service.

---

## 3. Data Transmission & External Services

Flank only makes outbound network requests for features that require external data:

| Feature | External Service | Data Transmitted |
| :--- | :--- | :--- |
| **Weather & World Clock** | Open-Meteo (`geocoding-api.open-meteo.com`, `api.open-meteo.com`) | The city name you configured (to look up coordinates) and the resulting latitude/longitude (to retrieve weather forecasts and current temperatures). |
| **GitHub Activity Widget** | GitHub REST API (`api.github.com`) | Your GitHub Personal Access Token (via HTTPS `Authorization` header) to fetch your GitHub username, notifications, and open pull requests. Only active if you provide a token. |
| **Pinned Website Icons** | Target website & Google Favicon Service (`www.google.com/s2/favicons`) | When you pin a web URL to the dock, Flank requests the target site's icon and may query Google's favicon service with the pinned domain name as a fallback. |
| **External Links & Releases** | User-selected URLs / GitHub (`github.com`) | When you click a link in a widget (such as a GitHub notification, meeting link, or release download), Flank opens that URL in your default web browser. |

When you use any external service above, your request is subject to that provider's own privacy policy (e.g., [Open-Meteo](https://open-meteo.com/en/terms), [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement), [Google Privacy Policy](https://policies.google.com/privacy)).

---

## 4. Data Sharing

Flank does **not** sell, rent, trade, or share your personal data with third parties, advertisers, or analytics providers. The only data leaving your device is the direct, feature-specific traffic sent to the external services listed in Section 3.

---

## 5. Data Retention & Deletion

Flank retains local data on your device only until you clear or delete it:

- **Clipboard History**: You can delete individual entries or clear all unpinned entries at any time from the Clipboard History view inside Flank.
- **GitHub Token & Widget Data**: You can remove your GitHub token, notes, tasks, clocks, and pinned items directly within Flank's Settings and widget cards.
- **Complete Deletion**: To permanently erase all locally stored Flank data, close Flank and delete the `%APPDATA%\Flank\` directory. Uninstalling Flank removes the application binaries; deleting `%APPDATA%\Flank\` removes all persisted user data.

---

## 6. Changes & Contact

Updates to this Privacy Policy will be published in this file at its permanent repository URL. If you have questions or privacy concerns regarding Flank, please open an issue at:

https://github.com/nandhakrishnasr/Flank/issues
